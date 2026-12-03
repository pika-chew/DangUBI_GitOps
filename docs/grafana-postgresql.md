# Grafana PostgreSQL 연결

Grafana의 "데이터 파이프라인 정합성" 대시보드가 PostgreSQL 복제본을 읽기 전용으로 조회하기 위한 설정이다.

```
Grafana(172.16.20.20) → VIP 172.16.10.203:5432 → PostgreSQL 복제본 (계정 grafana_ro)
```

아래 순서대로 진행한다. 1, 2번은 매니페스트를 `main`에 병합하기 전에 끝낸다.

## 1. VIP 준비 (OpenStack)

Argo CD, Query API VIP와 같은 방법이다.

- Neutron에서 `172.16.10.203` 포트를 예약한다. 다른 곳에서 쓰고 있지 않은지 먼저 확인한다.
- Worker 4대의 포트에 허용 주소 쌍 `172.16.10.203/32`를 등록한다.
- Worker 보안 그룹에서 `172.16.20.20`이 보내는 TCP 5432를 허용한다.

## 2. 비밀번호 등록 (Vault)

Vault의 `ubi/postgresql/grafana-ro`에 다음 값을 등록한다.

| 키 | 값 |
| --- | --- |
| `username` | `grafana_ro` |
| `password` | 새로 만든 비밀번호 |

## 3. 동기화 (Argo CD)

`dangubi-metallb`는 자동으로 동기화된다. `dangubi-postgresql`은 수동으로 동기화한다.

계정이 만들어졌는지 확인한다. `reconciled` 목록에 `grafana_ro`가 있어야 한다.

```sh
kubectl -n dangubi-data get cluster dangubi-postgresql -o jsonpath='{.status.managedRolesStatus}'
```

## 4. 조회 권한 부여 (한 번만)

CNPG는 계정만 만들고 테이블 권한은 관리하지 않는다. Primary에서 다음 SQL을 실행한다.

```sh
PRIMARY=$(kubectl -n dangubi-data get cluster dangubi-postgresql -o jsonpath='{.status.currentPrimary}')
kubectl -n dangubi-data exec -i "$PRIMARY" -c postgres -- psql -U postgres -d ubi -v ON_ERROR_STOP=1 <<'SQL'
BEGIN;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO grafana_ro;
-- 배치 계정이 앞으로 만드는 테이블도 조회할 수 있게 한다.
ALTER DEFAULT PRIVILEGES FOR ROLE ubi_batch IN SCHEMA public GRANT SELECT ON TABLES TO grafana_ro;
-- 무거운 대시보드 쿼리가 오래 돌지 않게 한다.
ALTER ROLE grafana_ro SET statement_timeout = '30s';
COMMIT;
SQL
```

DB를 새로 만들면 이 SQL도 다시 실행한다.

## 5. 데이터 소스 추가 (Grafana Admin)

Connections → Data sources → PostgreSQL에서 추가한다.

| 항목 | 값 |
| --- | --- |
| Host URL | `172.16.10.203:5432` |
| Database name | `ubi` |
| Username / Password | 2번에서 등록한 값 |
| TLS/SSL Mode | `require` |
| PostgreSQL Version | 선택할 수 있는 가장 높은 버전 |
| Max open | `5` |

저장한 뒤 대시보드 위쪽의 PostgreSQL 항목에서 이 데이터 소스를 고른다.

## 되돌리기

1. Grafana에서 데이터 소스를 지운다.
2. Primary에서 `DROP OWNED BY grafana_ro;`를 `ubi` DB에 실행해 권한을 회수한다.
3. `managed.roles`의 `ensure`를 `absent`로 바꿔 동기화하면 계정이 삭제된다. 목록에서 항목만 지우면 계정이 DB에 남는다.
4. 매니페스트를 지운다. `dangubi-metallb`는 자동 삭제가 꺼져 있어 IP 풀은 직접 지운다.
