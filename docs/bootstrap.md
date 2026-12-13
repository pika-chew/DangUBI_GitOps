# Argo CD bootstrap

## 구성

- Argo CD 설치와 업그레이드는 Ansible에서 관리한다.
- `bootstrap/`: AppProject 4개와 부모 Application `dangubi-root`를 등록한다.
- 부모는 이 레포의 `main` 브랜치에 있는 `apps/`를 재귀적으로 감시한다.
  기능 브랜치의 변경은 `main` 병합 후 반영된다.
- `apps/infra/platform.yaml`은 `manifests/infra/platform/`의 네임스페이스와 자원 쿼터를 배포한다.

## 프로젝트와 배포 대상

| AppProject | 배포 네임스페이스 | 담당 리소스 |
| --- | --- | --- |
| `dangubi-root` | `argocd` | 하위 Application만 |
| `dangubi-infra` | `kube-system`, `metallb-system`, `argo-rollouts`, `external-secrets`, `mysql-operator`, `dangubi-data`, `dangubi` | 플랫폼, Namespace, PV, StorageClass, CRD 등 |
| `dangubi-data` | `dangubi-data` | MySQL, MongoDB, Kafka, Kafka Connect |
| `dangubi-workloads` | `dangubi` | Command, Query |

`dangubi`와 `dangubi-data`를 이후 A/B 작업의 기본 네임스페이스로 사용한다.
AppProject와 부모 Application은 Ansible로 설치한 Argo CD의 `argocd` 네임스페이스에 등록한다.
업무·데이터 및 플랫폼 컨트롤러용 네임스페이스는 `manifests/infra/platform/`에서 관리한다.

하위 Application에는 위 표의 `spec.project`와 `spec.destination.namespace`를 지정한다.
업무와 데이터 프로젝트는 클러스터 범위 리소스 및 ResourceQuota·LimitRange 변경을 허용하지 않는다.
AppProject 이름에 `dangubi-`를 붙여 다른 프로젝트와 구분한다.

root·data·workloads 프로젝트는 이 GitOps 레포만 허용한다.
infra 프로젝트는 Cinder CSI, External Secrets Operator, MySQL Operator, Percona Operator, Argo Rollouts의 Helm 차트 저장소도 허용한다.
외부 Helm chart를 추가로 도입할 때 해당 프로젝트에 정확한 chart 저장소 URL을 추가한다.
Operator를 도입하면 컨트롤러·CRD는 infra에서, 클러스터 정의는 data에서 관리한다.
Calico와 OpenStack CCM은 기존 Ansible에서 계속 관리한다.

## 적용 전 확인

Ansible로 Argo CD를 설치한 뒤 클러스터 관리자 권한의 kubeconfig가 있는 실행 노드에서
이 레포의 루트를 기준으로 작업한다. 대상 클러스터, Argo CD 기동 상태와 필요한 CRD를 확인한다.

```sh
kubectl config current-context
kubectl get nodes
kubectl -n argocd get deployments,statefulsets
kubectl get crd applications.argoproj.io appprojects.argoproj.io
```

비공개 레포라면 root 등록 전에 Argo CD에 읽기용 인증 정보를 설정한다.
인증 정보의 실제 값이나 kubeconfig는 Git에 커밋하지 않는다.

## root와 프로젝트 등록

```sh
kubectl apply -f bootstrap/root-project.yaml
kubectl apply -f bootstrap/infra-project.yaml
kubectl apply -f bootstrap/data-project.yaml
kubectl apply -f bootstrap/workloads-project.yaml
kubectl apply -f bootstrap/root-app.yaml

kubectl -n argocd get appprojects
kubectl -n argocd get applications
kubectl -n argocd get application dangubi-root \
  -o jsonpath='{.status.sync.status}{" "}{.status.health.status}{"\n"}'
```

root의 `Synced`와 `Healthy`를 확인한다. 동기화에 실패하면 다음 명령으로 원인을 확인한다.

```sh
kubectl -n argocd describe application dangubi-root
```

## 플랫폼 네임스페이스와 자원 쿼터

`dangubi-platform` Application은 `dangubi-infra` 프로젝트로 다음 네임스페이스를 생성한다.

- `dangubi`: Command, Query
- `dangubi-data`: MySQL, MongoDB, Kafka, Kafka Connect
- `metallb-system`: MetalLB
- `argo-rollouts`: Argo Rollouts
- `external-secrets`: External Secrets Operator
- `mysql-operator`: MySQL Operator

기존 `kube-system`과 별도로 설치한 `argocd`는 이 Application에서 관리하지 않는다.
여러 네임스페이스를 다루므로 Kustomize의 공통 `namespace` 변환은 사용하지 않는다.
MetalLB Speaker에 필요한 privileged Pod Security 라벨은 `metallb-system`에만 지정한다.
설정 근거는 [MetalLB 설치 문서](https://metallb.io/installation/)를 따른다.

Namespace에는 `Prune=false,Delete=false`를 지정한다. 플랫폼 Application의 자동 prune이나
Argo CD를 통한 Application 연쇄 삭제가 Namespace 내부의 DB·PVC까지 삭제하지 않도록 한다.
이는 Kubernetes API로 Namespace를 직접 삭제하는 작업까지 막지는 않는다.
설정 근거는 [Argo CD sync options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)를 따른다.

Application의 sync wave `-30`은 부모가 하위 Application을 등록하는 순서에 사용한다.
다른 Application이 플랫폼 내부 리소스의 Ready 상태를 반드시 기다리게 하는 설정은 아니다.
최초 플랫폼 동기화 후 네임스페이스가 생성됐는지 확인하고 컨트롤러·DB 배포를 진행한다.

2026-11-05에 사용자가 조회한 Worker Allocatable을 초기 예산의 기준으로 사용한다.
Control Plane 3대의 자원은 업무·데이터 배포 예산에 포함하지 않는다.

| Worker | Allocatable CPU | Allocatable 메모리 |
| --- | --- | --- |
| `k8s-worker-1` | 8 | 15241028Ki, 약 14.5350Gi |
| `k8s-worker-2` | 8 | 15241036Ki, 약 14.5350Gi |
| `k8s-worker-3` | 8 | 15241024Ki, 약 14.5350Gi |
| `k8s-worker-4` | 8 | 30699324Ki, 약 29.2772Gi |

합계는 CPU 32, 메모리 76422412Ki, 약 72.8821Gi다.
이 값은 현재 사용량이나 여유량이 아니라 노드의 Pod 할당 가능 상한이다.

`resourcequotas.yaml`은 아래 초기 한도를 적용한다. 값은 성능 측정으로 확정한 운영 한도가 아니며,
B의 실제 chart와 앱 자원 설정을 대조하고 필요하면 변경한다.

| Namespace | CPU requests 합계 | 메모리 requests 합계 | 메모리 limits 합계 |
| --- | --- | --- | --- |
| `dangubi-data` | 16 | 40Gi | 48Gi |
| `dangubi` | 8 | 8Gi | 12Gi |

데이터 계층의 기준 후보는 MySQL 3개, MongoDB 3개, Kafka 겸용 3개, Router 2개와
Connect 2개다. 기존 배치 초안의 후보 자원으로 계산하면 CPU requests 8.7,
메모리 requests 32.5Gi, 메모리 limits 34.5Gi다. 이 중 일부 값을 실제로 변경하거나
Operator·exporter·보조 컨테이너를 추가하면 해당 사용량도 쿼터에 포함한다.
기존 초안의 별도 Jenkins·relay 배치는 현재 구성에 그대로 적용하지 않는다.

업무 앱은 Command 초기 2개에서 4개 비교 시험, Query blue-green 시 최대 4개를 고려한 예산이다.
예를 들어 내장 relay를 포함한 Command가 Pod당 CPU request 0.75, 메모리 request 1.25Gi,
메모리 limit 1.5Gi이고 Query가 각각 0.5, 0.75Gi, 1Gi라면, 4개씩 실행할 때
CPU requests 5, 메모리 requests 8Gi, 메모리 limits 10Gi다.
이는 예산 산정을 위한 예시이며 앱별 리소스 설정은 이후 실제 사용량으로 확정한다.
예시대로 requests 8Gi를 모두 사용하면 추가 surge·검증 Pod를 위한 여유가 없으므로
증설과 배포의 동시 실행을 제한하거나 쿼터를 먼저 조정한다.

두 네임스페이스의 CPU requests 상한 합계는 24, 메모리 requests는 48Gi,
메모리 limits는 60Gi다. Worker 전체 대비 CPU requests 8, 메모리 limits 약 12.8821Gi를
플랫폼 및 기타 사용량을 위한 예산상 여유로 남긴다. ResourceQuota는 이 여유를 시스템용으로
예약하거나 노드별 배치·장애 복구를 보장하지 않는다. 기존 시스템 Pod의 실제 사용량은 별도 확인한다.
가장 큰 Worker가 사라지면 잔여 메모리는 약 43.6049Gi이므로, limits 60Gi를 모두 사용하는
부하의 재배치를 보장할 수 없다. 노드별 affinity·스토리지와 장애 시 축소 운영을 별도로 검증한다.

쿼터 적용 후 해당 네임스페이스의 컨테이너에는 CPU·메모리 requests와 메모리 limits가 필요하다.
chart의 보조 컨테이너, init container, 초기화·업그레이드 Job에도 해당 필드를 지정한다.
CPU limits와 PVC 개수·저장소 용량 쿼터는 이번에 강제하지 않는다.
LimitRange의 자동 기본값도 적용하지 않으므로 배포 파일에 자원 설정을 명시한다.
동작 근거는 [Kubernetes ResourceQuota 문서](https://kubernetes.io/docs/concepts/policy/resource-quotas/)를 따른다.

`main` 병합 및 root 동기화 후 실행 노드에서 확인한다.

```sh
kubectl -n argocd get application dangubi-platform
kubectl get namespace dangubi dangubi-data metallb-system argo-rollouts external-secrets mysql-operator
kubectl -n dangubi-data describe resourcequota dangubi-data-compute
kubectl -n dangubi describe resourcequota dangubi-workloads-compute
```

다음 단계인 Cinder CSI와 공통 StorageClass의 구성·확인 절차는 [storage.md](storage.md)를 따른다.

## External Secrets Operator

`dangubi-external-secrets` Application은 공식 chart `2.14.0`으로 Operator, 검증 웹훅,
인증서 컨트롤러와 CRD를 설치한다. 기존 Argo CD에는 병합 후 `kubectl apply -f bootstrap/infra-project.yaml`로
chart 저장소와 대상 네임스페이스 허용을 반영한다. `dangubi-platform` 동기화로 `external-secrets`
네임스페이스가 생겼는지 확인한 뒤 Operator의 준비 상태를 확인한다.

```sh
kubectl -n argocd get application dangubi-external-secrets
kubectl -n external-secrets get deployments
kubectl get crd externalsecrets.external-secrets.io clustersecretstores.external-secrets.io
```

같은 Application이 `manifests/infra/external-secrets`의 네임스페이스별 `SecretStore/vault`(dangubi, dangubi-data)와
Vault TokenReview 전용 SA를 함께 배포한다. Vault 쪽 role(`eso-dangubi`, `eso-dangubi-data`)과 policy는 Vault에서 별도로 구성한다.
Secret 생성 여부는 Store가 준비된 뒤 `ExternalSecret`의 Ready 상태로 확인한다.

## MySQL Operator

`dangubi-mysql-operator`는 공식 chart `2.3.1`로 MySQL Operator와 `InnoDBCluster` CRD를 설치한다.
Operator는 `mysql-operator` 네임스페이스에 한 개를 실행하고 `dangubi-data`를 감시한다.
이미 다른 MySQL Operator가 같은 범위를 감시한다면 기존 설치의 관리 주체를 확인한다.
기존 Argo CD에는 병합 후 `kubectl apply -f bootstrap/infra-project.yaml`로 chart 저장소와 대상
네임스페이스 허용을 반영한다. MySQL 클러스터를 등록하기 전에 아래 준비 상태를 확인한다.

```sh
kubectl -n mysql-operator rollout status deployment/mysql-operator --timeout=300s
kubectl wait --for=condition=Established crd/innodbclusters.mysql.oracle.com --timeout=120s
```

## MongoDB Operator

`dangubi-mongodb-operator`는 Percona의 `psmdb-operator-crds`와 `psmdb-operator` chart
`1.23.1`을 사용한다. 컨트롤러는 `dangubi-data`에 설치하고 해당 네임스페이스만 감시한다.
기존 Argo CD에는 갱신된 `bootstrap/infra-project.yaml`을 적용해 chart 저장소를 허용한다.
MongoDB Application을 동기화하기 전에 컨트롤러와 CRD가 준비됐는지 확인한다.

```sh
kubectl -n dangubi-data rollout status deployment/dangubi-mongodb-operator-psmdb-operator --timeout=300s
kubectl wait --for=condition=Established crd/perconaservermongodbs.psmdb.percona.com --timeout=120s
```

## Argo Rollouts

`dangubi-argo-rollouts` Application은 Helm 차트 `2.43.11`로 클러스터에 CRD를 등록하고
컨트롤러 `v1.10.2`를 `argo-rollouts` 네임스페이스에 배포한다. `dangubi-platform`이
네임스페이스를 만들고, 컨트롤러는 `dangubi`의 Query API Rollout을 포함해 클러스터 범위의
Rollout을 관리한다.

기존 Argo CD에는 `main` 병합 후 아래 명령으로 갱신된 차트 저장소 허용 설정을 반영한다.

```sh
kubectl apply -f bootstrap/infra-project.yaml
```

Query API Rollout을 배포하기 전에 Application이 `Synced`와 `Healthy`인지 확인하고,
컨트롤러 Deployment와 `Rollout` CRD가 준비될 때까지 기다린다.

```sh
kubectl -n argocd get application dangubi-argo-rollouts
kubectl -n argo-rollouts rollout status deployment/argo-rollouts --timeout=300s
kubectl wait --for=condition=Established crd/rollouts.argoproj.io --timeout=120s
```

## Argo CD Notifications

`dangubi-argocd-notifications` Application은 `dangubi-argocd-notifications` 프로젝트로 `argocd` 네임스페이스의
`argocd-notifications-cm`과 Slack 토큰 ExternalSecret을 관리한다. Slack 앱·Vault 준비와 확인 절차는
[argocd-notifications.md](argocd-notifications.md)를 따른다.

## 변경과 삭제

root는 자동 동기화와 self-heal을 활성화하고, 자식 Application의 자동 prune은 비활성화한다.
`apps/`에서 파일을 삭제해도 대응하는 Application은 자동 삭제되지 않는다.
삭제 시 해당 Application의 finalizer와 관리 대상을 확인하고 수동으로 정리한다.
이 설정은 자식 Application 자체의 동기화·prune 설정을 변경하지 않는다.

`bootstrap/`은 root의 감시 대상이 아니다. AppProject나 root를 변경하면
리뷰 후 `kubectl apply -k bootstrap`으로 재적용한다.
AppProject의 권한 제한은 Git 쓰기 권한과 Argo CD 사용자 RBAC 설정을 대신하지 않는다.

## 로컬 확인

```sh
kubectl kustomize bootstrap
kubectl kustomize manifests/infra/platform
git diff --check
```

첫 명령은 Application 1개와 AppProject 4개를 렌더링한다.
렌더링 검증과 실제 클러스터의 기동·동기화 검증은 별도로 수행한다.

## 참고

- [Declarative setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
