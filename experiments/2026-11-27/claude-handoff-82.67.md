# Claude 분석 인수인계 · 83.19% → 82.67%

작업 폴더는 `C:\dev\rag_agent_team_sangjae`다. 아래 경로는 모두 이 폴더 기준이다. 실험 결과가 있는 `cache/`는 Git에서 제외되어 있으므로 이 PC의 로컬 폴더를 연다. 저장된 자료만으로 비교할 수 있다.

## 먼저 열 파일과 폴더

| 경로 | 쓰임 |
|---|---|
| `cache/paper-study-1127/round7/fresh574-results.json` | **시작점.** `items`에 574문항의 ID와 판정이 있다. 이 파일의 `verdicts.base1.correct`, `base2.correct`는 83.19% 패치의 1·2회차, `new1.correct`, `new2.correct`는 세 변경을 함께 적용한 82.67% 패치의 1·2회차다. `totals`에 회차별 합계가 있다. |
| `experiments/2026-11-27/claude-analysis-83.19.md` | 직전 Claude 분석. 세 수정의 의도와 사전에 지정한 회복·유지 검증 문항을 확인한다. |
| `experiments/2026-11-27/fresh574-paired-recovery.patch` | 이번에 실제로 적용한 코드 차이 전체. paired 경로의 근거 압축 해제, 원 검색 상위 8개 중 질문 모델과 일치하는 행 우선 보존(전체 상한 15), lookup의 기존 조건 복원이 들어 있다. |
| `cache/paper-study-1127/round6/fresh574/app/` 및 `cache/paper-study-1127/round7/fresh574/app/` | 순서대로 직전·이번 실행 코드다. `generation.py`에서 경로와 추론 강도 선택, `model_groups.py`의 `paired_rows`에서 행 선택 순서, `document_reader.py`의 `read_rows`에서 모델에 전달되는 본문을 확인한다. |
| `cache/paper-study-1127/round6/live574/` 및 `cache/paper-study-1127/round7/live574/` | 각 폴더에 원본 응답 1,148개가 있다. 양쪽의 `1-<문항ID>.json`과 `2-<문항ID>.json` 네 파일을 짝짓는다. `response.retrieved_chunk_ids`는 검색 조각, `response.evidence`는 인용 근거, `response.answer`는 실제 답변이다. `response.usage`는 문항별 토큰, `calls`는 호출별 사용량, `stages`는 검색 단계 기록이다. |
| `cache/paper-study-1127/round7/blind574/` 및 `cache/paper-study-1127/round7/official-local574.json` | 팀 문항의 의미 채점 결과와 기출의 로컬 의미 판정이다. 팀 문항은 `<문항ID>.json` 안에서 답변 원문을 UTF-8 SHA-256으로 해시해 `reviews`를 조회한다. `missing`은 빠진 필수 사실 ID, `contradiction`은 모순 여부, `reason`은 판정 이유다. |
| `cache/tok-iter/sets/` 및 `cache/day5-gold-revisions/eval/day5_734_gold.jsonl` | 실제 질문은 `off150.jsonl`, `b224.jsonl`, `sj100.jsonl`, `d5.jsonl` 네 세트에 있다. `question_id`로 연결한다. 시행 질문과 개정 질문이 일치하면 개정 정답·루브릭을, 다르면 시행 세트의 원본을 쓴다. |
| `cache/brochure/chunks.jsonl` | `chunk_id`로 설명서 원문을 찾는다. 이전에 있던 필수 사실이 새 검색 결과에서 밀려났는지, 모델이 근거를 받고도 답변에서 누락했는지 구분할 때 쓴다. |
| `cache/paper-study-1127/round7/compare_fresh574.py` 및 `cache/paper-study-1127/round7/run_fresh574.py` | 각각 정답 선택·채점·집계 로직과 실제 실행 옵션·응답 저장 형식을 확인하는 파일이다. |

## 분석할 문항과 검산값

- **유지 검증 13문항에서 줄어든 10건**은 `D5-45`, `R-12`, `R-18`, `R-26`, `R3-14`에 집중됐다. 다섯 문항 모두 2/2 정답에서 0/2로 바뀌었다. 첫 사례는 두 라운드의 `live574/1-R-12.json`, `live574/2-R-12.json`과 이번 `blind574/R-12.json`을 함께 연다.
- **회복 검증 6문항** 중 `R3-05`, `D5-26`, `R3-07`, `R3-21`은 0/2 → 2/2, `R3-30`은 0/2 → 1/2, `R-29`는 0/2 → 0/2였다. 세 변경을 함께 실행했으므로 개별 변경의 효과를 특정하려면 해당 코드 경로와 근거 행을 대조해야 한다.
- **574문항 전체**에서 직전 2/2 → 이번 0/2인 문항은 위 다섯 개에 `B4-ML-S02`, `B4-ML-S37-M`, `B4-QL-S14-M`, `R3-27`, `D5-64`를 더한 10개다.

| 두 회차 합계 | round6 | round7 | 변화 |
|---|---:|---:|---:|
| 정답 수 / 1,148 | 955 (83.19%) | 949 (82.67%) | −6건 |
| 입력 토큰 | 2,854,898 | 2,956,022 | +101,124 |
| 출력 토큰 | 337,776 | 337,640 | −136 |
| 전체 토큰 (입력+출력, 임베딩·채점 제외) | 3,192,674 | 3,293,662 | +100,988 |
| 추론형 200문항 × 2회 출력 토큰 | 170,206 | 175,343 | +5,137 |

## Claude에게 전달할 요청문

> 저장된 결과만으로 round6와 round7을 비교해줘. 유지 검증에서 두 번 다 틀리게 된 다섯 문항과 두 번 다 회복한 네 문항부터, 어떤 근거 행이 추가·탈락했고 필수 사실이 실제 답변과 채점에 어떻게 반영됐는지 보여줘. 전체 입력이 101,124토큰 늘어난 원인도 문항·경로별로 나눠줘. 세 변경 중 무엇을 유지하거나 좁힐지 제안하고, 근거가 되는 파일명과 문항 ID를 적어줘. 저장 기록으로 확인된 사실과 추가 실험이 필요한 가설을 구분해줘.
