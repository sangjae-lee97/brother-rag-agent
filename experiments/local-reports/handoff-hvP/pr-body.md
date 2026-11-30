## 무엇
원래 HEAVY(11/26 2차)에 p9(11/27 1차) 경로를 같은 요청 안에서 동시에 돌려 결합합니다. 스위치 `TOK_HV_P9=1`(기본 꺼짐).

| 부분 | 원래 HEAVY | 고친 HEAVY(hvP) |
|---|---|---|
| 거부 | 초안 5개가 모두 거부해야 거부 | p9가 거부하고 초안 1개 이상 거부해도 거부 |
| 근거 | 가장 긴 초안의 인용 | 그 뒤에 p9 인용 덧붙임(최대 5쪽) |
| 초안 전부 실패 | 오류 응답 | p9 답을 그대로 냄 |
| 답 문장 | HEAVY | 그대로 |

`deploy/vercel/vercel.env`: `TOK_LINK_FOLLOW=3` 제거, `HEAVY=1 HEAVY_CTX=60 HEAVY_QUERIES=16 HEAVY_PER_QUERY=10 HEAVY_DRAFTS=5 HEAVY_MERGE_CTX=30 HEAVY_BUDGET_S=47 DEADLINE_S=55 TOK_HV_P9=1` 추가.

## 근거 (로컬, judge.py gpt 엄격 채점, 2회 모두 맞은 수)
| 세트 | 답 hvP / p9 | 근거 hvP / p9 | 정상 거부 hvP / p9 |
|---|---|---|---|
| d734 (정답형 656·거부형 78) | 521 / 454 | 543 / 526 | 75 / 69 |
| o79 11/27 1차 (26·4) | 18 / 11 | 18 / 16 | 4 / 4 |
| o86 11/27 2차 (26·4, 조합 선택에 안 쓴 검증 세트) | 23 / 14 | 23 / 21 | 3 / 3 |

- d734는 초안 기록으로 계산한 값, o79·o86은 hvP를 실제로 돌린 값입니다. 실제 실행 오류 0, 응답 최대 47.1초.
- 문항당 토큰 약 8.6~9.1만(p9 약 4천). #742 기준 FINAL은 토큰 가감점이 없습니다.

## 확인 못 한 것
- 운영(Vercel) 환경에서의 실제 응답 시간·동시 요청 부하. 서버 마감 55초, maxDuration 60초.
- 로컬은 항목 폴더(TOK_ITEM_DIR) 기준, 운영은 `TOK_ITEM_DIR=db`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01917Y9YGmSZs1kXnhLnAc9q
