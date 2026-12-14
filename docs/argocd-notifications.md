# Argo CD Notifications (Slack)

Argo CD가 Application 이벤트를 Slack ArgoCD 채널로 보낸다. 컨트롤러(`argocd-notifications-controller`)는
Ansible이 공식 install.yaml로 이미 설치했으므로, 이 레포는 설정과 Slack 토큰만 관리한다.

| 파일 | 내용 |
| --- | --- |
| `bootstrap/argocd-notifications-project.yaml` | AppProject `dangubi-argocd-notifications` (argocd 네임스페이스의 ConfigMap·SA·SecretStore·ExternalSecret만) |
| `apps/infra/argocd-notifications.yaml` | Application `dangubi-argocd-notifications` |
| `manifests/infra/argocd-notifications/notifications-cm.yaml` | Slack 서비스, 트리거, 템플릿, 전체 구독 |
| `manifests/infra/argocd-notifications/secret-store.yaml` | `argocd/eso-vault` SA, `SecretStore/vault` (Vault role `eso-argocd`) |
| `manifests/infra/argocd-notifications/externalsecret.yaml` | Vault `ubi/argocd/notifications` → `argocd-notifications-secret`의 `slack-token` |

## 보내는 알림

| 트리거 | 조건 | 채널 노출 |
| --- | --- | --- |
| `on-sync-failed` | 동기화 operation이 Failed·Error | 채널 + 스레드 |
| `on-health-degraded` | Health가 Degraded | 채널 + 스레드 |
| `on-sync-status-unknown` | Sync 상태 Unknown (ComparisonError) | 채널 + 스레드 |
| `on-deployed` | 동기화 성공 + Healthy, 리비전마다 1번. 변경된 리소스(created·configured·pruned) 목록 포함 | 스레드 |
| `on-outofsync-10m` | 마지막 동기화 종료 후 10분이 지났는데 OutOfSync | 채널 + 스레드 |
| `on-created` | `apps/`에 새 Application이 등록됨, 앱마다 1번 | 채널 |

- 메시지는 앱 + 리비전 단위로 스레드로 묶인다. 스레드 정보는 컨트롤러 메모리에만 있어 재시작하면 새 스레드가 생긴다.
- `on-outofsync-10m`은 수동 동기화 앱(`dangubi-postgresql`)의 동기화 대기와, 오래 동기화가 없던 앱의 드리프트에서도 울린다.
- 변경된 리소스는 15개까지 보인다. ServerSideApply 앱(`dangubi-external-secrets` 등)은 바뀌지 않은 리소스도 `serverside-applied`로 찍힌다.
- `on-created`는 생성 후 10분 안의 앱만 보낸다. 알림을 처음 켤 때 기존 앱들이 한꺼번에 오지 않게 하기 위해서다.
- 파드는 Argo CD가 아니라 ReplicaSet이 만들므로 파드 단위 알림은 없다. 파드 장애는 `on-health-degraded`와 Prometheus 알림이 맡는다.
- Argo CD 자체가 멈춘 경우는 이 경로로 알 수 없다. Prometheus 규칙으로 따로 감시한다.

## 1. Slack 앱 (직접)

1. ArgoCD 채널을 만든다. 이름이 `argocd`가 아니면 `notifications-cm.yaml`의 `subscriptions` recipients(`slack:argocd`)를 고친다.
2. 새 Slack 앱을 만들고 Bot Token Scope에 `chat:write`를 추가한 뒤 워크스페이스에 설치한다.
3. 채널에서 `/invite @앱이름`으로 봇을 초대한다. 초대하지 않으면 `not_in_channel`로 실패한다.
4. Bot User OAuth Token(`xoxb-...`)을 다음 단계에서 Vault에 넣는다. Git·Slack 메시지에 붙여 넣지 않는다.

## 2. Vault (직접)

```sh
# 토큰 저장. 셸 기록에 남지 않도록 파일이나 표준 입력으로 넣는다.
vault kv put ubi/argocd/notifications slack_token=-   # 프롬프트에 xoxb-... 입력

# argocd 네임스페이스 ESO가 읽을 경로만 허용한다. KV v2라 data/가 붙는다.
vault policy write ubi-argocd - <<'HCL'
path "ubi/data/argocd/*" {
  capabilities = ["read"]
}
HCL

# argocd/eso-vault SA만 로그인할 수 있게 묶는다. audience는 SecretStore의 audiences(vault)와 같아야 한다.
vault write auth/kubernetes/role/eso-argocd \
  bound_service_account_names=eso-vault \
  bound_service_account_namespaces=argocd \
  audience=vault \
  token_policies=ubi-argocd \
  token_ttl=1h
```

기존 role과 같은 설정인지 `vault read auth/kubernetes/role/eso-dangubi`와 비교한다.

## 3. 적용

`bootstrap/`은 root가 감시하지 않으므로 AppProject는 직접 적용한다. `main` 병합 전에 적용해 두면
root가 Application을 만들 때 프로젝트가 이미 있다.

```sh
kubectl apply -f bootstrap/argocd-notifications-project.yaml
```

`main` 병합 후 root가 `dangubi-argocd-notifications`를 만들고 자동 동기화한다.

## 4. 확인

```sh
kubectl -n argocd get application dangubi-argocd-notifications
kubectl -n argocd get secretstore vault
kubectl -n argocd get externalsecret argocd-notifications-slack   # READY True
kubectl -n argocd get secret argocd-notifications-secret -o jsonpath='{.data}' | grep -o slack-token
kubectl -n argocd logs deploy/argocd-notifications-controller --tail=50
```

실제 앱을 대상으로 트리거 조건과 템플릿 결과를 미리 볼 수 있다. Slack에는 보내지 않는다.

```sh
kubectl -n argocd exec deploy/argocd-notifications-controller -- \
  argocd admin notifications trigger run on-deployed dangubi-platform
kubectl -n argocd exec deploy/argocd-notifications-controller -- \
  argocd admin notifications template notify app-deployed dangubi-platform
```

처음 켜면 이미 Healthy인 앱들의 `on-deployed`가 한 번씩 올 수 있다.
