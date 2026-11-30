# Day-5 브로슈어 반영 배포 (서버 담당용, 11/27 상재)

## 무엇인가
- 공지 #735의 신규 브로슈어 2종(BRO-INKJET-T830 8쪽, BRO-LASER-L2805 6쪽)을 v5 청크에 더한 **v55b** 색인 (1,614 + 147 = 1,761청크).
- 브로슈어 청크는 LLM 없이 PDF 괘선으로 만듦(`build_bro.py`). 사양표는 열(모델)별로 나누고 **대회 대상 모델만** 적용 모델로 둠. 대상 밖 모델(DCP-T236·T436W·T536DW·MFC-T935DW·HL-L2400D) 값은 넣지 않음. 표 각주(ISO 기준 등)는 행에 붙임.
- v5 1,614청크는 본문·벡터 그대로 → 새 임베딩은 브로슈어 147개뿐. BM25는 v5.4와 같은 방식(v5 청크는 기존 생성 질문 재사용, 브로슈어는 본문·제목만).
- 항목 색인: 기존 items-v1 + 브로슈어 147청크 항목 271개(색인 시점 gpt-6-luna 1회, 토큰 집계 밖, 생성 기록은 items-bro-only.jsonl).

## 파일 (PDF 파생물 → Git·팀 밖 금지)
| 파일 | 내용 |
|---|---|
| chunks.jsonl | v55b 청크 1,761 (sha256 3bc2d79def53feb0…) |
| v55b-bm25.pkl, v55b-bm25.meta.json | 서버용 BM25 (n_chunks 1761, chunks_sha256 위와 같음) |
| items/items-v1.jsonl (+items-v1-bm25.pkl), items/items-bro-only.jsonl | 항목 색인(브로슈어 포함), 브로슈어 항목 생성 기록 |
| app-brochure.diff | 코드 ① 대상 밖 모델 인식(aliases.json·products.py) ② 정책 질문 즉시 거부(TOK_RULE_REFUSE)를 브로슈어에 그 내용이 있을 때는 하지 않음(generation.py) |
| app-cite-supplied.diff | 코드 ③ `TOK_CITE_SUPPLIED=1`: 생성기에 실제로 준 발췌(형제 행 등)는 검색 20개 밖이어도 인용 허용(전에는 not_retrieved로 버려져 근거가 빠지거나 답 전체가 거부됨) |
| sources-bro.csv | sources.csv에 더할 2행(공식 URL·SHA256·쪽수) |
| build_bro.py, verify_bro.py, build_index.py | 재현용 |

## 순서 (저장소 루트, main 코드)
1. 코드: app-brochure.diff, app-cite-supplied.diff 적용. **main의 #188(보증 처리)과 ②가 같은 정책 거부 부분을 건드리니 합칠 때 확인** (둘 다 살리면 됨: #188 조건 OR 브로슈어 조건이면 거부하지 않음).
2. 청크·벡터: `python -m scripts.index_chunks load <경로>/chunks.jsonl --index-version v55b-openai-1024` (새 임베딩 147개)
3. BM25: `python -m scripts.index_chunks bm25 --index-version v55b-openai-1024 --path <경로>/v55b-bm25.pkl` (.meta.json 같은 폴더)
4. 항목 파일: 운영의 항목 폴더를 items/의 파일로 교체(기존 항목 + 브로슈어).
5. env: `INDEX_VERSION=v55b-openai-1024`, `TOK_CITE_SUPPLIED=1` (나머지 제출본 env 그대로) → 배포 → 44문항 확인 + 브로슈어 질문 1~2개(예: "DCP-T830DW와 MFC-T930DW 브로슈어 사양표 기준 무게", "DCP-T436W 무선 돼요?" → 범위 밖 거부).
- 되돌리기: INDEX_VERSION=v5.4-openai-1024, TOK_CITE_SUPPLIED=0, 항목 폴더 원래대로.

## 로컬 측정 (상재 PC, 제출본 env, tree-td2)
| 세트 | 제출본(어제) | +브로슈어 | +브로슈어+인용 허용 |
|---|---|---|---|
| Day-5 모의 100(브로슈어 포함, 정답형 88) 근거 | 27 | 43·43·42·44 | 44·44 |
| 　그중 브로슈어 정답 문항 /48 | 0 | 16 | — |
| 　정답형 거부 / 근거 없음 거부 /12 | 11 / 12 | 4~6 / 9~11 | 3·5 / 11·10 |
| 상재 추론 v1 근거 /45 (2회 모두) | 21 | 21·21 (21) | **24·24 (24)** |
| 상재 추론 v2 근거 /45 (2회 모두) | 26~27 | 28·28 (28) | 28·26 (26) |
| 합성 224 둘 다 맞음 / 근거 | 172·171 / 193 | 169/189·173/191 | 168/190·171/191 |
| 기출 150 둘 다 맞음 / 근거 | 110·111 / 129 | 110/128·110/128 | 109/128·108/126 |
| 응답당 토큰 (Day-5 모의) | 4,352 | 4,207~4,248 | 4,219·4,243 |
- 브로슈어로 꾸준히 잃은 기존 문항 3개(B4-QI-S33-M·B4-QL-S44-M·D3-S44-03): 문서 수가 늘며 BM25 순위가 조금 바뀐 영향으로 보임(모델이 답 조각 0개). 기출 150 근거 없음 3문항 중 2개(T830DW 분당 인쇄 속도, T730DW 첫 장 인쇄 시간)는 브로슈어에 값이 있어 v3에서는 답하는 게 맞음.
