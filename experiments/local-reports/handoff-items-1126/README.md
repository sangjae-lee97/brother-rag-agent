# 항목 단위 색인 (TOK_ITEM_DIR) 인계 · 11/26 상재

팀 내부 전용: items-v1.jsonl·pkl은 설명서 PDF 파생물이라 Git·팀 밖 금지.

## 무엇인가
- 검색은 지금 운영 색인(v5.4-openai-1024) 그대로. 색인을 다시 올릴 필요 없음 (rag.chunks 변경 없음).
- 색인 시점에 LLM으로 v5.4 청크 1,614개를 답 항목 8,192개(주제·종류·모델·원문 인용·예상 질문)로 쪼개 둠.
- 질문 시점(LLM 없음): 질문 조각 × 질문 모델마다 항목 BM25로 찾고, 문맥에 없는 칸만 '주제: 원문 인용'으로 최대 4개 덧붙임. 인용은 원 청크(chunk_id)·쪽으로 나감. 기존 발췌는 안 밀어냄.

## 파일
- `generation-items.diff` : e599f3d app/generation.py에 넣는 21줄 (TOK_MODEL_BLOCK 줄 바로 앞, 기본 꺼짐)
- `generation.py`         : e599f3d + 위 diff 적용본
- `items/item_select.py`  : 질문 시점 선택 코드 (app.bm25 사용)
- `items/items-v1.jsonl` (4.7MB), `items/items-v1-bm25.pkl` (2.2MB) : 항목 데이터·색인
  - pkl이 jsonl보다 오래되면 첫 호출 때 app.bm25로 다시 만듦. 서버에서는 두 파일을 같은 폴더(/tmp 등)에 두고 그 폴더를 TOK_ITEM_DIR로.
  - 저장 위치(Supabase Storage/테이블 등)는 우섭님 판단.

## 제출용 = 운영 #179 + 항목 색인
vercel.env 전체(= PR #179 값 + 마지막 한 줄):
```
TOK_PROMPT_SHORT=1
TOK_CLAUSE_CLEAN=1
TOK_COMPACT=1
TOK_RULES_COND=1
TOK_TEXT_EXCERPTS=1
TOK_TEXT_CLEAN=1
TOK_SIB_PER=2
TOK_SIB_CAP=4
TOK_SIB_CHARS=800
TOK_MODEL_BLOCK=0
TOK_PROMPT_MIN=1
TOK_RULE_REFUSE=1
TOK_TOP=7
TOK_CONCL=1
TOK_MODEL_BAL=1
TOK_ITEM_DIR=<item_select.py·items-v1.* 가 있는 폴더>
```
- 되돌리기: TOK_ITEM_DIR 줄만 지우면 운영 #179 그대로(코드는 스위치 꺼짐이면 이전과 같음).
- 넣지 않은 것: TOK_ITEM_FIX(오거부 3→5), 인용 보완·문맥 순서 정렬(희주님 e36에서 옮겨 시험, 효과 없음 — 이 zip 코드에 없음).

## env (PR #179 운영값에 추가)
```
TOK_ITEM_DIR=<item_select.py·items-v1.* 가 있는 폴더>
```
- TOK_ITEM_FIX는 켜지 않음(기본 꺼짐). 모델명 뒤 한글 조사('DCP-T530DW와')일 때 조각에 모델명이 남던 버그 수정판인데,
  추론 100에서 R-13·R-19가 2회 모두 새로 거부됨(오거부 3→5). 254는 1회 199로 좋았지만 추론이 목표라 지금은 끈 쪽(2회 확정)으로.

## 측정 (로컬 우리 하네스, e599f3d 코드, 2회씩, 11/26 17:30~19:20)
| 세트 | 운영 #179 | 제출용 (#179 + 항목 색인) |
|---|---|---|
| 224 둘 다 맞음 / 2회 모두 / 근거 (201) | 171·170 / 166 / 191·191 | 172·171 / 167 / 193·193 |
| 기출 150 둘 다 맞음 / 2회 모두 / 근거 (132) | 110·112 / 110 / 128·129 | 110·111 / 110 / 129·129 |
| 추론 100 근거 (90) / 2회 모두 | 55·56 / 55 | 57·58 / 57 |
|  └ 상재 50 / 희주 50 (각 45) | 18·20 / 37·37 | 20·21 / 37·37 |
| 표·그림 50 근거 (45) | 39·39 | 39·39 |
| 토큰/문항 224·기출·추론·표그림 | 2,727·2,589·3,615·2,842 | 2,750·2,640·3,769·2,945 |
- 결과 파일: cache/tok-iter/runs/ — 운영 #179: *_p179-*, *_bc1/bc2-reason100-* / 제출용: *_p179it-*, *_ibc1/ibc2-reason100-*
- 선택 사항: TOK_ITEM_CAP=8 (기본 4). 추론 58·58, 토큰 같음, 224·기출엔 거의 작용 안 함. 흔들림 범위라 기본은 4.
- 시험했지만 넣지 않은 것(모두 흔들림 범위): 인용 보완, 문맥 순서 정렬, 사실 단위 검색, 상위 10, 부분 미발견 재답변(청크·항목), 요소 확인 지시, 줄 번호, v53c 청크 교체, TOK_ITEM_FIX.
