# week3 이연호

## 수행 범위

| 과제 | 수행 여부 |
| --- | --- |
| 과제 1. 일반 YAML·Kustomize·Helm 비교 | 수행 |
| 과제 2. GitHub Actions·GHCR·Kubernetes 연동 | 수행 |
| 과제 3. Argo CD 연동과 GitOps | 수행 |
| 딥다이브 | 미수행 |

- 개인 실습 저장소: https://github.com/dldusgh318/k8s-cicd-lab (비공개)
- GHCR 이미지: `ghcr.io/dldusgh318/nginx-api` (Public)

## 실습 환경

| 항목 | 버전 |
| --- | --- |
| 클러스터 | kind v0.32.0, 단일 노드 (`kind-cicd`) |
| Kubernetes | v1.36.1 |
| kubectl | v1.36.3 |
| Helm | v4.2.3 |
| Argo CD | v3.6.4 |
| GitHub Actions self-hosted runner | 2.338.2 (macOS ARM64) |
| 사용한 이미지 | `nginx:alpine`, `ghcr.io/dldusgh318/nginx-api:<커밋 SHA>` |

---

# 과제 1. 일반 YAML, Kustomize, Helm으로 배포하고 비교하기

같은 `nginx:alpine`을 세 방식으로 각각 `cicd-plain`, `cicd-kustomize`, `cicd-helm` namespace에 배포했고, 세 곳 모두 port-forward 후 `curl`로 `Welcome to nginx!` 페이지를 확인했습니다.

```bash
kubectl apply -n cicd-plain -f deploy/plain/
kubectl apply -n cicd-kustomize -k deploy/kustomize/overlays/dev/
helm upgrade --install nginx deploy/helm/nginx -n cicd-helm
```

### 디렉터리 구조

```text
deploy/
├── plain/                  # Deployment, Service 그대로
├── kustomize/
│   ├── base/               # 공통 Deployment, Service
│   └── overlays/
│       ├── dev/            # replicas: 1
│       └── prod/           # replicas: 2
└── helm/nginx/
    ├── Chart.yaml
    ├── values.yaml         # replicaCount, image
    └── templates/          # {{ }}로 값이 들어갈 자리를 비워둔 YAML
```

### 주요 파일

일반 YAML은 Deployment(`nginx:alpine`, 포트 80)와 ClusterIP Service(`port: 80`, `targetPort: 80`)이고, namespace는 파일에 적지 않고 배포할 때 지정했습니다.

Kustomize overlay (dev, prod는 `count: 2`)

```yaml
resources:
  - ../../base
replicas:
  - name: nginx
    count: 1
```

Helm `values.yaml`

```yaml
replicaCount: 1
image:
  repository: nginx
  tag: alpine
service:
  port: 80
```

### 렌더링 결과 확인

```bash
kubectl kustomize deploy/kustomize/overlays/dev   # replicas: 1
kubectl kustomize deploy/kustomize/overlays/prod  # replicas: 2
helm template nginx deploy/helm/nginx              # replicas: 1, image: nginx:alpine
helm template nginx deploy/helm/nginx --set replicaCount=2 --set image.tag=1.27-alpine
```

base는 하나인데 dev, prod 결과가 다르게 나왔고, Helm은 `--set`으로 값만 바꿔도 replicas와 image가 바뀌었습니다. 세 방식 모두 최종적으로는 같은 Deployment + Service를 만듭니다. 도구는 YAML을 만드는 단계까지만 관여하고, 그 뒤 동작은 Kubernetes가 똑같이 처리합니다.

### 비교표

| 비교 항목 | 일반 YAML | Kustomize | Helm |
| --- | --- | --- | --- |
| 공통 설정 재사용 | 안 됨. 필요하면 파일을 복사 | base를 overlay가 가져다 씀 | 템플릿 하나를 values로 채워 씀 |
| dev/prod 나누는 방식 | 환경별로 파일을 통째로 복사 | overlay에 다른 부분만 적음 | 환경별 values 파일을 따로 둠 |
| 이미지·replicas 바꾸는 위치 | YAML 본문 | overlay의 `kustomization.yaml` | `values.yaml` 또는 `--set` |
| 장점 | 가장 단순하고 쓴 그대로 배포됨 | 원본이 순수 YAML이라 읽기 쉽고 kubectl에 내장 | 바꿀 값이 `values.yaml` 한 곳에 모여 있음, 설치 이력 관리 |
| 불편했던 점 | 환경이 늘면 복사본도 늘어남 | base와 overlay를 같이 보면서 차이를 찾아야 함 | 템플릿의 `{{ }}` 때문에 읽기 어렵고, values에 없는 값은 템플릿을 고쳐야 함 |
| 선택할 상황 | 환경이 하나인 간단한 배포 | 내 서비스를 dev/prod로 나눠 관리할 때 | 남에게 배포할 패키지를 만들거나 남이 만든 차트를 설치할 때 |

직접 써봤을 때는 Helm이 가장 편했습니다. Kustomize는 base와 overlay를 나란히 보면서 어디가 다른지 따져야 했는데, Helm은 `values.yaml`만 보면 됐습니다.

---

# 과제 2. GitHub Actions·GHCR·Kubernetes 연동

### 구성

```text
main에 push (app/** 또는 ci.yml 변경)
  → [build] GitHub-hosted runner: 이미지 빌드(amd64, arm64) → GHCR에 :<커밋 SHA> 태그로 push
  → [deploy] 내 맥의 self-hosted runner: 이번 이미지로 cicd-ci namespace에 배포
  → kind 노드가 GHCR에서 이미지를 받아 Pod 실행
```

GitHub-hosted runner는 제 맥의 kind에 접근할 수 없어서, 빌드 job과 배포 job을 나누고 배포 job만 제 맥의 self-hosted runner에서 실행했습니다. runner는 저장소 폴더 밖(`~/Desktop/클클/actions-runner`)에 설치했습니다.

처음 배포 때는 GHCR 패키지가 Private이라 kind가 이미지를 받지 못했고, 패키지를 Public으로 바꾼 뒤 job을 다시 실행해 성공했습니다. 소스 저장소는 비공개 그대로이고, 공개된 것은 이미지 내용(nginx:alpine + nginx.conf)뿐입니다.

### 워크플로 (`.github/workflows/ci.yml`, 과제 2 시점)

```yaml
name: ci

on:
  push:
    branches: [main]
    paths:
      - "app/**"
      - ".github/workflows/ci.yml"
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.meta.outputs.image }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: echo "image=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/nginx-api:${GITHUB_SHA}" >> "$GITHUB_OUTPUT"
      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: app
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.image }}

  deploy:
    needs: build
    runs-on: [self-hosted, macOS]
    permissions:
      contents: read
    env:
      IMAGE: ${{ needs.build.outputs.image }}
      KUBE_CONTEXT: kind-cicd
    steps:
      - uses: actions/checkout@v4
      - shell: bash
        run: |
          set -euo pipefail
          kubectl set image --local -f deploy/ci/deployment.yaml nginx="$IMAGE" -o yaml \
            | kubectl --context "$KUBE_CONTEXT" -n cicd-ci apply -f -
          kubectl --context "$KUBE_CONTEXT" -n cicd-ci apply -f deploy/ci/service.yaml
          kubectl --context "$KUBE_CONTEXT" -n cicd-ci rollout status deployment/nginx-api --timeout=180s
```

`deploy/ci/`에는 Deployment `nginx-api`(컨테이너 `nginx`, 포트 8080)와 Service `nginx-api`(`port: 80`, `targetPort: 8080`)를 두었습니다.

### v1 → v2 비교

`app/nginx.conf`의 `version`만 `v1`에서 `v2`로 바꿔 push했고, 이미지 태그나 배포 명령은 직접 건드리지 않았습니다.

| 항목 | v1 (Actions 실행 #1) | v2 (Actions 실행 #2) |
| --- | --- | --- |
| 소스 커밋 SHA | `65b791fba193449dfaacf731581e1d7f95643f8` | `5bb6e67f29a79b33a6622ab840e1d6a942b59396` |
| GHCR 이미지 태그 | `nginx-api:65b791f...` | `nginx-api:5bb6e67...` |
| Deployment 이미지 | `ghcr.io/dldusgh318/nginx-api:65b791f...` | `ghcr.io/dldusgh318/nginx-api:5bb6e67...` |
| Pod 이름 / 이미지 | `nginx-api-5fbf9477cd-25zzv` / `:65b791f...` | `nginx-api-5f7c8f5999-lmvmr` / `:5bb6e67...` |
| rollout 이력 | REVISION 1 | REVISION 2 |
| `/api/hello` 응답 | `"version":"v1"` | `"version":"v2"` |

v2는 push만으로 실행됐고(`Triggered via push`), 소스 SHA → 이미지 태그 → Deployment → Pod → 응답까지 모두 새 SHA로 바뀌었습니다. Pod 이름 가운데(ReplicaSet)가 바뀐 것은 이미지가 바뀌면서 Deployment가 새 ReplicaSet을 만들었기 때문입니다.

SHA 태그는 어떤 커밋으로 만든 이미지인지 알려주는 이름일 뿐이고 덮어쓸 수도 있습니다. 이미지 내용 자체를 고정하는 것은 `@sha256:...` digest입니다.

---

# 과제 3. Argo CD 연동과 GitOps

### 구성

1. Argo CD 설치 (`argocd` namespace)
2. 읽기 전용 deploy key를 만들어 GitHub 저장소에 공개키를 등록하고, Argo CD에 개인키로 저장소를 연결 (권한 `Read`, 연결 `Successful`). 키는 저장소 밖 `~/.ssh`에 두었습니다.
3. `deploy/gitops/`에 Deployment·Service를 두고, Argo CD Application이 이 경로의 `main`을 `cicd-gitops`에 배포하도록 설정
4. 워크플로의 deploy job을 `update-manifest` job으로 바꿔, 클러스터에 직접 배포하지 않고 `deploy/gitops`의 image만 새 SHA로 바꿔 commit하도록 수정

### Argo CD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-api
  namespace: argocd
spec:
  project: default
  source:
    repoURL: git@github.com:dldusgh318/k8s-cicd-lab.git
    targetRevision: main
    path: deploy/gitops
  destination:
    server: https://kubernetes.default.svc
    namespace: cicd-gitops
  syncPolicy:
    automated: {}
    syncOptions:
      - CreateNamespace=true
```

처음에는 `automated` 없이 등록했습니다. 등록 직후에는 클러스터에 아무것도 없어서 `Missing` / `OutOfSync`였고, SYNC를 누른 뒤 `Healthy` / `Synced`가 되었으며 `/api/hello` 응답이 `v2`로 나왔습니다.

### 워크플로 변경 (`update-manifest` job)

```yaml
  update-manifest:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      contents: write
    env:
      IMAGE: ${{ needs.build.outputs.image }}
    steps:
      - uses: actions/checkout@v4
      - shell: bash
        run: |
          set -euo pipefail
          sed -i -E "s#(image: ).*nginx-api:.*#\1${IMAGE}#" deploy/gitops/deployment.yaml
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add deploy/gitops/deployment.yaml
          git commit -m "chore(gitops): nginx-api 이미지를 ${GITHUB_SHA}로 갱신"
          git push
```

이제 Actions는 클러스터에 접근하지 않아서 self-hosted runner가 필요 없습니다. 워크플로는 `app/**`와 `ci.yml`이 바뀔 때만 실행되기 때문에, 봇이 `deploy/gitops`를 commit해도 빌드가 다시 돌지 않습니다.

### 자동 배포 결과 (v2 → v3)

자동 동기화를 켜고 응답을 `v3`로 바꿔 push했습니다.

| 순서 | 내용 |
| --- | --- |
| 소스 커밋 A | `ab65e28c748434ff1ed4bb548c59603c1faba5b6` (응답 v3, 직접 push) |
| 이미지 | `ghcr.io/dldusgh318/nginx-api:ab65e28...` (Actions 실행 #3) |
| 설정 커밋 B | `73b5f1a` `chore(gitops): nginx-api 이미지를 ab65e28...로 갱신` (작성자 `github-actions[bot]`) |
| Argo CD | 버튼을 누르지 않고 `73b5f1a`로 자동 Sync, `Healthy` / `Synced` |
| 클러스터 | 새 ReplicaSet `nginx-api-66fbcf9764`(rev 2), 이미지 `:ab65e28...` |
| 응답 | `"version":"v3"` |

이미지 태그는 소스 커밋 A의 SHA이고, Argo CD가 동기화한 것은 설정 커밋 B입니다. 두 SHA는 다릅니다.

### CI/CD 흐름

```text
[과제 2: Push 방식]
코드 push → Actions(build): 이미지 빌드 → GHCR
          → Actions(deploy, 내 맥 runner): kubectl apply ──▶ kind

[과제 3: Pull 방식, GitOps]
코드 push (A) → Actions(build): 이미지 :A 빌드 → GHCR
              → Actions(update-manifest): deploy/gitops의 image를 :A로 바꿔 commit (B)
                                                         │
              kind 안의 Argo CD ◀── Git(main)을 읽음 ──────┘
              → Git과 클러스터가 다르면 Sync → kind가 GHCR에서 :A 이미지를 받아 실행
```

### GitOps 질문 답변

**1. 선언적 상태**

> Git에는 실행 명령 대신 어떤 원하는 상태를 저장하나요? 이미지, replicas, Service를 예로 설명하세요.

Git에는 `kubectl apply`, `kubectl scale` 같은 실행 명령이 아니라 "이렇게 떠 있어야 한다"는 원하는 상태를 저장합니다. 실습에서는 `deploy/gitops/`에 `image: ...:<SHA>`, `replicas: 1`, Service의 `port: 80 → targetPort: 8080`을 적어두었고, Argo CD가 클러스터를 이 상태로 맞췄습니다. 컨트롤 플레인이 etcd에 저장된 상태로 클러스터를 맞추는 것을 Git 단위로 옮긴 것이라고 이해했습니다.

**2. 버전과 변경 이력**

> commit·PR·리뷰를 통해 누가 무엇을 바꿨는지 어떻게 확인하고, 어떤 배포가 승인됐는지 어떻게 추적하나요?

배포 상태가 Git 커밋으로 바뀌기 때문에 `git log`로 누가 언제 무엇을 바꿨는지 볼 수 있습니다. 실습에서 설정 커밋 `73b5f1a`는 `github-actions[bot]`이 만들었고, Argo CD 화면에도 `Synced to main (73b5f1a)`와 작성자가 표시됐습니다. 사람이 바꿀 때 PR과 리뷰를 거치게 하면 어떤 배포가 승인됐는지도 추적할 수 있습니다.

**3. Pull 방식**

> GitHub Actions가 클러스터에 명령을 보내는 방식과, Argo CD가 Git을 읽어 적용하는 방식은 접근 경로와 역할이 어떻게 다른가요?

과제 2는 Actions가 클러스터에 직접 배포 명령을 보내는 방식이라, 로컬 kind에 접근하려면 제 맥에 self-hosted runner가 필요했습니다. 과제 3은 클러스터 안의 Argo CD가 Git 저장소를 읽어 오는 방식이라, Actions는 Git에 커밋만 하고 클러스터에는 접근하지 않습니다. 그래서 runner를 꺼도 배포됐고, 외부에는 Git 읽기 권한(deploy key)만 주면 됐습니다.

**4. 상태 조정**

> 원하는 상태와 실제 상태의 차이는 무엇이며, Argo CD는 이를 어떻게 감지하고 동기화하나요?

원하는 상태는 Git의 `deploy/gitops/`, 실제 상태는 클러스터의 `cicd-gitops`입니다. Argo CD는 Git을 주기적으로 확인해서 둘을 비교하고, 다르면 `OutOfSync`로 표시합니다. 처음 등록했을 때는 클러스터에 아무것도 없어서 `OutOfSync` / `Missing`이었고, 자동 동기화를 켠 뒤에는 봇 커밋을 감지해 자동으로 Sync했습니다.

**5. 드리프트 (실습하지 않음)**

> `kubectl scale`로 직접 바꾼 replicas는 Git과 어떤 차이를 만드나요? 자동 동기화와 `selfHeal`의 역할을 구분하세요.

`kubectl scale`로 replicas를 3으로 바꾸면 Git(1)과 클러스터(3)가 달라집니다. 자동 동기화는 Git이 바뀌었을 때 반영하는 기능이라 이 경우에는 `OutOfSync` 표시만 합니다. `selfHeal`을 켜면 클러스터가 Git과 달라진 것도 다시 1로 되돌립니다.

**6. 삭제와 복구 (실습하지 않음)**

> `prune`을 켜면 Git에서 삭제된 리소스는 어떻게 되나요? 이전 이미지 참조로 Git을 되돌리고 동기화하면 어떻게 복구되나요?

`prune`을 켜면 Git에서 지운 리소스를 클러스터에서도 지우고, 끄면 클러스터에 남겨둡니다. 이전 버전으로 돌아갈 때는 클러스터를 직접 고치지 않고, Git의 image를 이전 SHA로 되돌리는 커밋(`git revert` 등)을 만들면 Argo CD가 그 상태로 다시 맞춥니다.

**7. CI와 CD의 책임**

> 코드·이미지를 만드는 단계와 배포 상태를 반영하는 단계를 각각 누가 맡나요? 이미지 push만으로 Argo CD가 새 이미지를 알아서 배포하는지 설명하세요.

이미지를 만들고 Git의 image 참조를 바꾸는 것(CI)은 GitHub Actions가, Git의 상태를 클러스터에 반영하는 것(CD)은 Argo CD가 맡습니다. Argo CD는 GHCR이 아니라 Git만 보기 때문에, 자동 동기화가 켜져 있어도 GHCR에 이미지를 push하는 것만으로는 배포되지 않습니다. Git의 image가 새 SHA로 바뀌어야 Argo CD가 차이를 감지합니다.

---

## 해결하지 못한 문제

- 첫 배포 때 GHCR 패키지가 Private이라 kind가 이미지를 받지 못했습니다. 패키지를 Public으로 바꿔 해결했습니다.
