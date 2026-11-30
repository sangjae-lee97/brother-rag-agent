# Claude 분석 요청 · round8 (83.01%)

작업 폴더는 `C:\dev\rag_agent_team_sangjae`다. 아래는 모두 이 폴더 기준 경로다. 실험 원본이 있는 `cache/`는 Git에서 제외되어 있어 같은 PC의 로컬 작업 폴더를 연다. 저장된 결과로 분석하며 API 호출이나 재실행은 필요 없다.

## 비교 기준

| 574문항 × 2회 | round6 | round7 | round8 |
|---|---:|---:|---:|
| 전체 정답 | 955/1,148 (83.19%) | 949/1,148 (82.67%) | 953/1,148 (83.01%) |
| 전체 토큰 (임베딩·채점 제외) | 3,192,674 | 3,293,662 | 3,225,431 |
| 추론형 출력 토큰 (200문항 × 2회) | 170,206 | 175,343 | 167,266 |
| paired 정답 (44문항 × 2회) | 52/88 | 56/88 | 56/88 |
| paired 입력 토큰 | 264,840 | 365,964 | 307,346 |

## 파일 위치

| 경로 | 읽는 방법 |
|---|---|
| `cache/paper-study-1127/round8/fresh574-results.json` | **먼저 열 파일.** `items[].verdicts`의 `base1/base2`는 round7, `new1/new2`는 round8이다. 문항별 정답은 `correct`를 본다. 같은 이름의 round7 결과 파일에서는 `base1/base2`가 round6다. |
| `cache/paper-study-1127/round8/routes.json` | 문항 ID별 코드 경로 분류. 값이 `paired`인 44개 문항을 골라낸다. |
| `cache/paper-study-1127/round7/live574/` 및 `cache/paper-study-1127/round8/live574/` | 각 폴더의 `1-<문항ID>.json`, `2-<문항ID>.json`이 두 회차 원본이다. 같은 ID의 네 응답에서 `response.retrieved_chunk_ids`, `response.evidence`, `response.answer`, `response.usage`, `calls`, `stages`를 대조한다. 최고 정답률 패치의 원본은 `cache/paper-study-1127/round6/live574/`에 있다. |
| `cache/paper-study-1127/round8/blind574/` | 팀 의미 채점 결과. `<문항ID>.json`의 `reviews`에서 답변 원문을 UTF-8 SHA-256으로 해시한 키를 찾는다. `missing`, `contradiction`, `reason`에 판정 근거가 있다. 기출의 로컬 의미 판정은 같은 라운드의 `official-local574.json`이다. |
| `experiments/2026-11-27/fresh574-paired-compact-priority.patch` | round7 → round8 실제 변경 전체. paired 압축에서 상위 5개와 이어지는 하위 목록을 보존한다. 근거 선택은 버킷 1순위, 범위 보완 전 원 검색 상위 8개, 나머지 버킷 순서다. 실제 실행 소스는 `cache/paper-study-1127/round8/fresh574/app/`의 `pipeline.py`, `generation.py`, `model_groups.py`, `document_reader.py`다. |
| `cache/paper-study-1127/round8/offline_rows.py` | 여섯 검증 문항의 행 선택·압축을 로컬에서 재현한 코드다. 실제 실행에서 전달된 근거 ID는 위 원본 응답으로 확인한다. |
| `cache/brochure/chunks.jsonl` | `chunk_id`로 연결할 매뉴얼 원문. 검색된 행 안에 필수 사실이 있었는지 확인한다. |
| `cache/tok-iter/sets/` 및 `cache/day5-gold-revisions/eval/day5_734_gold.jsonl` | 시행 질문과 정답·필수 사실. 실제 시행 세트는 `off150.jsonl`, `b224.jsonl`, `sj100.jsonl`, `d5.jsonl`이다. 문항 ID와 질문 문구에 따른 정답 선택은 `cache/paper-study-1127/round8/compare_fresh574.py`에 있다. |
| `experiments/2026-11-27/claude-analysis-82.67.md` | round8의 변경을 제안한 직전 분석과 당시 가설. |

## 먼저 분석할 문항

- **근거 행을 되살렸는데도 오답인 R-12.** round6는 2/2, round7과 round8은 0/2다. 로컬 행 재현에서 레이저 설명서 191쪽이 다시 선택됐다. 두 회차 원본에서 해당 행의 실제 선택·인용 여부, 압축 후 남은 본문, 답변에서 빠진 필수 사실을 차례로 대조해 달라.
- **새로 두 번 모두 틀린 R-13, R-22, R3-16.** 세 문항 모두 round7의 2/2에서 round8의 0/2가 됐다. 이전·이후 검색 행과 채점 이유를 비교해 달라.
- **회복·유지 대조 사례.** R-18, R-26, R3-14, D5-45는 0/2 → 2/2로 회복했다. R3-05, D5-26, R3-07, R3-21은 2/2를 유지했다. 이들을 포함한 paired 전체 정답은 56/88로 같고 입력은 58,618토큰 줄었다.

이득과 손실을 문항별로 설명하고, 토큰 절감을 지키며 정답을 회복할 수정 후보를 우선순위순으로 제안해 달라. 각 후보에 해당 함수, 근거 파일, 검증 문항을 붙이고 두 회차 기록으로 인과가 확정되지 않는 부분은 가설로 표시해 달라.
