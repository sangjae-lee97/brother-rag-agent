# v5.4 색인 배포 (서버 담당용)

## 무엇인가
- v5 청크·v5 벡터 그대로 + **BM25만** 바뀜: v5 본문·제목에 색인 시점 생성 질문(questions)만 붙임.
- 생성은 색인 시점 1회(gpt-6-luna, 상재 개인 키, 1,614청크). 질문 처리 중 LLM 호출·생성 입력은 바뀌지 않음 → 질문당 토큰 그대로.
- 운영진 비공개 Q&A 조건에 따라 생성 기록을 보관한다(팀 안에서만).

## 파일
| 파일 | 내용 |
|---|---|
| v5.4-bm25.pkl | 서버용 BM25 색인 (SHA-256 3be01fb656d7…0fd9) |
| v5.4-bm25.meta.json | 메타: v5 청크 해시 7e82476b…faec, 1,614청크, 생성 파일·프롬프트 해시 |
| chunks.v5.jsonl | v5 청크 (벡터 적재용) |
| full-luna.jsonl | 생성 기록: 청크별 질문·키워드, 본문 해시, 모델, 프롬프트 해시, 시각, 토큰, 요청 ID |
| build_v54.py, prompt_aug1.txt | BM25 빌더와 생성 프롬프트 (재현용) |

## 순서 (저장소 루트, main 코드)
```
# 1) 새 이름으로 v5 청크·벡터 등록 (v5 임베딩이 DB에 있으면 새 임베딩 0개, 없으면 바뀐 청크만 새로)
python -m scripts.index_chunks load <경로>/chunks.v5.jsonl --index-version v5.4-openai-1024
# 2) BM25 업로드 (.meta.json은 같은 폴더에 있어야 함, 청크 수 1,614 자동 확인)
python -m scripts.index_chunks bm25 --index-version v5.4-openai-1024 --path <경로>/v5.4-bm25.pkl
# 3) deploy/vercel/vercel.env 의 INDEX_VERSION=v5.4-openai-1024 → 배포 → 44문항 확인(오류 0, 응답 형식, 질문당 토큰이 v5.2와 비슷한지)
```
- 되돌리기: INDEX_VERSION을 1차 제출 값(v5.2-openai-1024)으로.
- 서버의 BM25 캐시는 `/tmp/bm25-<schema>-<INDEX_VERSION>.pkl`이라 이름이 바뀌면 새로 받는다.

## 주의
- 상재 쪽 HTTP 확인(254·사용자형 50) 결과가 괜찮을 때 진행. 결과는 따로 공유.
- 생성물·청크는 PDF 파생물이라 Git·팀 밖에 올리지 않는다.
