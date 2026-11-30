# 250문항 검색·범위 보완 재현

기출 150·상재 v1 50·v2 50에 6종 원문의 v55b BM25 색인을 적용했다. 1,761개 청크와 배포 BM25 파일은 제공된 day5-brochure-188.zip에서 얻었다. 250문항은 고정 커밋 e501252a3b1e88d316344aad18073fbb67ec6126의 eval/day5_734_gold.jsonl에서 선별했다.

## 구현 범위

- build_cases.py는 고정 체크아웃의 모델 식별, 질의 변환, 제품별 BM25 순위, 각종 검색 우선순위, 절차 선택, 범위 보완을 사용한다. 단어 검색에 쓰는 Kiwi·모델·rank-bm25·NumPy의 버전은 저장소 고정 버전이다.
- 과거 하이브리드의 임베딩과 주석 전 범위 순위 원장은 확보하지 못했다. 벡터 점수를 비워 BM25 순위로 검색하고, SQL의 후보·모델·정규식 필터를 보관된 청크에서 계산했다. 질의 생성과 LLM 응답은 실행하지 않았다.
- 범위 보완이 적용된 54문항 ID는 과거 54문항과 모두 같다. 점검 대상으로 보관된 13개 누락 근거 중 보완 전후 두 순위가 과거와 정확하게 같은 사례는 2개다. 한 입력을 두 번 복제해 독립 회차라고 집계하지 않았다.
- run_scope.py가 A/B 생성 입력을 만든 뒤 score_packets.py가 PDF 쪽 조합과 원문 노출을 검사한다. 범위 조정 없이 찍힌 원래 생성 전 거부는 읽을 수 있는 생성 발췌가 0개다. 생성 전 경로가 반환한 직접 답변은 입력 노출 지표에 포함하지 않았다.
- 각 쪽은 현재 발췌에 들어 있는 해당 PDF 쪽과 허용 청크 ID, 모델 범위 또는 예외의 일치를 확인한다. 내용의 충분성, 실제 생성 결과, 최종 인용 순서·상한, 같은 청크의 다른 쪽에 걸친 원문은 이 쪽 진단에서 독립 판정하지 않는다.
- 152개 정답형은 대안 중 한 필수 쪽 조합이 전부 있어야 통과한다. 명시 조합이 없는 72개는 지정된 값 쪽 중 하나가 보이는지 별도로 센다. 26개 근거 없음 문항은 채점 분모에서 제외하며 출력 거부율은 이 실험으로 판단하지 않는다.
- 직접 근거 문구는 실험 전 문항별추적.md에 기록됐던 13개 청크에서 원문의 기호·공백을 정규화해 지정 문자열들이 실제 출력된 같은 ref에 모두 있는지 확인했다. R-19의 점검 문구는 음압 49 dB 구성요소다.

## 파일

- lexical-snapshots.jsonl은 정답을 보지 않고 만든 보완 전후 순위 및 scope 원자료다.
- grading-gold-250.jsonl은 원문 채점 정보 전체다. page-sets.jsonl은 쪽 조합 집계용 필드만 옮겼다.
- rank-audit.json은 과거·재현 순위 비교와 기존 특정 근거 13건을 담고 있다.
- packet-scores.json은 문항별 쪽 조합·노출 원문 검사와 집계 자료다.
- score-summary.txt는 최종 비교를 간단하게 담았다.

## 재생

고정 소스의 requirements.txt에서 kiwipiepy 0.25.1, kiwipiepy_model 0.25.0, rank-bm25 0.2.2, numpy 2.5.5와 generator의 runtime requirements를 사용한다. 가상환경에서 툴체인의 패키지를 유지하고, 저장소 설정 및 source path는 인자로 전달한다. 논문·정답표는 런타임 검색에 사용하지 않는다.

```bash
python build_cases.py --repo REPO --data HANDOFF --cases page-sets.jsonl --out lexical-snapshots.jsonl
python ../runner/run_scope.py --repo REPO --chunks HANDOFF/chunks.jsonl --cases lexical-snapshots.jsonl --outdir arm-packets
python score_packets.py --gold page-sets.jsonl --cases lexical-snapshots.jsonl --packets arm-packets/packets.jsonl --chunks HANDOFF/chunks.jsonl --anchors rank-audit.json --out packet-scores.json
```

HANDOFF에는 day5-brochure-188.zip의 chunks.jsonl, v55b-bm25.pkl, v55b-bm25.meta.json, items가 필요하다. REPO는 위 고정 커밋 체크아웃, arm-packets는 새 출력 폴더다. rank-audit.json을 다시 만들 때는 audit_ranks.py --cases lexical-snapshots.jsonl --anchor-report 문항별추적.md --scope-report '입력교환(1).md' --out rank-audit.json을 실행한다.
