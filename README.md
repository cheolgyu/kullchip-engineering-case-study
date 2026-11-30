# KullChip | 반려견 산책 기록과 워치 센서 실험

**같은 반려견을 가족이 번갈아 산책시키는데, 앞선 산책에서 무슨 일이 있었는지 알기 어려웠습니다.**

배변 위치를 지도에 남기는 기록에서 시작했습니다. 리드줄을 잡고 휴대폰을 꺼내기 어려워 워치 입력으로 넓혔고, 나중에는 반려견에게 부착한 워치 센서로 행동까지 읽을 수 있을지 실험했습니다.

**Android · Wear OS · Kotlin · Compose · Room · 온디바이스 ML**

**탐색하기** · [단절·저장 복구](#recording) · [ML0·ML1·ML2](#ml-design) · [평가와 제품 적용](#validation) · [서버·CI와 다른 설계](#more-designs)

## 산책 중의 불편이 다음 설계로

```mermaid
flowchart LR
    A["어디에서 배변했지?<br/>휴대폰 지도에 마커 기록"] --> B["산책 중 폰을 꺼내기 어렵다<br/>손목 워치에서 입력"]
    B --> C["입력도 자동으로 할 수 있을까?<br/>반려견 워치 센서 + 휴대폰 ML 실험"]
```

**ColaZZang**은 지도·이력·차트와 Phone/Wear 제어를 연결한 선행 앱입니다. **KullChip**은 그 과정에서 드러난 연결 단절·저장 순서·상태 소유 문제를 별도 저장소에서 다시 설계한 후속 프로젝트입니다. 센서 자동 판정은 연구 단계에서 제품 기준을 통과하지 못해 최종 **8.1을 봉인**했습니다.

[워치 마커를 현재 산책·GPS에 연결한 코드](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/cola-watch-marker.kt#L1-L30) · [두 프로젝트가 달라진 지점](docs/01-lineage.md)

<a id="recording"></a>

## 1. 워치는 보냈는데, 휴대폰이 저장하지 못했다면?

전송 완료만 보고 워치 기록을 지우면 휴대폰 저장 실패 때 다시 받을 수 없습니다. 그래서 **워치 보관 → 휴대폰 RAW 저장 → 저장 확인(ACK) → 확인된 묶음 정리**로 순서를 잡았습니다. 화면 표시나 모델 계산보다 원본 저장을 먼저 둡니다.

| 상황 | 구현한 처리 | 직접 확인하기 |
| --- | --- | --- |
| 여러 센서와 종료 요청이 함께 들어옴 | 유한 입력 큐와 단일 담당 모듈로 입력·저장·종료 대기 순서 관리 | [입력 owner](evidence/selected-source/android/SensorIngressOwner.kt#L30-L78) |
| 휴대폰 저장 실패·timeout | 성공 ACK를 보내지 않고 실패를 호출자에게 전달 | [commit → ACK 코드](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/commit-before-ack.kt#L1-L20) · [실패 테스트](evidence/selected-source/android/SensorIngressOwnerTest.kt#L91-L175) |
| 단절 뒤 재전송·잘못된 ACK | 묶음 보관, 내용·identity 검사, 확인된 순서대로 정리 | [재시작·손상·충돌 테스트](evidence/selected-source/android/SegmentedWearBatchSpoolTest.kt#L15-L96) |

이 정책은 연결 단절과 재시도에 대응하는 구조입니다. 저장장치 고장을 포함한 절대 무손실 보장은 아닙니다.

<a id="ml-design"></a>

## 2. 흔들리는 센서 값에서 행동의 순서까지

워치가 돌아가면 같은 움직임도 다른 축의 값이 됩니다. 한순간 고개를 숙였다고 배변 준비라고 단정할 수도 없습니다. **좌표 정렬, 몸짓 분류, 시간 흐름 해석**을 ML0·ML1·ML2의 서로 다른 책임으로 나눴습니다.

```mermaid
flowchart TB
    Raw["반려견 워치의 가속도·자이로<br/>휴대폰에 저장한 1초 창 · 50×6"] --> ML0["ML0 · 좌표 정렬<br/>학습 분류기가 아닌 결정론적 변환"]
    ML0 --> Body["ML1 · 몸짓 후보<br/>6개 축 · 26개 확률"]
    Body --> ML2["ML2 · 사건 후보<br/>확률 + 불확실도 · 32프레임의 순서"]
    ML0 --> Motion["별도 분기 · 이동 거리 / PDR 후보"]
    ML0 --> Leash["별도 분기 · leash 관계 후보<br/>ML2 입력에서 제외"]
```

센서는 워치가 수집하고, **정렬·추론·학습 정책은 휴대폰에서 실행**합니다. 모델이 바뀌었는데 예전 출력과 섞이지 않도록 상위 모델 SHA·축·라벨·입력 hash도 검사했습니다.

[좌표 정렬과 fallback](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/ml0-alignment.kt#L1-L36) · [ML2 입력 계보 검사](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/ml2-input-lineage.kt#L1-L42) · [모델별 입력·출력 상세](docs/09-detailed-case-study.md#ml-pipeline)

<a id="validation"></a>

## 3. 모델은 돌아가는데, 왜 제품에는 넣지 않았을까?

평가 스냅샷은 **실제 산책 10개 · IMU 약 164만 행**입니다. 겹치는 센서 창이 학습과 평가 양쪽에 들어가지 않도록 산책 단위로 나누고, 단순 기준선과 비교했습니다. 데이터 양과 모델 실행 성공만으로 사용자 가치를 판단하지 않았습니다.

| 확인한 것 | 제품 적용 판단 |
| --- | --- |
| PDR은 과거 데이터의 짧은 GNSS 공백에서 기준선보다 개선 | 단일 반려견 데이터 결과라 제품 경로 권한은 부여하지 않음 |
| ML1 학습 산출물과 앱 모델 파일의 SHA는 일치 | 학습에 쓰지 않은 산책에서 성능이 낮아 제품 사용 차단 |
| ML2 사건 표본과 독립 평가가 부족 | 탐지율·선행시간·오경보를 주장하지 않음 |

**지도·일기·리포트에는 관측과 사용자 확인 기록을 남기고, 미검증 자동 결과는 Model Lab 진단 범위로 제한했습니다.**

[평가 수치와 중단 판단](docs/03-validation.md) · [제품 적용 기준 코드](evidence/selected-source/android/ProductModelReadiness.kt#L152-L247) · [미합격 모델 차단 테스트](evidence/selected-source/android/ProductModelReadinessPolicyTest.kt#L274-L296)

<a id="more-designs"></a>

## 다른 설계도 살펴보기

| 궁금한 지점 | 이어서 볼 내용 |
| --- | --- |
| 폰·사람 워치·반려견 워치는 어떻게 연결했나? | [전체 구성도 · 전송/commit/ACK 순서 · 구현과 테스트](docs/08-system-and-build-map.md) |
| 공통 Docker에서 서버 5개를 어떻게 나눴나? | [과거 Rust 서버 · 공통 빌드 → 서비스 분기 그림](docs/09-detailed-case-study.md#server-build) |
| Android·서버·릴리스·Protobuf 검증은 어떻게 나눴나? | [원본의 CI 경로와 공개 사례집 CI](docs/08-system-and-build-map.md#source-ci) |
| 이전 앱의 어떤 병목을 다시 설계했나? | [ColaZZang의 위치 저장·지도 렌더링·Wear 동기화 문제](docs/09-detailed-case-study.md#field-bottlenecks) |

과거 원격 서버는 종료했으며 최종 8.1의 로컬 Phone/Wear 실행 구조와 구분합니다.

## 개발 범위

ColaZZang **2025.02–2026.01**, KullChip **2026.03–08**의 개인 프로젝트입니다. KullChip 구현·반복 검증에는 AI 에이전트를 활용했고, 문제·데이터·설계 경계·평가와 중단 판단은 직접 맡았습니다.

공개 자료는 봉인본의 선별 코드·테스트와 집계 결과입니다. 앱 전체 소스나 원본 위치 데이터는 포함하지 않습니다.

[상세 개발 기록 전체](docs/09-detailed-case-study.md) · [AI 활용과 책임](docs/05-ai-assisted-development.md) · [선별 코드 출처](evidence/selected-source/manifest.csv) · [주장 범위](docs/06-claims-boundary.md) · [English](README.en.md)

[![public-case-study-safety](https://github.com/cheolgyu/kullchip-engineering-case-study/actions/workflows/safety.yml/badge.svg)](https://github.com/cheolgyu/kullchip-engineering-case-study/actions/workflows/safety.yml)
