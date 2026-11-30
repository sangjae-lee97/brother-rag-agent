# Claude 분석 인수인계 · 프린터 매뉴얼 RAG 80.66% → 83.19%

작업 폴더는 `C:\dev\rag_agent_team_sangjae`다. 아래 경로는 이 폴더를 기준으로 한다. `cache/`의 실험 결과는 Git에서 제외되므로 이 PC의 작업 폴더를 열어야 한다. 저장된 결과 분석에는 API 키, DB 연결, 재실행이 필요 없다.

## 먼저 열 파일

| 프로젝트 루트 기준 경로 | 확인할 내용 |
|---|---|
| `cache/paper-study-1127/round6/fresh574-results.json` | 첫 번째로 열 파일. `items`의 574개 문항마다 `id`, `set`, 네 번의 채점 결과가 있다. 이 파일에서 `verdicts.base1/base2`는 80.66% 패치의 1·2회차, `verdicts.new1/new2`는 83.19% 패치의 1·2회차다. 정답률 집계에는 각 판정의 `correct`를 사용한다. `evidence`와 `both`는 근거까지 평가할 때 보는 별도 지표다. |
| `cache/paper-study-1127/round5/live574/` | 80.66% 패치의 원본 응답 1,148개. 파일명은 `<회차>-<문항ID>.json`이다. |
| `cache/paper-study-1127/round6/live574/` | 83.19% 패치의 원본 응답 1,148개. 직전 폴더의 같은 파일명과 짝지어 비교한다. `question`, `response.answer`, `response.abstained`, `response.evidence`, `response.retrieved_chunk_ids`, `response.usage`, `calls`, `stages`가 들어 있다. |
| `experiments/2026-11-27/fresh574-paired-manuals.patch` | 두 실행 버전 사이의 코드 변경 전체. 변경된 파일은 `generation.py`, `model_groups.py`, `document_reader.py` 세 개다. |
| `cache/paper-study-1127/round5/fresh574/app/` 및 `cache/paper-study-1127/round6/fresh574/app/` | 각 실험에서 실제로 실행한 코드. `generation.py`는 문항별 검색·생성 경로와 추론 강도를 고른다. `model_groups.py`의 `paired_rows`는 여러 제품군을 비교할 때 설명서별 근거를 고른다. `document_reader.py`의 `read_rows`는 선택한 근거와 명시된 페이지를 모델 입력으로 구성한다. |

## 오답 원인을 추적하는 파일

| 경로 | 용도 |
|---|---|
| `cache/tok-iter/sets/` | 실제 질문 원본. `off150.jsonl` 기출 150개, `b224.jsonl` 팀 합성 224개, `sj100.jsonl` 추론 100개, `d5.jsonl` Day 5 모의 100개. 결과 파일의 `id`와 문항 파일의 `question_id`를 연결한다. |
| `cache/day5-gold-revisions/eval/day5_734_gold.jsonl` | 개정된 정답·필수 사실·채점 기준. 실제 시행한 문항과 질문 문자열이 같으면 개정본을, 질문이 달라졌으면 위 세트의 원본을 쓴다. 추론형 출력 집계는 이렇게 선택한 정답 레코드의 `reasoning_category`가 있는 200문항을 대상으로 한다. |
| `cache/paper-study-1127/round6/blind574/<문항ID>.json` | 팀 문항 중 의미 채점 대상 188개의 판정. 원본 응답의 `response.answer` 문자열을 그대로 UTF-8 SHA-256으로 해시한 값이 `reviews`의 키다. `missing`은 빠진 필수 사실 ID, `contradiction`은 모순 여부, `reason`은 판정 이유다. 동일 답변의 직전 판정도 포함한다. |
| `cache/paper-study-1127/round6/official-local574.json` | 기출 중 로컬 의미 채점이 필요했던 응답의 참·거짓 판정. 문항 ID와 같은 답변 해시로 찾는다. |
| `cache/paper-study-1127/round6/compare_fresh574.py` 및 `cache/paper-study-1127/round6/fresh574/eval/metrics.py` | 어떤 정답 버전과 채점 방식을 썼는지, 자동 정답·거부·근거 판정과 의미 채점을 어떻게 합쳤는지 확인한다. |
| `cache/brochure/chunks.jsonl` | 검색 대상 매뉴얼의 본문 조각 1,761개. 응답·검색 기록의 `chunk_id`로 본문을 찾아 정답에 필요한 사실이 실제 검색 결과에 있었는지 확인한다. `cache/brochure/items/items-v1.jsonl`에는 세부 검색 항목과 원본 조각의 연결이 있다. |
| `cache/paper-study-1127/round6/run_fresh574.py` 및 `cache/paper-study-1127/round6/fresh574/app/main.py` | 실행 당시 모델, 검색 옵션, 답변 캐시 설정, 저장 형식과 `build_usage` 토큰 집계 방식을 확인한다. |

## 분석을 시작할 문항

1. **출력도 많고 두 번 모두 틀린 문항**부터 본다. 최신 패치의 2회 출력 합계는 `R3-18` 5,828토큰(1,913 + 3,915), `R3-39` 3,017, `R3-17` 2,878, `D5-70` 2,683이다. 첫 예제는 두 라운드의 `live574/1-R3-18.json`, `live574/2-R3-18.json` 네 응답과 `round6/blind574/R3-18.json`을 함께 연다. 회차별 `calls[].reasoning_tokens`가 기록된 호출은 그 값도 확인한다.
2. **직전 두 번 정답 → 최신 두 번 오답**은 9개다. `D1-S08-18`, `D3-S44-25`, `B4-MI-S10`, `R3-05`, `R3-07`, `R3-21`, `R3-30`, `D5-26`, `D5-86`. 문항별로 필수 사실, 이전·이후 검색 조각, 실제 답변에서 빠지거나 바뀐 표현을 대조한다. 같은 코드에서도 회차별 답변이 달라질 수 있으므로 코드 변경과 실패의 인과관계는 근거와 함께 제시한다.
3. **최신 두 번 모두 오답**은 위 9개를 포함해 81개다. 전체 목록은 최신 결과의 `items`에서 `new1.correct == false`이면서 `new2.correct == false`인 문항을 고르면 된다.

## 검산 기준

| 574문항 × 2회 | round5 | round6 |
|---|---:|---:|
| 정답 수 / 1,148 | 926 (80.66%) | 955 (83.19%) |
| 전체 토큰 | 3,210,069 | 3,192,674 |
| 추론형 200문항 × 2회 출력 토큰 | 200,954 | 170,206 |

전체 토큰은 원본 응답의 `response.usage.total_tokens` 합계이며 임베딩·채점 사용량은 제외한다. 추론형 출력 토큰은 해당 400개 응답의 `response.usage.output_tokens` 합계다. 호출별 `reasoning_tokens`는 출력 토큰에 이미 포함되어 있다.

## Claude에게 전달할 요청문

> 위 경로의 저장된 결과로 83.19% 패치를 분석해줘. 출력이 많으면서 두 번 모두 틀린 추론형과, 직전엔 두 번 맞고 이번엔 두 번 틀린 9문항을 먼저 봐줘. 각 실패에서 필수 사실이 검색됐는지, 최종 답변에 반영됐는지, 어느 호출에서 출력 토큰을 많이 썼는지 확인해줘. 코드 변경이 원인이라고 판단하면 해당 함수와 이전·이후 응답 파일을 근거로 들어줘. 마지막에 토큰 절감 효과를 유지하면서 정답을 회복할 가능성이 큰 수정 후보 3개와 각각의 검증 문항을 제안해줘.
