# Sync PostgreSQL 연결

DangUBI_Sync가 PostgreSQL에 접속하기 위한 설정이다. Sync는 배치 계정을 같이 쓰지 않고 전용 계정 `ubi_sync`를 쓴다.

```
Sync 파드(dangubi) → dangubi-postgresql-rw.dangubi-data:5432/ubi (계정 ubi_sync)
```

| 위치 | 리소스 | 역할 |
| --- | --- | --- |
| `manifests/data/postgresql/postgresql-cluster.yaml` | `managed.roles` 의 `ubi_sync` | CNPG가 DB 계정을 만든다 |
| `manifests/data/postgresql/sync-externalsecret.yaml` | `dangubi-postgresql-sync` | 계정 비밀번호 (Vault `ubi/postgresql/sync`) |
| `manifests/workloads/sync/configmap.yaml` | `sync-config` | `SYNC_DB_URL` (계정 정보 없는 주소) |
| `manifests/workloads/sync/db-externalsecret.yaml` | `sync-db-cred` | `SYNC_DB_USER`, `SYNC_DB_PASSWORD` (Vault `ubi/sync/postgresql`) |

같은 계정 정보가 Vault 두 경로에 있는 이유: SecretStore는 네임스페이스 범위라 `dangubi-data`(계정 생성)와 `dangubi`(Sync 파드)가 각자 읽을 수 있는 경로가 다르다. 배치 계정도 `ubi/postgresql/*`와 `ubi/batch/postgresql`로 같은 방식이다.

아래 순서대로 진행한다. 1, 2번은 매니페스트를 `main`에 병합하기 전에 끝낸다.

## 1. 비밀번호 등록 (Vault)

두 경로에 **같은 값**을 등록한다.

| 경로 | `username` | `password` |
| --- | --- | --- |
| `ubi/postgresql/sync` | `ubi_sync` | 새로 만든 비밀번호 |
| `ubi/sync/postgresql` | `ubi_sync` | 위와 같은 비밀번호 |

비밀번호가 셸 기록에 남지 않게 변수로 넘긴다.

```sh
SYNC_PW=$(openssl rand -base64 32 | tr -d '/+=')
vault kv put ubi/postgresql/sync username=ubi_sync password="$SYNC_PW"
vault kv put ubi/sync/postgresql username=ubi_sync password="$SYNC_PW"
unset SYNC_PW
```

비밀번호를 바꿀 때도 두 경로를 함께 바꾼다. 한쪽만 바꾸면 Sync 접속이 실패하고 `/readyz`가 503이 된다.

## 2. 읽기 권한 추가 (Vault policy)

`dangubi` 네임스페이스의 ESO가 쓰는 policy `ubi-dangubi`는 지금 `ubi/collector/*`, `ubi/batch/*`, `ubi/ghcr-pull`만 읽는다. Sync 경로를 더한다. `dangubi-data` 쪽 policy `ubi-dangubi-data`는 이미 `ubi/postgresql/*`를 읽으므로 바꾸지 않는다.

```sh
vault policy read ubi-dangubi > ubi-dangubi.hcl
cat >> ubi-dangubi.hcl <<'HCL'

path "ubi/data/sync/*" {
  capabilities = ["read"]
}
HCL
vault policy write ubi-dangubi ubi-dangubi.hcl
```

KV v2라 API 경로에 `data/`가 붙는다. 기존 블록과 같은 모양인지 `vault policy read ubi-dangubi`로 확인한다.

## 3. 동기화 (Argo CD)

- `dangubi-postgresql`은 수동으로 동기화한다. 계정이 만들어졌는지 확인한다. `reconciled` 목록에 `ubi_sync`가 있어야 한다.

  ```sh
  kubectl -n dangubi-data get cluster dangubi-postgresql -o jsonpath='{.status.managedRolesStatus}'
  ```

- `dangubi-sync`는 자동으로 동기화된다. Secret이 만들어졌는지 확인한다. `READY`가 `True`여야 한다.

  ```sh
  kubectl -n dangubi get externalsecret sync-db-cred
  ```

## 4. 테이블 권한 부여 (한 번만)

CNPG는 계정만 만들고 테이블 권한은 관리하지 않는다.

Sync 전용 테이블(`app_user`, `vehicle_public_id`, `vehicle_link`, `user_event_inbox`)과 `outbox` 재시도 컬럼은 CronJob 저장소의 스키마(`trip-schema-postgresql.sql`)가 만든다. **그 스키마가 운영 DB에 적용된 뒤에** Primary에서 다음 SQL을 실행한다. 테이블이 없으면 `ON_ERROR_STOP`으로 전체가 취소된다.

```sh
PRIMARY=$(kubectl -n dangubi-data get cluster dangubi-postgresql -o jsonpath='{.status.currentPrimary}')
kubectl -n dangubi-data exec -i "$PRIMARY" -c postgres -- psql -U postgres -d ubi -v ON_ERROR_STOP=1 <<'SQL'
BEGIN;
-- 점수·이벤트 읽기 (DynamoDB 조회 모델로 보낼 원본, 차량 후보)
GRANT SELECT ON trip, vehicle_score_report, driving_event TO ubi_sync;
-- outbox: 발행할 행을 읽고(SELECT ... FOR UPDATE), 상태·재시도 컬럼만 바꾼다.
-- 차량 연결 시 VEHICLE_LINKED 행을 직접 넣으므로 INSERT도 준다.
GRANT SELECT, INSERT ON outbox TO ubi_sync;
GRANT UPDATE (status, published_at, attempt_count, next_attempt_at, last_error, updated_at) ON outbox TO ubi_sync;
-- Sync 전용 테이블. 탈퇴·차량 제거가 없어 DELETE는 주지 않는다.
GRANT SELECT, INSERT, UPDATE ON app_user, vehicle_public_id, vehicle_link, user_event_inbox TO ubi_sync;
COMMIT;
SQL
```

- IDENTITY 컬럼(`outbox.id`, `vehicle_link.id`)에 값을 넣을 때는 시퀀스 권한이 따로 필요 없다.
- DB를 새로 만들면 이 SQL도 다시 실행한다.
- Sync가 새 테이블이나 컬럼을 쓰게 되면 이 SQL에 추가한다.

권한을 확인한다.

```sh
kubectl -n dangubi-data exec -i "$PRIMARY" -c postgres -- psql -U postgres -d ubi -c \
  "SELECT table_name, string_agg(privilege_type, ', ' ORDER BY privilege_type) FROM information_schema.role_table_grants WHERE grantee = 'ubi_sync' GROUP BY table_name ORDER BY table_name;"
```

## 되돌리기

1. Sync를 내린다(`dangubi-sync` Application 삭제).
2. Primary에서 `DROP OWNED BY ubi_sync;`를 `ubi` DB에 실행해 권한을 회수한다.
3. `managed.roles`의 `ensure`를 `absent`로 바꿔 동기화하면 계정이 삭제된다. 목록에서 항목만 지우면 계정이 DB에 남는다.
4. Vault의 두 경로와 policy의 `ubi/data/sync/*` 블록을 지운다.
