# 고친 HEAVY (hvP) — 배포용 (상재, 11/30)

## 배포 방법
1. 저장소 루트에서 `powershell -File <압축 푼 폴더>\make-pr.ps1` → 최신 main 기준 브랜치 `c/hvp-heavy-p9` 생성·커밋·push·PR(gh 있으면 자동, 없으면 주소 출력).
   - 직접 하려면: `git switch -c c/hvp-heavy-p9 origin/main` → `git apply hvP-vs-main-72ca004.diff` → `git commit -F commit-msg.txt` → push → PR 본문 `pr-body.md`.
   - diff가 안 맞으면 `files/`의 완성본(app/heavy.py·app/pipeline.py·deploy/vercel/vercel.env, main 72ca004 기준)과 비교.
2. PR 머지 → Vercel 배포. 배포 뒤 질문 한두 개로 응답 시간(55초 마감) 확인.


## 무엇
원래 HEAVY(11/26 2차)에 p9(11/27 1차) 경로를 같은 요청 안에서 동시에 돌려 결합. 스위치 `TOK_HV_P9=1`(기본 꺼짐).
1. HEAVY 결과가 OK이고 p9가 거부했고 HEAVY 초안 5개 중 1개 이상 거부 → p9의 거부 응답.
2. HEAVY 결과가 OK → 근거 뒤에 p9 인용 덧붙임(합계 최대 5쪽, `TOK_HV_P9_EVMAX`).
3. HEAVY 초안이 모두 실패('초안 생성 실패') → p9 답을 그대로 냄(어젯밤 734문항당 1~4건 나던 오류 대비).
답 문장은 HEAVY 그대로. p9 호출 토큰도 calls에 포함.

## 코드
`hvP-vs-main-72ca004.diff` — 최신 main 72ca004(11/30 fetch) 기준. `app/heavy.py`·`app/pipeline.py` + `deploy/vercel/vercel.env`(TOK_LINK_FOLLOW 빼고 HEAVY·TOK_HV_P9 추가). abae7f7→72ca004 변경은 docs/flowchart뿐이라 app은 시험한 코드와 같음. `git apply` 확인 통과.

## env (운영에 넣을 것)
11/27 1차 p9 env 그대로 + 아래. **`TOK_LINK_FOLLOW`는 빼야 함**(p9 쪽 스레드는 HEAVY가 꺼져 있어 LINK_FOLLOW가 켜지면 시험하지 않은 조합이 됨).
```
TOK_NO_SPEC=1 TOK_PROMPT_SHORT=1 TOK_CLAUSE_CLEAN=1 TOK_COMPACT=1 TOK_RULES_COND=1 TOK_TEXT_EXCERPTS=1 TOK_TEXT_CLEAN=1
TOK_SIB_PER=2 TOK_SIB_CAP=4 TOK_SIB_CHARS=800 TOK_MODEL_BLOCK=0 TOK_PROMPT_MIN=1 TOK_RULE_REFUSE=1 TOK_TOP=9 TOK_SCOPE_MODE=pad
TOK_CONCL=1 TOK_MODEL_BAL=1
HEAVY=1 HEAVY_CTX=60 HEAVY_QUERIES=16 HEAVY_PER_QUERY=10 HEAVY_DRAFTS=5 HEAVY_MERGE_CTX=30 HEAVY_BUDGET_S=47 DEADLINE_S=55
TOK_HV_P9=1
```
(로컬 전용: TOK_ITEM_DIR·TOK_CHUNKSET=bro는 운영 색인 설정 그대로)

## 결과 (로컬, gpt 엄격 채점 judge.py, '둘 다' = 2회 모두)
| 묶음 | 답 고친 HEAVY / p9 | 근거 | 정상 거부 |
|---|---|---|---|
| d734 (정답형 656·거부형 78) | 521 / 454 | 543 / 526 | 75 / 69 |
| o79 11/27 1차 (26·4) | 18 / 11 | 18 / 16 | 4 / 4 |
- d734는 초안 기록으로 계산(실행 2회 + 참고 2회), o79는 실제 1회로 확인: 오류 0, 답 20/26, 근거 18, 거부 4/4, 응답 최대 47.1초.
- 문항당 토큰 약 86,000(#742: FINAL 토큰 가감점 없음). 실행·채점 파일: `cache/tok-iter/runs/*hvL*`, `*p9n*`, `*hvP*`, 기록 `cache/2026-11-30-실험기록.md`.
