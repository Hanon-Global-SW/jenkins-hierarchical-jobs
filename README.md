# Jenkins Hierarchical Jobs Plugin

[![CI](https://github.com/jinrudals/jenkins-hierarchical-jobs/actions/workflows/ci.yml/badge.svg)](https://github.com/jinrudals/jenkins-hierarchical-jobs/actions/workflows/ci.yml)

GitLab MR 파이프라인 자동화를 위한 Jenkins Pipeline Step 플러그인.

기존 Jenkinsfile에서 `@NonCPS` 함수와 sandbox 제한 API로 처리하던 로직을 플러그인 step으로 대체하여, Script Security 승인 없이 안전하게 사용할 수 있습니다.

## Requirements

- Jenkins 2.580.1+ (LTS)
- Java 21 (빌드 시 필요, Jenkins parent POM 6.x 요구사항)

## Pipeline Steps

### `setParentEnv`

부모(upstream) 빌드의 환경변수를 현재 빌드에 주입합니다.

```groovy
setParentEnv()
```

- 부모 빌드의 모든 환경변수를 현재 빌드에 복사
- 이미 존재하는 변수는 덮어쓰지 않음
- 부모가 없으면 no-op (경고 로그만 출력)

### `abortOlderBuilds`

같은 Job에서 동일 MR 또는 동일 브랜치 조합으로 실행 중인 이전 빌드를 중단합니다.

```groovy
abortOlderBuilds()
```

- MR IID 기준 매칭 (우선), 브랜치 조합(source + target) 기준 매칭 (fallback)
- 이전 빌드의 MR/브랜치 정보는 upstream parent 환경변수에서 읽음
- `rawBuild`, `getCauses()` 등 sandbox 제한 API를 플러그인 내부에서 처리

매칭에 사용할 환경변수 이름을 리스트로 지정할 수 있습니다.

```groovy
abortOlderBuilds(['MR_IID', 'MR_SOURCE'])
```

- 리스트의 **모든 변수 값이 현재 빌드와 같은** 이전 빌드만 중단
- 현재 빌드에서 값이 비어 있는 변수가 있으면 no-op
- 인자를 생략하면 기존 `gitlabMergeRequestIid` / `gitlabSourceBranch` / `gitlabTargetBranch` 동작 유지

### `recursiveCreateAndTrigger`

리포지토리 경로에 따라 Jenkins Job을 자동 생성(폴더 포함)하고 트리거합니다.

```groovy
recursiveCreateAndTrigger(
    repoPath: 'group/project',
    defaultTemplate: 'MergeRequests/Template',
    defaultTargetName: '${REPO}/merge_request',  // optional
    skipPattern: '.*/experimental/.*',            // optional
    configuration: [                              // optional
        templateRule(
            pattern: '.*abel/ip.*',
            finalJobNamePattern: '${REPO}/ip-mr',
            templateName: 'bos_soc_design/abel/ip/MergeRequestTemplate'
        )
    ]
)
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `repoPath` | ✅ | 리포지토리 경로 (e.g. `group/project`) |
| `defaultTemplate` | ✅ | 기본 복사 대상 Job 이름 |
| `defaultTargetName` | | 생성될 Job 이름 패턴. `${REPO}`가 repoPath로 치환됨. 기본값: `${REPO}/merge_request` |
| `skipPattern` | | 매칭 시 Job 생성/트리거를 건너뛰는 regex |
| `configuration` | | `templateRule` 목록. pattern 매칭 시 해당 template/target 사용 |
| `syncExisting` | | `true`이면 이미 존재하는 Job의 config.xml이 template과 다를 때 template 내용으로 덮어씀 (빌드 이력 유지, 동일하면 skip). 기본값: `false` |

## Documentation

- [install.md](install.md) — 빌드 환경 구성 및 HPI 빌드 방법
- [deploy.md](deploy.md) — Jenkins에 플러그인 수동 배포 방법 및 필수 플러그인 목록

## CI / Release

- **CI** (`.github/workflows/ci.yml`): `main` push 및 PR마다 Java 21에서 `mvn clean verify`(테스트 + 정적 분석)를 실행하고, HPI를 아티팩트로 업로드합니다.
- **Release** (`.github/workflows/release.yml`): `v*` 태그(예: `v1.0.0`)를 push하면 태그 버전으로 `verify` 빌드 후 GitHub Release에 HPI를 첨부합니다.
  jenkinsci(update center)에는 배포하지 않습니다.

```bash
git tag v1.0.0 && git push origin v1.0.0
```

## Project Structure

```
.github/workflows/
├── ci.yml                               # PR/main 검증
└── release.yml                          # 태그 기반 GitHub Release
src/main/java/io/jenkins/plugins/mrautomation/
├── SetParentEnvStep.java
├── AbortOlderBuildsStep.java
├── RecursiveCreateAndTriggerStep.java
└── InjectEnvVarsAction.java
examples/
├── Jenkinsfile                          # recursiveCreateAndTrigger 사용 예제
├── test-parent.Jenkinsfile              # setParentEnv 테스트 (부모)
├── test-child.Jenkinsfile               # setParentEnv 테스트 (자식)
├── test-abort-parent.Jenkinsfile        # abortOlderBuilds 테스트 (부모)
├── test-abort-child.Jenkinsfile         # abortOlderBuilds 테스트 (자식)
├── test-recursive-parent.Jenkinsfile    # recursiveCreateAndTrigger 테스트 (부모)
└── test-recursive-child.Jenkinsfile     # recursiveCreateAndTrigger 테스트 (자식)
specs/
├── 001-jenkins-mr-plugin/               # setParentEnv spec
├── 002-abort-older-builds/              # abortOlderBuilds spec
└── 003-recursive-create-trigger/        # recursiveCreateAndTrigger spec
```
