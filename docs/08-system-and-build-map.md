# KullChip 구성도와 코드 지도

[사례집 첫 화면](../README.md) · [설계 결정](04-engineering-decisions.md) · [검증 결과](03-validation.md) · [개인 개발 프로젝트 허브](https://github.com/cheolgyu/engineering-problem-solving-notes)

## 1. 최종 8.1: 휴대폰과 워치의 로컬 실행 구조

센서 수집·전송은 워치에, 저장·파생 처리·모델 판정은 휴대폰에 둡니다. Product App은 관측과 사용자 확인 기록을 보여주고, Model Lab은 미승격 후보를 진단하는 역할입니다. 과거 원격 서버는 이 최종 실행 경로에 넣지 않습니다.

```mermaid
flowchart TB
    Phone["Phone GNSS / 제품 명령"] --> Runtime["Mobile Runtime<br/>WalkRuntimeOwner"]
    Human["사람 시계"] --> Wear["Wear 수집<br/>GNSS · IMU / source-session-sequence"]
    Pet["반려견에게 부착한 시계"] --> Wear
    Wear --> Spool["bounded segment spool<br/>재전송할 batch 보관"]
    Spool --> Ingress["SensorIngressOwner<br/>유한 입력 큐 · 직렬 처리"]
    Runtime --> Ingress
    Ingress --> Journal["Room RAW journal<br/>batch commit"]
    Journal -->|commit 성공 후| ACK["batch identity 확인 · ACK"]
    ACK --> Spool
    Journal --> Derived["SensorDerivationOwner / ModelComputeOwner"]
    Derived --> Observed["관측 경로 · 사용자 확인 기록<br/>Product projection"]
    Observed --> UI["Product App<br/>지도 · 이력 · 일기 · 리포트"]
    Derived --> Candidate["ML0 / Motion-PDR / ML1 / ML2"]
    Candidate --> Lab["Model Lab<br/>후보 평가 · 오류와 품질 확인"]
    Candidate --> Gate["제품 가치 gate<br/>최종 8.1 자동 판정 미승격"]
```

<details>
<summary>구현·테스트 근거 펼치기 · 입력, 저장, 재전송, ACK, 모델 권한</summary>

### 어느 구현에서 확인할 수 있는가

| 책임 | 구현과 테스트 |
| --- | --- |
| 입력 소유와 순서 | [단일 IO owner·bounded channel](../evidence/selected-source/android/SensorIngressOwner.kt#L30-L78), [직렬 메시지 처리](../evidence/selected-source/android/SensorIngressOwner.kt#L134-L147), [테스트](../evidence/selected-source/android/SensorIngressOwnerTest.kt#L31-L89) |
| 저장 성공과 전송 성공 분리 | [journal commit과 timeout·예외 전파](../evidence/selected-source/android/SensorIngressOwner.kt#L198-L250), [commit 이후 ACK 전송 발췌](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/commit-before-ack.kt#L1-L20) |
| 연결이 끊긴 동안의 보관 | [배치 수·wire byte 상한과 중복 payload 검사](../evidence/selected-source/android/SegmentedWearBatchSpool.kt#L82-L107), [segment 동기화](../evidence/selected-source/android/SegmentedWearBatchSpool.kt#L237-L243), [재시작 복구·손상 격리](../evidence/selected-source/android/SegmentedWearBatchSpool.kt#L267-L305) |
| ACK가 가리키는 데이터 확인 | [batch·walk·Room batch identity 검사](../evidence/selected-source/android/WearSensorAckValidation.kt#L8-L27), [FIFO ACK·정리](../evidence/selected-source/android/SegmentedWearBatchSpool.kt#L157-L180), [테스트](../evidence/selected-source/android/WearSensorAckValidationTest.kt#L20-L33) |
| 계산 실행과 제품 노출의 차이 | [권한 미충족 시 delegate 미실행](../evidence/selected-source/android/AuthorityGatedMotionEngine.kt#L20-L48), [readiness 정책](../evidence/selected-source/android/ProductModelReadiness.kt#L152-L247), [검증 테스트](../evidence/selected-source/android/ProductModelReadinessPolicyTest.kt#L274-L296) |

spool의 파일 동기화는 레코드 수·시간 조건과 seal/flush에 따라 수행합니다. 매 센서 표본마다 즉시 fsync하는 구조가 아닙니다. 재전송·중복 검사·ACK 후 정리는 연결 단절에 대응하는 정책이며, 저장장치 고장까지 포함한 절대 무손실이나 전체 exactly-once 보장을 뜻하지 않습니다.

</details>

## 2. 전송·commit·ACK·원본 정리의 순서

```mermaid
sequenceDiagram
    participant W as Wear spool
    participant I as Phone ingress
    participant J as RAW journal
    W->>I: batch + source/session/sequence
    I->>J: durable batch commit 요청
    alt 저장 성공
        J-->>I: commit 성공 / batch identity
        I-->>W: commit 성공 후 ACK
        W->>W: ACK identity와 FIFO 순서 확인 후 정리
    else 저장 예외 또는 timeout
        J-->>I: 실패 결과
        Note over W,I: 성공 ACK 없이 원본 보관 / 재전송 대상 유지
    end
```

수집기는 성공을 먼저 반환하고 나중에 저장하지 않습니다. [durable 제출 결과를 기다리는 부분](../evidence/selected-source/android/SensorIngressOwner.kt#L96-L112)과 [commit 전 미완료·저장 실패·timeout 테스트](../evidence/selected-source/android/SensorIngressOwnerTest.kt#L91-L175)로 경계를 확인할 수 있습니다. 공개 owner 파일은 journal 인터페이스까지 보여주며 Room 트랜잭션 내부와 실제 ACK 전송은 별도 경계입니다.

## 3. ML 분기: 센서 값에서 제품 사실까지

[상세 기록의 ML 분기 그림과 입력 계약](09-detailed-case-study.md)은 ML0의 `50×6` 몸축 변환에서 Motion/PDR, ML1 몸짓, ML1 leash가 갈라지고 ML2가 몸짓 확률 `27×32`의 시간축을 읽는 구성을 보여줍니다. ML0는 학습된 행동 분류기가 아니며, leash는 ML2 입력에서 제외합니다.

- [ML0 정렬과 fallback 발췌](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/ml0-alignment.kt#L1-L36): 정렬 경로·품질과 RAW/feature 계보를 구분합니다.
- [ML2 입력 계보 발췌](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/ml2-input-lineage.kt#L1-L42): 축·라벨·상위 모델 SHA와 입력 hash를 확인합니다.
- [readiness 정책](../evidence/selected-source/android/ProductModelReadiness.kt#L152-L247): 학습 완료만으로 READY가 되지 않으며 ML1 권한이 없으면 ML2도 제품 의미를 얻지 못합니다.
- [PDR anchor·drift 경계](../evidence/selected-source/android/AnchoredPdrEngine.kt#L16-L88): 유효한 GNSS anchor와 frame을 검사하고, drift budget 초과 결과는 제품 사용 불가로 표시합니다. 진단용 좌표와 제품에서 사용할 권한을 구분합니다.

전체 feature assembler·ML1·ML2 모델 구현을 공개한 것은 아닙니다. 공개 발췌·선별 snapshot으로 설계 경계를 설명하고, 성능 판단은 [산책 단위 holdout과 baseline 비교](03-validation.md)로 분리합니다. 최종 미합격·봉인 결론을 유지합니다.

## 4. 과거 서버: 공통 Docker 빌드에서 5개 실행 서비스로

[상세 기록의 서버 분기 그림](09-detailed-case-study.md)은 공통·도메인 library 27개와 실행 서비스 5개를 나눈 역사적 서버 구성을 설명합니다. 동일 Dockerfile의 builder가 다섯 바이너리를 빌드하고 `SERVICE_NAME`에 따라 하나를 선택해 distroless 이미지에 복사합니다.

| 실행 서비스 | 맡은 영역 |
| --- | --- |
| `admin-api` | 관리자 API |
| `grpc-unary` | 계정·산책 등 단건 RPC |
| `grpc-relay` | live/share/SOS relay |
| `grpc-notifier` | FCM outbox 알림 처리 |
| `batch-server` | 주기적 batch 작업 |

[공통 빌드](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/shared-server-build.Dockerfile#L1-L10)와 [실행 이미지 분리](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/shared-server-build.Dockerfile#L12-L17)는 이미 공개한 원본 발췌입니다. GCP VM·GHCR·Cloudflare·Caddy를 잇는 배포는 역사적 개발 기록이며, 최종 8.1에서는 원격 결합을 종료했습니다. 현재 가동 중인 서비스나 AWS 시스템으로 표시하지 않습니다.

<a id="source-ci"></a>

## 5. 제품 원본의 검증 경로와 공개 사례집 CI 구분

원본 봉인 트리에는 workflow 10개가 있으며, 아래는 그중 주요 검증 경로입니다. 전체를 ‘4개 CI’ 또는 ‘모두 수동’이라고 묶지 않습니다.

| 원본의 주요 경로 | 설정에서 확인한 범위 |
| --- | --- |
| Android CI | 수동 실행. host contract, debug build/test/lint, Phone instrumentation, Wear instrumentation의 4개 job |
| Server CI | 수동 실행. PostgreSQL 준비 확인 후 Cargo workspace build/test |
| Android release | self-hosted Windows의 AAB build/audit와 artifact 업로드. Play 자동 배포 없음. 보존된 내부 ref 조건은 `8.0.0` |
| Proto check | `mvp/baseline`의 push/PR 경로 필터. 봉인 main 자동 실행 없음. [공통 proto와 Android 사본 drift 차단 발췌](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/proto-drift-guard.sh#L1-L20) |

**이 공개 사례집 자체의 CI는 별도**입니다. [safety.yml](../.github/workflows/safety.yml)은 공개 파일 privacy guard와 독립 Rust bounded-sync 예제의 fmt/clippy/test를 실행합니다. 이 결과를 Android 제품 전체·실기기 산책·모델 정확도 통과로 해석하지 않습니다. 독립 Rust 예제는 [합성 식별자로 재구성한 예제](../examples/bounded-sync/README.md)이며 원본 운영 코드 발췌와 구분합니다.
