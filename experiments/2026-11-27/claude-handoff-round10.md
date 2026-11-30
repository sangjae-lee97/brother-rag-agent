# Claude 분석 요청 · round9 → round10

로컬 프로젝트 루트는 `C:\dev\rag_agent_team_sangjae`다. 아래 경로는 모두 이 폴더 기준이다. 실험 결과는 Git에서 제외된 `cache/`에 있다. API 재실행 없이 저장된 결과를 사용한다.

## 비교할 수치

| 574문항 × 2회 | round9 | round10 |
|---|---:|---:|
| 정답 | 953/1,148 (83.01%) | 961/1,148 (83.71%) |
| 전체 토큰 (입력+출력, 임베딩·채점 제외) | 3,249,070 | 3,242,448 |
| 추론형 출력 토큰 (200문항 × 2회) | 171,127 | 173,500 |
| paired 정답 / 입력 토큰 | 56/88 · 325,040 | 62/88 · 315,084 |
| 근거 없음 문항 정상 거부 | 116/122 | 116/122 |

## 파일 위치

| 경로 | 확인할 내용 |
|---|---|
| `cache/paper-study-1127/round10/fresh574-results.json` | 시작점. `items[].verdicts`에서 `base1/base2`는 round9, `new1/new2`는 round10이며 회차별 정답 필드는 `correct`다. |
| `cache/paper-study-1127/round10/routes.json` | `paired`로 분류된 44문항의 ID. |
| `cache/paper-study-1127/round9/live574/`, `cache/paper-study-1127/round10/live574/` | 각 폴더에 1,148개 응답이 있다. 예를 들어 두 폴더의 `1-R-13.json`, `2-R-13.json`을 대조한다. 검색 행·실제 인용·답변은 `response.retrieved_chunk_ids`, `response.evidence`, `response.answer`다. 문항별 출력은 `response.usage.output_tokens`, 호출별 내역은 `calls`에 있다. |
| `cache/paper-study-1127/round10/blind574/` | 팀 문항의 의미 채점. `<문항ID>.json`의 `reviews`에서 응답 원문의 UTF-8 SHA-256 해시로 `missing`, `contradiction`, `reason`을 찾는다. |
| `experiments/2026-11-27/fresh574-menu-options.patch` | 이번 변경 전체. paired 지시문에서 선택지 목록의 완전성을 설명하고 `(excerpt)` 표시를 제거했다. 버튼 줄의 추가 보존은 질문에 버튼 기호가 있는 경우로 좁혔다. 실제 실행 소스는 `cache/paper-study-1127/round10/fresh574/app/document_reader.py`, `cache/paper-study-1127/round10/fresh574/app/model_groups.py`다. |
| `cache/paper-study-1127/round10/variation/` | R-18·R3-14 추가 3·4회차 응답과 채점. 예를 들어 `3-R-18.json`, `4-R-18.json`이 응답이고 `R-18.json`은 채점이다. 1·2회차는 `live574/`에 있으며 본 실험 분모 1,148에는 추가 회차가 들어가지 않는다. |
| `cache/brochure/chunks.jsonl`, `cache/tok-iter/sets/`, `cache/day5-gold-revisions/eval/day5_734_gold.jsonl` | 매뉴얼 조각 원문, 실제 시행 질문, 개정 정답·필수 사실. 정답 버전 선택과 채점 방식은 `cache/paper-study-1127/round10/compare_fresh574.py`에 있다. |
| `experiments/2026-11-27/claude-analysis-round9.md` | 이번 변경 전의 가설과 사전 검증 문항. |

## 우선 검토할 문항

- **R-12, R-13**은 각각 0/2를 유지했다. 어떤 필수 사실을 보류했는지, 모델이 받은 근거에 그 사실이 실제로 있었는지 확인해 달라. **R3-13**은 별개 문항이며 0/2에서 2/2로 회복했다.
- paired에서 **R3-12, R3-13, D5-30**은 각각 0/2 → 2/2였다. **R3-07, R3-16**은 2/2 → 1/2, **D5-41**은 1/2 → 0/2였다. 같은 행을 받아도 답이나 판정이 달라졌는지 네 응답을 비교해 달라.
- 본 실험의 추론형 출력 증가 **2,373토큰**을 문항별로 분해해 달라. 추가 회차까지 합쳐 R-18은 0/4, R3-14는 1/4였으므로, 두 문항은 호출별 토큰과 어느 필수 사실이 반복해서 빠졌는지도 봐 달라.

## 별도 14-link 실험

`cache/brochure/14-link.ps1`의 30문항 세트에서 `spL`은 관련 정보 절 따라가기, `spLU`는 여기에 미지원 결론 지시를 추가한 조건이다. 아래 네 파일은 모두 `cache/tok-iter/runs/`에 있다.

| 조건 | 1회차 파일 | 2회차 파일 |
|---|---|---|
| spL | `V12+enva33e83_spL-o30-20261127-181123.jsonl` | `V12+enva33e83_spL-o30-20261127-181238.jsonl` |
| spLU | `V12+envd64969_spLU-o30-20261127-181046.jsonl` | `V12+envd64969_spLU-o30-20261127-181159.jsonl` |

`O30-04`·`O30-06`은 절차 회복 사례다. `O30-16`은 spLU에서도 두 번 모두 미지원을 명시하지 못했다. R-12와 비교할 때 대상 모델에 직접 적용되는 근거, 모델에게 전달한 지시, 실제 결론을 각각 인용해 달라. 확인된 원인과 가설을 구분하고, 정답을 유지하면서 출력 토큰을 줄일 다음 수정 후보에 검증 문항을 붙여 달라.
