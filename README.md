# BattlePredict
### KRAFTON Hackathon Finals Day 1 — AI Workflow Archive for Problem 2

![Track](https://img.shields.io/badge/Track-BattlePredict-2563eb)
![Stage](https://img.shields.io/badge/Hackathon-Finals_Day_1-111827)
![Attempts](https://img.shields.io/badge/Attempts-8-16a34a)
![Final Pick](https://img.shields.io/badge/Final_Pick-Approach_2-f59e0b)
![Status](https://img.shields.io/badge/Status-Archive-6b7280)

**Started by throwing the whole problem at GPT Pro.**
**Finished by selecting the most defensible submission after comparing multiple AI-driven workflows.**

해커톤 본선 1일차에 같은 문제를 서로 다른 방식으로 AI에 맡겨보며,
**입력 포맷**, **메타 프롬프트**, **인터뷰 기반 작업**, **함정 탐지 프롬프트**가 실제 결과와 설명 가능성에 어떤 차이를 만드는지 기록한 저장소입니다.

---

## 프로젝트 한눈에 보기

이 저장소는 KRAFTON AI R&D 해커톤의 `BattlePredict` 문제를 대상으로 합니다.
목표는 **days 1–21의 관측 kill log**와 **days 22–50의 gauntlet order**를 바탕으로,
`user_0 ~ user_9`의 **최종 총 킬 수**를 예측하는 것입니다.

이번 저장소에서 남기고 싶었던 포인트는 단순합니다.

- 같은 문제를 풀더라도 **AI에게 무엇을 어떻게 주는지**에 따라 결과가 달라진다.
- 단순히 “정답을 찍는 과정”보다, **어떤 워크플로를 시도했고 왜 최종안을 선택했는지**를 남기는 것이 더 중요하다.
- 해커톤처럼 시간이 짧은 환경에서는, **정교한 코드 자체보다 좋은 문제 분해와 검증 가능한 선택 근거**가 더 큰 차이를 만든다.

> "AI를 많이 썼다"보다, **여러 AI 워크플로를 비교하고 최종 선택 근거를 남겼다**는 점을 작업물로 만들고 싶었습니다.

---

## 핵심 결과

| 항목 | 내용 | 결과 |
|---|---|---:|
| Problem | BattlePredict total kill prediction | **10명 / 총 5800 kills** |
| Experiments | direct solve, meta-prompting, interview, trap detection | **8 attempts** |
| Final pick | `2_GPTPro_Claude_프롬프트_만들고_실행` | **선정 후 소폭 수정본 별도 보관** |
| Hidden-day recovery | order-only feature + PCA | **PC1 corr = -0.965** |
| Forecast model | damped time-varying Bradley–Terry ensemble | **long-horizon mean SAE = 153.65** |
| Submission constraint | `user_0 ~ user_9` total sum | **5800.000000** |

### 최종 선정안

- **선정 방식**: `Claude`가 문제 해석과 프롬프트 구조를 먼저 설계하고, `GPT Pro`가 실제 풀이를 수행
- **채택 이유**:
  - hidden-day recovery 설명이 가장 명확했고
  - validation 로그가 함께 남아 있었으며
  - 제출 형식까지 바로 재사용 가능한 `.csv` / `.txt` 산출물이 정리되어 있었기 때문

최종 제출 벡터:

```text
329.414321, 344.833225, 380.006346, 434.962651, 372.234927,
550.899535, 668.731550, 689.314327, 741.944946, 1287.658172
```

---

## 실험 매트릭스

| ID | 접근 방식 | 한 줄 요약 | 주요 산출물 |
|---|---|---|---|
| **1-1** | 냅다 `GPT Pro` 바로 돌리기 — **zip 파일 통째로 주고 풀리기** | 전체 문맥을 한 번에 넘겨 빠르게 추천 제출값을 얻는 direct solve 트랙 | [approach_report.pdf](<./1-1_GPTPro_Zip_통째분석/approach_report.pdf>) · [answer.txt](<./1-1_GPTPro_Zip_통째분석/answer.txt>) |
| **1-2** | 냅다 `GPT Pro` 바로 돌리기 — **HTML 복붙 + CSV 첨부** | 입력 포맷을 바꿔 hidden-day ordering과 BT 계열 예측을 유도한 direct solve 변형 | [approach.pdf](<./1-2_GPTPro_HTML복붙_CSV첨부/approach.pdf>) · [submission_values.txt](<./1-2_GPTPro_HTML복붙_CSV첨부/submission_values.txt>) |
| **2** | `Claude`에게 프롬프트 맡기고 `GPT Pro` 돌리기 | **최종 선정안**. PCA 기반 hidden-day recovery + damped linear BT ensemble | [approach.pdf](<./2_GPTPro_Claude_프롬프트_만들고_실행/approach (1).pdf>) · [run_output.txt](<./2_GPTPro_Claude_프롬프트_만들고_실행/run_output.txt>) · [submission.csv](<./2_GPTPro_Claude_프롬프트_만들고_실행/submission.csv>) |
| **3** | `Codex Ouroboros`로 인터뷰 먼저 하고 작업하기 | 질문-응답을 먼저 거쳐 가설을 정리한 뒤 context logistic 계열로 예측 | [approach.pdf](<./3_Codex_Ouroboros_인터뷰후작업/approach.pdf>) · [battlepredict_submission.txt](<./3_Codex_Ouroboros_인터뷰후작업/battlepredict_submission.txt>) |
| **4** | `Claude`에 획기적인 프롬프트 작성해달라고 하고 `GPT Pro` 맡기기 | permutation 기반 hidden-day 복원과 linear BT 검증을 강조한 메타 프롬프트 실험 | [approach.pdf](<./4_Claude_획기적프롬프트_GPTPro실행/approach (1).pdf>) · [4.txt](<./4_Claude_획기적프롬프트_GPTPro실행/4.txt>) |
| **5** | `GPT`에 획기적인 프롬프트 작성해달라고 하고 `GPT Pro` 맡기기 | synthetic reverse-engineering 관점으로 aggregate error 최소화를 노린 실험 | [approach_report_final.pdf](<./5_GPT_획기적프롬프트_GPTPro실행/approach_report_final.pdf>) · [submission_final.txt](<./5_GPT_획기적프롬프트_GPTPro실행/submission_final.txt>) |
| **6** | `Claude`로 함정 찾아내고 풀으라고 하기 | 문제의 함정을 먼저 정리한 뒤 exponential decay BT로 보수적 extrapolation 수행 | [approach.pdf](<./6_Claude_함정탐지_문제풀이/approach.pdf>) · [6.txt](<./6_Claude_함정탐지_문제풀이/6.txt>) |
| **7** | `Claude Code` 함정탐지 프롬프트 만들고 `GPT`로 풀기 | trap-detection 중심 프롬프트를 별도 제작한 뒤 선형 time-varying BT로 해결 | [approach.pdf](<./7_Claude_code_함정탐지_프롬프트/approach.pdf>) · [answer.txt](<./7_Claude_code_함정탐지_프롬프트/answer.txt>) |
| **Final** | `2번` 선정 후 소폭 수정 | 제출 후보와 선택 근거를 다시 정리한 최종 보관본 | [approach.pdf](<./최종정답_2번선정_수정조금/approach.pdf>) · [run_output.txt](<./최종정답_2번선정_수정조금/run_output.txt>) |

---

## What I Actually Built

### 1) 문제를 푸는 코드보다, 문제를 맡기는 워크플로를 비교했다

```mermaid
flowchart LR
    DATA[dataset.csv / HTML / ZIP] --> INPUT[입력 포맷 선택]
    INPUT --> D1[GPT Pro direct solve]
    INPUT --> M1[Claude/GPT 메타 프롬프트 작성]
    INPUT --> I1[Codex 인터뷰 기반 정리]
    INPUT --> T1[Trap detection prompt]
    M1 --> D2[GPT Pro 실행]
    T1 --> D3[GPT / GPT Pro 실행]
    D1 --> CAND[submission candidates]
    D2 --> CAND
    I1 --> CAND
    D3 --> CAND
    CAND --> PICK[final pick: Approach 2]
```

이 저장소의 핵심은 단순한 “한 번의 정답 제출”이 아닙니다.

- **같은 문제를 여러 AI workflow로 풀어보고**
- 각각의 설명력과 산출물 품질을 비교하고
- 마지막에는 **가장 방어 가능한 제출안 하나를 선택**하는 과정 전체를 남겼습니다.

### 2) 최종 선정안은 구조적으로 가장 설명 가능한 모델링 파이프라인이었다

```mermaid
flowchart LR
    LOGS[days 1-21 kill logs] --> RECON[gauntlet reconstruction]
    RECON --> ORDER[PCA-based hidden-day recovery]
    ORDER --> MODEL[damped time-varying Bradley-Terry]
    MODEL --> EXACT[exact expected kills on 1450 matches]
    EXACT --> SUB[user_0..user_9 final submission]
```

최종적으로 채택한 2번 접근은 “프롬프트를 잘 썼다”에서 멈추지 않고,
아래 요소가 함께 남아 있다는 점에서 가장 완성도가 높았습니다.

- **문제 재구성 방식**이 설명 가능했고
- **hidden-day 복원 근거**가 수치로 제시됐고
- **예측 모델**과 **validation**이 함께 적혀 있었으며
- 최종 제출 파일까지 바로 연결되는 형태로 정리되어 있었습니다.

---

## 왜 이 프로젝트가 포트폴리오로 의미가 있나

이 저장소는 단순한 prompt dump가 아닙니다.

### 보여주고 싶은 역량

- **문제 분해 능력**  
  원본 문제를 `입력 방식`, `시간축 복원`, `예측 모델`, `제출 형식`으로 나눠서 다뤘습니다.

- **AI workflow 설계 능력**  
  같은 모델을 돌리는 것이 아니라, 어떤 모델에게 어떤 역할을 맡길지까지 실험했습니다.

- **선택 근거를 남기는 능력**  
  “왠지 좋아 보이는 답”이 아니라, 보고서·로그·제출 파일이 같이 남는 접근을 최종안으로 골랐습니다.

- **해커톤 결과물의 기록화**  
  시간 제한 속에서 나온 탐색 과정을 나중에 다시 읽을 수 있는 형태의 저장소로 바꿨습니다.

---

## 저장소 구성

```text
.
├── dataset.csv
├── 1-1_GPTPro_Zip_통째분석/
├── 1-2_GPTPro_HTML복붙_CSV첨부/
├── 2_GPTPro_Claude_프롬프트_만들고_실행/
├── 3_Codex_Ouroboros_인터뷰후작업/
├── 4_Claude_획기적프롬프트_GPTPro실행/
├── 5_GPT_획기적프롬프트_GPTPro실행/
├── 6_Claude_함정탐지_문제풀이/
├── 7_Claude_code_함정탐지_프롬프트/
└── 최종정답_2번선정_수정조금/
```

### 주요 파일

- [dataset.csv](<./dataset.csv>)
- [최종 선정안 보고서](<./최종정답_2번선정_수정조금/approach.pdf>)
- [최종 선정안 실행 로그](<./최종정답_2번선정_수정조금/run_output.txt>)
- [2번 접근 원본 보고서](<./2_GPTPro_Claude_프롬프트_만들고_실행/approach (1).pdf>)
- [2번 접근 제출 파일](<./2_GPTPro_Claude_프롬프트_만들고_실행/submission.csv>)

---

## 읽는 순서

```bash
# 1) 문제 데이터 구조 확인
head -n 20 dataset.csv

# 2) 최종 선정안의 원본 접근 확인
open "./2_GPTPro_Claude_프롬프트_만들고_실행/approach (1).pdf"

# 3) 선정 후 정리본 확인
cat "./최종정답_2번선정_수정조금/run_output.txt"
```

추천 순서:

1. `dataset.csv`로 문제 구조를 본다.
2. `2_GPTPro_Claude_프롬프트_만들고_실행`을 먼저 읽는다.
3. 나머지 1-1, 1-2, 3, 4, 5, 6, 7 접근을 비교한다.
4. 마지막으로 `최종정답_2번선정_수정조금`에서 채택본을 확인한다.

---

## 정직한 메모

이 저장소는 “완벽히 정제된 연구 리포지토리”라기보다,
**해커톤 본선 1일차에 실제로 시도한 풀이 워크플로를 보존한 아카이브**에 가깝습니다.

그래서 일부 파일 이름은 거칠고,
접근 보고서의 문체나 형식도 완전히 통일되어 있지 않습니다.

대신 이 저장소에는 다음이 남아 있습니다.

- 어떤 접근을 실제로 시도했는지
- 각 접근이 어떤 산출물을 냈는지
- 왜 2번 접근을 최종안으로 골랐는지

즉, 이 리포지토리는 “정답만 남긴 저장소”보다는,

> **짧은 시간 안에 여러 AI 워크플로를 실험하고, 그중 가장 방어 가능한 답을 선택한 과정까지 함께 남긴 작업물**

에 가깝습니다.

---

## 한 줄 요약

**ZIP 투척, HTML 복붙, 메타 프롬프트, 인터뷰, 함정 탐지까지 전부 돌려본 뒤, 결국은 `Claude → GPT Pro` 조합의 2번 접근을 최종안으로 채택한 해커톤 Day 1 실험 아카이브.**
