# Claude 분석 요청 · round8과 round9

작업 폴더는 `C:\dev\rag_agent_team_sangjae`다. 아래는 프로젝트 루트 기준 경로다. `cache/`는 Git에서 제외되므로 같은 PC의 로컬 작업 폴더를 연다. 이번 요청은 저장된 결과 분석이다.

## 비교 기준

두 패치 모두 574문항을 두 번 풀어 953/1,148(83.01%)을 기록했다. round8 → round9에서 전체 토큰은 3,225,431 → 3,249,070(+23,639), 추론형 출력 토큰은 167,266 → 171,127(+3,861)이었다. paired 44문항의 정답은 56/88로 같았고, 이 경로의 입력은 307,346 → 325,040(+17,694)으로 늘었다.

## 먼저 열 파일

| 경로 | 확인할 내용 |
|---|---|
| `cache/paper-study-1127/round9/fresh574-results.json` | 문항별 네 판정. `items[].verdicts.base1/base2`는 round8, `new1/new2`는 round9다. 정답 수는 각 판정의 `correct`로 계산한다. |
| `cache/paper-study-1127/round9/routes.json` | 값이 `paired`인 문항 44개의 ID를 찾는다. |
| `cache/paper-study-1127/round8/live574/`, `cache/paper-study-1127/round9/live574/` | 각 폴더에 1,148개 응답이 있다. 예를 들어 두 폴더의 `1-R-18.json`과 `2-R-18.json`을 열면 두 패치의 네 답을 비교할 수 있다. 검색 행은 `response.retrieved_chunk_ids`, 실제 인용은 `response.evidence`, 답은 `response.answer`, 토큰은 `response.usage`와 `calls`에 있다. |
| `cache/paper-study-1127/round9/blind574/` | 팀 문항별 의미 채점. `<문항ID>.json`의 `reviews`에서 답변 원문의 UTF-8 SHA-256 해시로 판정을 찾는다. `missing`, `contradiction`, `reason`을 확인한다. |
| `experiments/2026-11-27/fresh574-scope-buttons.patch` | 범위 보충 대표 행 보존, 지정 문서·버튼 표기 압축 예외, 완전한 선택지 목록에서의 미지원 판단 지시문을 함께 적용한 변경 전체다. 실제 코드는 `cache/paper-study-1127/round9/fresh574/app/`의 `retrieval.py`, `generation.py`, `model_groups.py`, `document_reader.py`다. |
| `cache/paper-study-1127/round9/offline_rows.py` 및 `cache/brochure/chunks.jsonl` | 아홉 검증 문항에서 확인한 행·문구와 매뉴얼 원문. 검색된 페이지, 압축 후 모델이 볼 수 있는 문구, 답변에 실제 인용된 문구를 구분하는 데 쓴다. |
| `cache/paper-study-1127/round9/r12-regrade/` | **R-12 별도 재채점.** 하위 `1/R-12.json`, `2/R-12.json`, `3/R-12.json`은 각각 round6·round8의 기존 답변 네 개를 익명으로 다시 채점한 결과다. 12건 모두 오답이었다. round9에서 새로 생성한 두 답의 판정은 `blind574/R-12.json`에 있다. |
| `cache/day5-gold-revisions/eval/day5_734_gold.jsonl`, `cache/tok-iter/sets/`, `cache/paper-study-1127/round9/compare_fresh574.py` | 필수 사실·채점 기준, 시행 질문, 사용할 정답 버전을 고르는 로직이다. 시행 세트 파일은 `off150.jsonl`, `b224.jsonl`, `sj100.jsonl`, `d5.jsonl`이다. |
| `experiments/2026-11-27/claude-analysis-83.01.md` | round9 패치를 제안했던 직전 분석. 당시 가설과 실제 변경 후 결과를 대조한다. |

## 분석 우선순위

1. paired에서 **R-18, R3-12, R3-14는 각각 2/2 → 0/2**, **R-22, R3-16은 각각 0/2 → 2/2**였다. 나머지 변동은 B4-QL-S06-M·D5-41·D5-97이 각 +1, D5-95가 −1이었다. 새 오답에서 필요한 행이 밀렸는지, 압축 이후에도 사실이 남았는지, 최종 답에 어떤 사실이 빠졌는지 먼저 확인해 달라.
2. **R-13과 R-12는 각각 0/2 → 0/2**였다. R-13은 LAN 사양 행 복구 이후에도 틀린 이유를, R-12는 새 지시문 적용 이후에도 미지원 판정에 실패한 이유를 살펴봐 달라. 기존 답변의 재채점과 새 답변의 판정을 구분해 달라.
3. paired 입력 증가 17,694토큰을 문항별로 집계해 큰 증가분부터 확인해 달라. 대표 행·압축 예외·지시문을 동시에 바꿨으므로, 개별 변경의 영향은 확인된 근거와 가설을 구분해 달라. 회복 문항을 지키면서 비용을 줄일 최소 수정 후보와 검증 문항을 제안해 달라.
