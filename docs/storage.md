# Cinder CSI와 스토리지

## 구성 범위

- `apps/infra/cinder-csi.yaml`: 공식 chart `openstack-cinder-csi` 2.36.5를 사용한다.
  이 chart의 기본 드라이버 이미지는 v1.36.0이며 Kubernetes 1.36과 같은 minor 버전이다.
- `helm/cinder-csi/values.yaml`: 전용 Secret 참조, Worker의 controller 2개와 node DaemonSet을 설정한다.
- `apps/infra/storage.yaml`: StorageClass와 Kafka·MongoDB의 정적 local PV를 별도 Application으로 관리한다.
- MySQL의 cmp1 배치용 StorageClass는 `cinder-mysql-cmp1`을 사용한다.

| StorageClass | 용도 | 프로비저닝 | PVC 삭제 후 |
| --- | --- | --- | --- |
| `cinder-retain` | Cinder 동적 볼륨 | Cinder CSI | PV·볼륨 보존 |
| `cinder-mysql-cmp1` | MySQL의 cmp1 배치용 | Cinder CSI (`lvm-os-cmp1` 타입) | PV·볼륨 보존 |
| `local-retain` | Worker 로컬 디스크 | 정적 PV 별도 생성 | PV·데이터 보존 |
| `local-kafka` | Kafka 브로커 전용 | Worker별 정적 PV | PV·데이터 보존 |
| `local-mongodb` | MongoDB 멤버 전용 | Worker별 정적 PV | PV·데이터 보존 |

PVC에 사용할 클래스를 `storageClassName`으로 명시한다.
`WaitForFirstConsumer`는 Pod 배치 조건을 고려하도록 바인딩·볼륨 생성을 늦춘다.
PVC만 생성한 시점의 `Pending`은 이 모드에서 반드시 오류를 의미하지는 않는다.
`cinder-retain`은 확장을 허용하지만 실제 Cinder 백엔드와 파일시스템의 지원 여부를 확인해야 한다.
local PV의 용량 변경과 노드 간 데이터 이동은 자동 처리되지 않는다.

공통 `cinder-retain`은 `nova` AZ에 Cinder의 기본 볼륨 타입으로 볼륨을 생성한다. MySQL의 cmp1 배치용 PVC는
`cinder-mysql-cmp1`을 사용해 Horizon에서 확인한 `lvm-os-cmp1` 타입을 요청한다.
해당 타입의 `volume_backend_name`은 `lvm-os-cmp1`이다. 이 백엔드 이름을 사용하는 호스트가
cmp1 하나인지 확인하고, 실제 생성된 볼륨의 호스트도 확인한다.
local PV는 노드별 실제 마운트 경로·용량과 nodeAffinity를 확인한 뒤 추가한다.

## 인증 정보 준비

기존 CCM의 `dangubi-openstack-cloud-config`는 reader 자격 증명을 사용한다.
CSI에는 Cinder 볼륨 생성·삭제·확장과 Nova의 연결·분리에 필요한 권한을 가진
전용 Application Credential을 준비한다. 권한은 실제 OpenStack 정책에 맞춰 부여한다.
CCM Secret은 수정·복제하지 않고 CSI 전용 Secret `kube-system/dangubi-cinder-cloud-config`를 사용한다.

클러스터 관리자 kubeconfig가 있는 Control Plane에서 다음 함수를 정의해 사용한다.

```sh
kctl() { sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf "$@"; }
```

Git에서 제외되는 `.secrets/cinder-cloud.conf`에 접근 권한을 제한해 다음 형식으로 실제 값을 저장한다.
ID와 Secret의 실제 값은 Git에 커밋하지 않는다.

```ini
[Global]
auth-url = http://10.10.0.10:5000
region = RegionOne
application-credential-id = <CSI 전용 ID>
application-credential-secret = <CSI 전용 Secret>
```

```sh
chmod 600 .secrets/cinder-cloud.conf
kctl -n kube-system create secret generic dangubi-cinder-cloud-config \
  --from-file=cloud.conf=.secrets/cinder-cloud.conf \
  --dry-run=client -o yaml | kctl apply -f -
kctl -n kube-system get secret dangubi-cinder-cloud-config
```

Secret 생성 예시는 GitOps 레포 루트를 기준으로 한다.
Keystone 인증뿐 아니라 Nova·Cinder API 도달성과 실제 볼륨 조작 권한도 확인한다.
자격 증명을 교체하면 controller와 node DaemonSet을 순차적으로 재시작한다.
향후 HTTPS·사설 CA를 사용하면 CA 마운트와 `ca-file`을 함께 설정한다.

다른 AZ의 Worker에서 `nova` 볼륨을 연결하려면 Nova의 `[cinder] cross_az_attach = true`가 필요하다.
CSI의 `cloud.conf`에 아래 설정을 넣고 Secret을 갱신한 뒤 CSI controller를 재시작한다.

```ini
[BlockStorage]
ignore-volume-az = true
```

이미 배포한 `cinder-retain`의 `parameters`는 Sync로 수정할 수 없다. 기존 PVC의 사용 현황을 확인한 뒤
StorageClass만 같은 이름으로 재생성하고, 대기 중인 PVC의 프로비저닝 이벤트를 확인한다.

## 최초 동기화와 확인

기존 Cinder CSI 설치가 있으면 관리 도구와 릴리스를 먼저 확인한다.
이 chart에는 고정 이름의 ClusterRole과 ServiceAccount가 있으므로 중복 설치하지 않는다.

변경이 `main`에 반영돼야 root가 감지한다. `bootstrap/infra-project.yaml`에는 chart 저장소를
허용 목록에 추가했으므로 기존 설치 환경에서는 해당 파일을 먼저 재적용한다.

```sh
kctl apply -f bootstrap/infra-project.yaml
kctl -n argocd get applications
kctl -n kube-system rollout status deployment/cinder-csi-controllerplugin --timeout=300s
kctl -n kube-system rollout status daemonset/cinder-csi-nodeplugin --timeout=300s
kctl get csidriver cinder.csi.openstack.org
kctl get csinodes
kctl get nodes -L topology.cinder.csi.openstack.org/zone
kctl get storageclass cinder-retain cinder-mysql-cmp1 local-retain local-kafka local-mongodb
```

controller는 서로 다른 Worker에 2개, node plugin은 Worker 4대에 1개씩 실행한다.
Control Plane에는 node plugin을 배치하지 않으므로 그곳에서 Cinder PVC를 사용하는 Pod를 실행하지 않는다.
sync wave는 자식 Application 등록 순서이며 CSI의 Ready 대기를 보장하지 않는다.
controller·node plugin이 실제 Ready인지 확인한 뒤 PVC 검증을 진행한다.

Snapshot은 비활성화했다. 공통 snapshot-controller와 Snapshot CRD를 도입할 때 다시 설정한다.
두 Application은 자동 prune과 삭제 finalizer를 사용하지 않으며,
StorageClass에도 `Prune=false,Delete=false`를 지정한다.
Retain은 백업이나 직접적인 PV·OpenStack 볼륨 삭제를 막는 기능을 대신하지 않는다.

## 실제 볼륨 검증

StorageClass 생성과 CSI Pod Ready만으로 볼륨 조작 성공을 확인할 수는 없다.
다음 항목은 실제 클러스터에서 별도로 확인한다.

1. `cinder-retain` 테스트 PVC와 이를 사용하는 Worker의 Pod를 생성한다.
   `dangubi-data`의 Pod에는 CPU·메모리 requests와 메모리 limits를 지정한다.
2. PVC가 `Bound`이고 Pod에서 실제 쓰기·읽기가 가능한지 확인한다.
3. Pod를 다시 생성해 같은 PVC의 데이터가 보존되는지 확인한다.
4. 테스트 Pod와 PVC를 삭제하고 Retain으로 남는 PV·Cinder 볼륨 ID를 확인한다.
   불필요한 테스트 PV·볼륨은 데이터를 확인한 뒤 개별적으로 정리한다.

cmp1 배치도 같은 절차로 확인하되 테스트 PVC에 `cinder-mysql-cmp1`을 지정한다.
바인딩된 PV의 `spec.csi.volumeHandle`로 OpenStack 볼륨을 찾아 타입과 실제 백엔드 호스트를 확인한다.
Horizon에서 호스트가 표시되지 않으면 OpenStack 담당자에게 볼륨 ID로 호스트 확인을 요청한다.

## MySQL 멤버별 Cinder 볼륨

`dangubi-mysql`은 MySQL Community `8.4.13` 3멤버와 Router 2개를 구성한다.
멤버당 PVC는 `20Gi`로 시작한다. 0번은 `cinder-mysql-cmp1`, 나머지 두 멤버는 `cinder-retain`을 사용한다.
`cinder-retain`을 사용하는 멤버의 볼륨은 `nova` AZ에 생성되며, 실제 백엔드는 Cinder의 기본 정책에 따라 결정된다.

최초 동기화 전에 MySQL Operator, 두 StorageClass, `ClusterSecretStore/vault`가 준비됐는지 확인한다.
Vault의 `ubi/mysql/root`에 `rootUser`, `rootPassword`를 준비한다.
동기화 시 External Secrets Operator가 `dangubi-data/dangubi-mysql-root` Secret을 먼저 만든다.
기존 배포를 전환할 때는 현재 관리자 계정과 같은 값을 Vault에 등록한다. 초기화 이후 관리자 비밀번호 변경은
MySQL 계정과 Vault 값을 함께 변경하는 절차가 필요하다.

먼저 0번 멤버의 PVC를 적용하고 클래스 이름을 확인한다.

```sh
kctl apply -f manifests/data/mysql/cmp1-pvc.yaml
kctl -n dangubi-data get pvc datadir-dangubi-mysql-0 \
  -o jsonpath='{.spec.storageClassName}{"\n"}'
```

`cinder-mysql-cmp1`이 출력되면 Argo CD에서 `dangubi-mysql`을 수동 동기화한다.
`WaitForFirstConsumer`이므로 동기화 전 PVC가 `Pending`이어도 다음 단계로 진행한다.
동기화 후 PVC 3개가 `Bound`인지, 0번 볼륨의 실제 백엔드가 cmp1인지 확인한다.

```sh
kctl -n dangubi-data get innodbcluster,pvc,pod
kctl -n dangubi-data get service mysql-router
```

클러스터 상태가 ONLINE이고 세 멤버가 모두 온라인인지 확인한다. 애플리케이션과 Debezium은
`mysql-router.dangubi-data.svc.cluster.local:3306`을 사용한다. Debezium 계정과 `ubi.outbox`는 연동 단계에서 준비한다.

## Kafka local PV 준비와 확인

Kafka는 `local-kafka`의 `10Gi` PVC를 3개 요청한다. `k8s-worker-2`·`k8s-worker-3`·`k8s-worker-4`의
`/mnt/data/kafka`를 각각 PV 하나에 연결한다. PV에 선언한 `10Gi`는 PVC 매칭 용량이다.
디렉터리가 기존 OS 디스크에 있으면 실제 사용량은 제한되지 않으므로 디스크 여유를 감시한다.

동기화 전에 Control Plane에서 세 노드의 `kubernetes.io/hostname` 값과 `Ready` 상태를 확인한다.

```sh
kctl get nodes k8s-worker-2 k8s-worker-3 k8s-worker-4 -L kubernetes.io/hostname
```

각 Worker에서 경로가 새 Kafka 전용 디렉터리인지 확인한 뒤 아래를 실행한다.
경로가 이미 있으면 기존 데이터와 소유권을 먼저 확인한다.

```sh
sudo install -d -o 1001 -m 0750 /mnt/data/kafka
stat -c '%n %u:%g %a' /mnt/data/kafka
df -hT /mnt/data/kafka
```

`main` 반영과 `dangubi-storage` 동기화 후 PV를 확인한다. Kafka Pod가 스케줄될 때 PVC가
각 PV에 바인딩되며, PV의 노드가 장애를 일으키면 해당 볼륨은 다른 노드로 이동하지 않는다.

```sh
kctl get pv -l app.kubernetes.io/component=kafka
kctl -n dangubi-data get pvc,pod -l strimzi.io/cluster=dangubi-kafka -o wide
```

## MongoDB Replica Set과 로컬 PV

`dangubi-mongodb`는 Percona Operator가 관리하는 비샤딩 Replica Set이다.
Operator가 `rs0` 멤버 3개, Headless Service, 내부 인증 정보와 DB 계정을 구성한다.
각 멤버에는 `local-mongodb` StorageClass의 20Gi PVC 하나를 연결한다.
20Gi는 PVC 매칭 용량이며 공유 OS 디스크의 실제 사용량을 제한하지 않는다.

동기화 전에 [Operator와 CRD가 준비됐는지](bootstrap.md#mongodb-operator) 확인한다.
`dangubi-storage` 동기화 후 MongoDB PV 3개와 Worker의 `Ready` 상태를 확인한다.

```sh
kctl get nodes k8s-worker-1 k8s-worker-2 k8s-worker-4 -L kubernetes.io/hostname
kctl get pv -l app.kubernetes.io/component=mongodb -o wide
```

세 Worker에 새 MongoDB 전용 경로를 준비한다. Percona의 실행 UID와 볼륨 접근 그룹은 1001이다.
이미 경로가 있으면 기존 데이터와 소유권을 먼저 확인한다.

```sh
sudo install -d -o 1001 -g 1001 -m 0750 /mnt/data/mongodb
stat -c '%n %u:%g %a' /mnt/data/mongodb
df -hT /mnt/data/mongodb
```

기존 직접 관리 StatefulSet을 이미 배포한 환경은 PVC 이름, Replica Set 이름과 멤버 주소가
달라진다. 기존 볼륨에 데이터가 있다면 백업·복원 또는 데이터 이전 절차를 마련한 후 전환한다.
아래는 신규 배포 절차다.

### 최초 동기화와 앱 접속

동기화 전에 `ClusterSecretStore/vault`가 준비됐는지 확인하고 아래 값을 Vault에 등록한다.

Vault UI의 `ubi` 마운트 안에서 `mongodb/system-users`를 생성한다.
시스템 계정마다 아래 사용자명과 서로 다른 비밀번호를 등록한다.

| 계정 | 사용자명 필드 | 비밀번호 필드 |
| --- | --- | --- |
| 백업·복구 (`backup`) | `MONGODB_BACKUP_USER` | `MONGODB_BACKUP_PASSWORD` |
| 클러스터 관리자 (`clusterAdmin`) | `MONGODB_CLUSTER_ADMIN_USER` | `MONGODB_CLUSTER_ADMIN_PASSWORD` |
| 모니터링 (`clusterMonitor`) | `MONGODB_CLUSTER_MONITOR_USER` | `MONGODB_CLUSTER_MONITOR_PASSWORD` |
| DB 관리자 (`databaseAdmin`) | `MONGODB_DATABASE_ADMIN_USER` | `MONGODB_DATABASE_ADMIN_PASSWORD` |
| 사용자 관리자 (`userAdmin`) | `MONGODB_USER_ADMIN_USER` | `MONGODB_USER_ADMIN_PASSWORD` |

앱 계정은 다음 Vault 경로에 등록한다.

| Vault 경로 | 필드 | MongoDB 계정 |
| --- | --- | --- |
| `ubi/kafka-connect/mongo` | `password` | `ubi_sink` (`readWrite`) |
| `ubi/query/mongo` | `password` | `ubi_query` (`read`) |

이전 설정에서 `uri`만 사용했다면 배포 전에 각 경로에 `password` 필드를 추가한다.
기존 MongoDB 계정이 있다면 전환 시 현재 사용 중인 비밀번호를 등록한다.

Argo CD에서 `dangubi-mongodb`를 수동 동기화한다. Operator가 Replica Set을 초기화하므로
`rs.initiate()`와 수동 keyfile 생성 절차는 생략한다. `PerconaServerMongoDB` 상태가 `ready`인지,
StatefulSet과 PVC 3개가 준비됐는지 확인한다.

```sh
kctl -n dangubi-data get externalsecret dangubi-mongodb-system-users dangubi-mongodb-app-passwords
kctl -n dangubi-data get psmdb dangubi-mongodb
kctl -n dangubi-data get statefulset dangubi-mongodb-rs0
kctl -n dangubi-data get pvc,pod -o wide
```

ESO가 `dangubi-mongodb-system-users`와 `dangubi-mongodb-app-passwords` Secret을 먼저 생성한다.
Percona Operator는 전자로 시스템 계정을 초기화하고 후자로 `ubi_read`의 앱 계정을 구성한다.
Replica Set 멤버 간 인증에 사용하는 keyfile은 Percona Operator가 관리한다.
기존 MongoDB 데이터를 복원할 때는 복구할 DB의 계정 정보와 Vault 값이 일치해야 한다.
Kafka Connect와 Query API의 ExternalSecret은 같은 Vault 비밀번호에 URL 인코딩을 적용해 각자 접속 URI를 만든다.
Sink는 `dangubi-data/mongo-cred`의 `uri`를, Query API는 `dangubi/query-mongo-cred`의
`SPRING_DATA_MONGODB_URI`를 사용한다.

`tls.mode: preferTLS`는 멤버 간 TLS를 사용하며, 기존 인증서 미탑재 클라이언트는 아래처럼
내부 주소로 SCRAM 접속할 수 있다. TLS를 사용하는 클라이언트에는 Operator가 생성한 URI와
접속에 필요한 CA·클라이언트 인증서를 제공한다.

```text
mongodb://ubi_sink:<URL 인코딩한 비밀번호>@dangubi-mongodb-rs0.dangubi-data.svc.cluster.local:27017/ubi_read?replicaSet=rs0&authSource=ubi_read&tls=false
```

실제 URI와 비밀번호는 Git에 기록하지 않는다.

## PostgreSQL WAL local 볼륨 노드 준비

PostgreSQL WAL은 워커 VM 안의 15GB 고정 파일에 둔다(`walStorage`, StorageClass `local-postgresql-wal`).
데이터 PV(Cinder)와 같은 노드에 WAL PV를 하나씩 만든다. 노드를 추가하거나 다시 만들면 PV를 만들기 전에
그 노드에서 아래 절차를 실행한다. SSH가 안 되면 `kubectl debug node/<노드> -it --profile=sysadmin
--image=ubuntu:24.04 -- nsenter -t 1 -m -u -i -n -p -- bash`로 들어간다.

```sh
set -e
sudo fallocate -l 15G /var/lib/postgresql-wal.img
sudo chmod 600 /var/lib/postgresql-wal.img
# mkfs 기본 discard가 파일에 구멍을 뚫으므로 끈다. 그래도 mkfs 뒤에 다시 할당한다.
sudo mkfs.ext4 -F -q -L pg-wal -m 0 -E nodiscard /var/lib/postgresql-wal.img
sudo fallocate -l 15G /var/lib/postgresql-wal.img
sudo mkdir -p /mnt/data/postgresql-wal
# 마운트 전 디렉터리를 잠가 마운트가 빠지면 WAL이 루트 디스크에 쓰이지 않게 한다.
sudo chattr +i /mnt/data/postgresql-wal
echo '/var/lib/postgresql-wal.img /mnt/data/postgresql-wal ext4 loop,nofail,x-systemd.before=kubelet.service,X-fstrim.notrim 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /mnt/data/postgresql-wal
# CNPG postgres UID
sudo chown 26:26 /mnt/data/postgresql-wal
sudo chmod 700 /mnt/data/postgresql-wal
set +e
```

확인 항목:

- `ls -lsh /var/lib/postgresql-wal.img`의 첫 열(실제 할당)이 15G 이상이다. 작으면 sparse 파일이므로 마운트를 풀고 `fallocate`를 다시 실행한다.
- `findmnt /mnt/data/postgresql-wal`이 `/dev/loopN` ext4이고 `stat -c '%u:%g %a'`가 `26:26 700`이다.
- 마운트를 풀면 `touch /mnt/data/postgresql-wal/test`가 `Operation not permitted`로 실패하고, `mount -a`로 다시 마운트된다.
- `fstrim --listed-in /etc/fstab:/proc/self/mountinfo --verbose --dry-run` 목록에 WAL 경로가 없다. 주간 `fstrim.timer`가 고정 할당을 풀지 않게 하기 위해서다.

WAL 상한은 `max_wal_size` 4GB + `max_slot_wal_keep_size` 8GB, 약 12GB다. 이 값을 올리면 파일 크기와 PV 크기를 다시 계산한다.
`walStorage`는 추가한 뒤 제거할 수 없다.

## 로컬 검증

```sh
helm repo add openstack https://kubernetes.github.io/cloud-provider-openstack
helm repo update openstack
helm pull openstack/openstack-cinder-csi --version 2.36.5 --untar --untardir .cache
helm lint .cache/openstack-cinder-csi --kube-version 1.36.5 \
  --values helm/cinder-csi/values.yaml
helm template cinder-csi .cache/openstack-cinder-csi \
  --namespace kube-system --kube-version 1.36.5 --values helm/cinder-csi/values.yaml
kubectl kustomize manifests/infra/storage
kubectl kustomize manifests/data/mongodb
git diff --check
```

## 참고

- [Cinder CSI chart 2.36.5](https://github.com/kubernetes/cloud-provider-openstack/tree/openstack-cinder-csi-2.36.5/charts/cinder-csi-plugin)
- [Cinder CSI 설정](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/cinder-csi-plugin/using-cinder-csi-plugin.md)
- [Kubernetes StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/)
