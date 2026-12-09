# Sync Vault 연결 (공개 ID 생성)

DangUBI_Sync는 차량을 연결할 때 Vault Transit `transit/hmac/vehicle-public-id`로 공개 ID를 만든다. 실행 중에 Vault를 직접 호출하므로, ESO처럼 파드 ServiceAccount 토큰으로 Vault Kubernetes 인증에 로그인한다. 정적 Vault 토큰은 두지 않는다.

```
Sync 파드 (SA dangubi-sync, aud: vault 토큰)
  → Vault auth/kubernetes/login (role dangubi-sync)
  → transit/hmac/vehicle-public-id/sha2-256 (policy dangubi-sync-transit)
```

| 위치 | 리소스 | 역할 |
| --- | --- | --- |
| `manifests/workloads/sync/serviceaccount.yaml` | SA `dangubi-sync` | Vault 로그인 주체. 기본 K8s API 토큰은 마운트하지 않는다 |
| `manifests/workloads/sync/deployment.yaml` | projected volume `vault-token` | `aud: vault` 토큰을 `/var/run/secrets/vault/token`에 마운트 |
| `manifests/workloads/sync/vault-ca-configmap.yaml` | `sync-vault-ca` | Vault CA를 `/etc/vault/ca.crt`로 마운트 (`VAULT_CACERT`) |
| `manifests/workloads/sync/configmap.yaml` | `sync-config` | `VAULT_ADDR`, `VAULT_CACERT` |

Vault 쪽 작업은 Git 밖이다. Sync 파드를 띄우기 전(`kustomization.yaml`의 `deployment.yaml` 주석을 풀기 전)에 끝낸다.

## 0. AWS 액세스 키 (`ubi/sync/aws`)

Sync는 SQS·DynamoDB·CloudWatch·Cognito를 Sync 전용 IAM 사용자의 키로 호출한다(`manifests/workloads/sync/aws-externalsecret.yaml`). Collector 키를 같이 쓰지 않는다.

- IAM 권한 (리소스는 각 ARN으로 좁힌다):

  | 언제 | 액션 | 리소스·조건 |
  | --- | --- | --- |
  | 항상 | `sqs:ReceiveMessage`, `sqs:DeleteMessage` | `user-events.fifo` 큐 |
  | 항상 | `dynamodb:PutItem` | 조회 모델 테이블 (`SYNC_DYNAMODB_TABLE`) |
  | heartbeat를 켤 때 | `cloudwatch:PutMetricData` | 리소스 `*`, 조건 `cloudwatch:namespace` = `SYNC_CLOUDWATCH_NAMESPACE` |
  | 사용자 대조를 켤 때 | `cognito-idp:ListUsers` | 해당 사용자 풀 (`SYNC_COGNITO_USER_POOL_ID`) |

- Vault 등록 (셸 기록과 화면에 남지 않게 `read -s`로 받는다):

  ```sh
  read -rs "AKID?access_key_id: " && echo && read -rs "SAK?secret_access_key: " && echo   # zsh. bash는 read -rsp '...' AKID
  vault kv put ubi/sync/aws access_key_id="$AKID" secret_access_key="$SAK"
  unset AKID SAK
  ```
- ESO가 이 경로를 읽으려면 `docs/sync-postgresql.md` 2번의 policy(`ubi/data/sync/*`)가 먼저 들어가 있어야 한다.
- 큐 URL·테이블 이름(필수)과 CloudWatch 네임스페이스·Cognito 풀 ID(선택)는 `manifests/workloads/sync/configmap.yaml`에 넣는다. 필수값이 비어 있으면 Sync가 시작하지 않는다.

## 1. Transit 키 (내보내기 불가)

```sh
# Transit 엔진이 없으면 먼저 켠다. 이미 있으면 "path is already in use" 오류가 나고 넘어가면 된다.
vault secrets enable transit
vault write -f transit/keys/vehicle-public-id exportable=false allow_plaintext_backup=false
vault read transit/keys/vehicle-public-id   # exportable=false, allow_plaintext_backup=false 확인
```

`exportable`은 한 번 `true`로 바꾸면 되돌릴 수 없다. 키를 지우면 기존 공개 ID를 다시 만들 수 없으므로 `deletion_allowed`는 기본값(false)으로 둔다.

## 2. 정책 `dangubi-sync-transit`

HMAC 호출만 허용한다. 키 읽기·내보내기·교체는 허용하지 않는다. Sync는 알고리즘을 고정한 경로(`.../sha2-256`)로 호출한다.

```sh
vault policy write dangubi-sync-transit - <<'HCL'
path "transit/hmac/vehicle-public-id/*" {
  capabilities = ["update"]
}
HCL
```

## 3. 역할 `dangubi-sync`

```sh
vault write auth/kubernetes/role/dangubi-sync \
  bound_service_account_names=dangubi-sync \
  bound_service_account_namespaces=dangubi \
  audience=vault \
  token_policies=dangubi-sync-transit \
  token_ttl=1h \
  token_max_ttl=4h
```

- `audience=vault`가 파드 projected 토큰의 `audience: vault`와 짝이다. 하나라도 다르면 로그인이 403으로 실패한다.
- TokenReview는 ESO와 같이 `vault-token-reviewer`가 맡으므로 SA `dangubi-sync`에는 별도 RBAC가 필요 없다.

## 4. 확인

Sync 파드가 뜬 뒤 로그에 Vault 로그인 오류가 없는지 본다. 파드 없이 미리 확인하려면 SA 토큰을 직접 발급해 로그인해 본다.

```sh
TOKEN=$(kubectl -n dangubi create token dangubi-sync --audience vault --duration 10m)
vault write auth/kubernetes/login role=dangubi-sync jwt="$TOKEN"
unset TOKEN
```

`token_policies`에 `dangubi-sync-transit`이 보이면 된다.

## 되돌리기

1. Sync를 내린다.
2. `vault delete auth/kubernetes/role/dangubi-sync`, `vault policy delete dangubi-sync-transit`
3. Transit 키는 지우지 않는다. 지우면 이미 발급한 공개 ID와 같은 값을 다시 만들 수 없다.
