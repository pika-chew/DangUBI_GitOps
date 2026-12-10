# Sync AWS 액세스 키

Sync는 SQS·DynamoDB·CloudWatch·Cognito를 Sync 전용 IAM 사용자의 키로 호출한다(`manifests/workloads/sync/aws-externalsecret.yaml`). Collector 키를 같이 쓰지 않는다.

Vault 쪽 작업은 Git 밖이다. Sync 파드를 띄우기 전(`kustomization.yaml`의 `deployment.yaml` 주석을 풀기 전)에 끝낸다.

## 1. IAM 권한

리소스는 각 ARN으로 좁힌다.

| 언제 | 액션 | 리소스·조건 |
| --- | --- | --- |
| 항상 | `sqs:ReceiveMessage`, `sqs:DeleteMessage` | `user-events.fifo` 큐 |
| 항상 | `dynamodb:PutItem` | 조회 모델 테이블 (`SYNC_DYNAMODB_TABLE`) |
| heartbeat를 켤 때 | `cloudwatch:PutMetricData` | 리소스 `*`, 조건 `cloudwatch:namespace` = `SYNC_CLOUDWATCH_NAMESPACE` |
| 사용자 대조를 켤 때 | `cognito-idp:ListUsers` | 해당 사용자 풀 (`SYNC_COGNITO_USER_POOL_ID`) |

## 2. Vault 등록 (`ubi/sync/aws`)

셸 기록과 화면에 남지 않게 `read -s`로 받는다.

```sh
read -rs "AKID?access_key_id: " && echo && read -rs "SAK?secret_access_key: " && echo   # zsh. bash는 read -rsp '...' AKID
vault kv put ubi/sync/aws access_key_id="$AKID" secret_access_key="$SAK"
unset AKID SAK
```

- ESO가 이 경로를 읽으려면 `docs/sync-postgresql.md` 2번의 policy(`ubi/data/sync/*`)가 먼저 들어가 있어야 한다.
- 큐 URL·테이블 이름(필수)과 CloudWatch 네임스페이스·Cognito 풀 ID(선택)는 `manifests/workloads/sync/configmap.yaml`에 넣는다. 필수값이 비어 있으면 Sync가 시작하지 않는다.
