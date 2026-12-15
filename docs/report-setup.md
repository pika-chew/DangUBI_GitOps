# 일일 리포트 설정

DangUBI_Report(매일 KST 09:00 데이터 파이프라인 리포트 → Slack `data-pipeline`)를 띄우기 위한 설정이다.
리포트는 배치 계정을 같이 쓰지 않고 전용 DB 계정 `ubi_report`와 전용 IAM 사용자를 쓴다.

| 위치 | 리소스 | 역할 |
| --- | --- | --- |
| `manifests/data/postgresql/postgresql-cluster.yaml` | `managed.roles`의 `ubi_report` | CNPG가 DB 계정을 만든다 |
| `manifests/data/postgresql/report-externalsecret.yaml` | `dangubi-postgresql-report` | 계정 비밀번호 (Vault `ubi/postgresql/report`) |
| `manifests/workloads/report/configmap.yaml` | `report-config` | DB 주소, 원본 버킷 |
| `manifests/workloads/report/db-externalsecret.yaml` | `report-db-cred` | `REPORT_DB_USER`, `REPORT_DB_PASSWORD` (Vault `ubi/report/postgresql`) |
| `manifests/workloads/report/cloud-externalsecret.yaml` | `report-cloud-cred` | AWS 키, Slack 봇, Swift (Vault `ubi/report/aws`, `ubi/report/slack`, `ubi/batch/swift`) |
| `manifests/workloads/report/cronjob.yaml` | `daily-report` | 매일 09:00(Asia/Seoul) 실행 |

아래 순서대로 진행한다. 1, 2번은 매니페스트를 `main`에 병합하기 전에 끝낸다.

## 1. 값 등록 (Vault)

DB 계정은 두 경로에 **같은 값**을 넣는다. 이유는 docs/sync-postgresql.md와 같다(SecretStore가 네임스페이스 범위).

```sh
REPORT_PW=$(openssl rand -base64 24 | tr -d '/+=')
vault kv put ubi/postgresql/report username=ubi_report password="$REPORT_PW"
vault kv put ubi/report/postgresql username=ubi_report password="$REPORT_PW"
unset REPORT_PW

read -r -p "AWS access key id: " AKID
read -r -s -p "AWS secret access key: " SAK; echo
vault kv put ubi/report/aws access_key_id="$AKID" secret_access_key="$SAK"
unset AKID SAK

# bot_token=- : 프롬프트에서 xoxb-… 입력. channel_id는 data-pipeline 채널 ID(C…)
vault kv put ubi/report/slack bot_token=- channel_id=C0XXXXXXX
```

- IAM 사용자 권한: `cloudwatch:GetMetricData`, 원본 버킷 `s3:ListBucket`(prefix `firehose/processed/*`). 정책 JSON은 DangUBI_Report README.
- Slack 봇 권한: `chat:write`, `files:write`. 봇을 `data-pipeline` 채널에 초대한다.

## 2. 읽기 권한 추가 (Vault policy)

`dangubi` 네임스페이스의 ESO policy `ubi-dangubi`에 리포트 경로를 더한다.
`ubi/batch/*`(Swift)와 `ubi/ghcr-pull`은 이미 읽는다. `dangubi-data` 쪽 `ubi-dangubi-data`는 이미 `ubi/postgresql/*`를 읽으므로 바꾸지 않는다.

```sh
vault policy read ubi-dangubi > ubi-dangubi.hcl
cat >> ubi-dangubi.hcl <<'HCL'

path "ubi/data/report/*" {
  capabilities = ["read"]
}
HCL
vault policy write ubi-dangubi ubi-dangubi.hcl
```

## 3. 동기화 (Argo CD)

`main`에 반영되면 `dangubi-data`가 `ubi_report` 계정을 만들고, `dangubi-report` Application이 새로 생긴다.

```sh
kubectl -n dangubi-data get cluster dangubi-postgresql -o jsonpath='{.status.managedRolesStatus}'
kubectl -n dangubi get externalsecret report-db-cred report-cloud-cred report-ghcr-pull   # READY가 True
```

## 4. 스키마·테이블 권한 (한 번만)

CNPG는 계정만 만들고 권한은 관리하지 않는다. Primary에서 실행한다.
`report` 스키마는 여기서 만들고 소유자를 `ubi_report`로 둔다. 리포트는 그 안에 자기 테이블을 만든다.

```sh
PRIMARY=$(kubectl -n dangubi-data get cluster dangubi-postgresql -o jsonpath='{.status.currentPrimary}')
kubectl -n dangubi-data exec -i "$PRIMARY" -c postgres -- psql -U postgres -d ubi -v ON_ERROR_STOP=1 <<'SQL'
BEGIN;
GRANT CONNECT ON DATABASE ubi TO ubi_report;
GRANT USAGE ON SCHEMA public TO ubi_report;
-- 업무 테이블은 읽기만 한다
GRANT SELECT ON trip, trip_microtrip, trip_microtrip_check, trip_score_metric, vehicle_score_report,
  batch_job_instance, batch_job_execution, batch_job_execution_params, batch_step_execution TO ubi_report;
-- 발송 기록·유실 스냅샷 테이블을 둘 곳
CREATE SCHEMA IF NOT EXISTS report AUTHORIZATION ubi_report;
COMMIT;
SQL
```

- 리포트가 새 테이블을 읽게 되면 이 SQL에 추가한다.
- DB를 새로 만들면 이 SQL도 다시 실행한다.

## 5. 이미지와 첫 실행

`kustomization.yaml`의 태그 `"initial"`은 자리표시라 이미지가 없다. DangUBI_Report를 `main`에 병합하면 Jenkins가
이미지를 GHCR에 올리고 이 파일의 태그·digest를 바꾼다. 그 뒤 09:00을 기다리지 않고 한 번 돌려 본다.

```sh
kubectl -n dangubi create job --from=cronjob/daily-report daily-report-manual-$(date +%s)
kubectl -n dangubi logs -f job/<위에서 만든 Job 이름>
```

같은 날짜는 한 번만 보낸다. 다시 보내려면 Job args에 `--force`를 붙인다.

## 되돌리기

1. `dangubi-report` Application을 지운다.
2. Primary에서 `DROP SCHEMA report CASCADE; DROP OWNED BY ubi_report;`를 `ubi` DB에 실행한다.
3. `managed.roles`의 `ubi_report`를 `ensure: absent`로 바꿔 동기화하면 계정이 삭제된다.
4. Vault의 `ubi/postgresql/report`, `ubi/report/*`와 policy의 `ubi/data/report/*` 블록을 지운다.
