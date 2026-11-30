# KullChip | 반려견 산책 기록과 워치 센서 실험

가족이 번갈아 하는 산책을 기록하려고 시작했습니다. 휴대폰·워치 기록 앱 **ColaZZang**에서, 워치 센서 수집과 온디바이스 분석을 실험한 **KullChip**으로 확장했습니다.

**Android · Wear OS · Kotlin · Compose · Room · 온디바이스 ML**

## 직접 설계한 세 가지

- **저장 확인 후 워치 기록 정리.** 휴대폰에 저장됐다는 응답을 받은 묶음부터 정리하도록 순서를 정했습니다. [저장 → ACK 코드](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/commit-before-ack.kt#L1-L20)
- **한곳에서 센서 처리 순서 관리.** 여러 센서의 입력·저장·종료 대기를 유한 큐와 단일 담당 모듈로 처리합니다. [입력 처리 코드](evidence/selected-source/android/SensorIngressOwner.kt#L30-L78)
- **미검증 모델의 제품 노출 차단.** 모델 파일·독립 산책 평가·제품 가치 기준이 맞지 않으면 결과를 제품에 허용하지 않습니다. [적용 기준 코드](evidence/selected-source/android/ProductModelReadiness.kt#L152-L247)

## 한눈에 보는 구조

```mermaid
flowchart LR
    Wear["워치 센서"] --> Spool["미확인 묶음 보관"]
    Spool --> Raw["휴대폰 원본 저장<br/>Room"]
    Raw -->|저장 확인 ACK| Spool
    Raw --> Derived["경로·모델 처리"]
    Derived -->|관측·사용자 확인 기록| Product["지도·일기·리포트"]
    Derived -->|모델 후보| Lab["Model Lab 검증"]
```

## 어디까지 구현했는가

**기록·수집:** 휴대폰·워치 수집, 원본 저장, 재전송과 관측 기록·일기·리포트 구조를 구현했습니다.

**연구 결론:** ML0 → ML1 → ML2와 PDR은 실험했습니다. 행동 자동 판정·상대 위치가 제품 기준에 미달해 **8.1에서 개발을 중단하고 봉인**했습니다. 과거 원격 서버는 종료한 상태입니다.

## 필요한 부분부터 읽기

| 읽고 싶은 내용 | 문서 |
| --- | --- |
| 폰·워치 구성, 전송·저장·ACK, 코드와 테스트 | [구성도와 코드 지도](docs/08-system-and-build-map.md) |
| ML 분기, 공통 Docker → 서버 5개, 개발 과정 전체 | [상세 개발 기록](docs/09-detailed-case-study.md) |
| 실제 산책 데이터, holdout·baseline, 미합격 판단 | [검증 결과](docs/03-validation.md) |

## 개발 범위

ColaZZang **2025.02–2026.01**, KullChip **2026.03–08**의 개인 프로젝트입니다. KullChip 구현·반복 검증에는 AI 에이전트를 활용했고, 문제·데이터·설계 경계·평가와 중단 판단은 직접 맡았습니다.

공개 자료는 봉인본의 선별 코드·테스트와 집계 결과입니다. 앱 전체 소스나 원본 위치 데이터는 포함하지 않습니다.

[기술 계보](docs/01-lineage.md) · [AI 활용과 책임](docs/05-ai-assisted-development.md) · [선별 코드 출처](evidence/selected-source/manifest.csv) · [주장 범위](docs/06-claims-boundary.md) · [English](README.en.md)

[![public-case-study-safety](https://github.com/cheolgyu/kullchip-engineering-case-study/actions/workflows/safety.yml/badge.svg)](https://github.com/cheolgyu/kullchip-engineering-case-study/actions/workflows/safety.yml)
