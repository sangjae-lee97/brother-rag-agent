# 1차 제출 경로의 A/B/O 재현과 실생성

A는 PR #190를 포함하는 e501252a3b1e88d316344aad18073fbb67ec6126의 일반 1회 생성 설정입니다. B는 사양 범위 보완으로 추린 행과 그 전 검색 순위를 교차로 읽습니다. 원검색의 첫 후보로 시작해 중복 청크를 건너뛰고, A와 같은 슬롯 수까지 고른 뒤 기존 보조 행을 붙입니다. A의 입력 상한을 넘으면 뒤쪽 행을 통째로 빼며, A의 인용 허용 목록을 유지합니다. O는 사람이 PDF에서 정한 원문 구절로 구성한 진단용 조건입니다. 질문·모델·출력 스키마·시스템 지시문을 A와 대조합니다. 조건·장치별 참조 번호는 입력 순서에 맞추어 운영 코드가 다시 매깁니다.

## 준비

ZIP의 runner 폴더에서 PowerShell을 엽니다. 팀 프로젝트에서 쓰는 Python 3.12 환경과 v55b 브로슈어 색인 네 파일을 사용합니다. 입력 토큰 계산에는 tiktoken이 필요합니다.

```powershell
$runner = (Get-Location).Path
$project = "C:\dev\rag_agent_team_sangjae"
$chunks = Join-Path $project "cache\brochure\chunks.jsonl"
$envFile = Join-Path $project ".env"
python -m pip install tiktoken==0.14.0
python .\prepare_source.py $project
```

`--repo`는 위 준비 명령으로 프로젝트에서 꺼낸 `source`의 운영 앱 사본을 가리킵니다. 별도의 e501252 체크아웃을 사용해도 됩니다. 실행할 때 소스 파일의 해시를 확인합니다. 색인 폴더에는 `chunks.jsonl`, `v55b-bm25.pkl`, `items/items-v1.jsonl`, `items/items-v1-bm25.pkl`이 있어야 합니다. 실제 호출에는 팀에서 쓰는 `OPENAI_API_KEY`가 필요하고, 새 하이브리드 검색에는 같은 환경의 `DATABASE_URL`이 필요합니다. 정상 제출 설정은 프로세스 안에만 로드합니다. 실행 결과마다 새 출력 폴더를 사용합니다.

## 추천 실행 — 운영에서 정답을 놓친 두 문항만 A/O 비교

PowerShell에서 아래 한 줄을 실행하면 D4-S64-22와 D4-S64-24의 고정 A/O만 각각 두 번 생성합니다. 총 8회 생성, 검색·임베딩 0회이며 DB 연결은 사용하지 않습니다. 두 조건의 실제 제출 함수와 해시는 생성 전에 확인합니다. 프로젝트 경로가 다르면 명령 끝에 `-Project "프로젝트 경로"`를 추가합니다.

```powershell
powershell -ExecutionPolicy Bypass -File .\run-two-oracles.ps1
```

## 바로 돌릴 네 문항의 고정 A/O

11/27 운영에서 실제로 받은 반환 ID와 v55b 원문으로 A 요청을 복원했습니다. 네 문항 모두 두 회차에서 반환 ID가 일치했고, 실제 입력 토큰 수가 복원한 두 문자열 토큰 합과 같은 고정 차이였습니다. 해시는 로컬 복원 요청을 고정합니다. 운영에서 원래 전송한 HTTP 본문 자체의 해시는 확보되지 않았습니다. 이 네 문항에서 B의 원검색 순위는 복원하지 않아 고정 비교는 A와 O에 한정합니다.

```powershell
$fixed = @("--repo", "$runner\source", "--chunks", $chunks, "--cases", "$runner\four-observed-cases.json", "--oracle", "$runner\current_oracle_spans.json", "--oracle-only", "--replay-lock", "$runner\four-packet-hashes.json")
python .\run_scope.py @fixed --outdir "$runner\check-four"
python .\run_scope.py @fixed --env $envFile --live --outdir "$runner\live-four"
```

첫 명령은 생성·질문 임베딩 0회로 8개 요청의 해시와 토큰 상한을 점검합니다. 둘째 명령은 검색을 다시 하지 않고 네 문항 × A/O × 2회로 공식 생성 API를 16회 호출합니다. 제출 서버의 일반 답변 경로와 같은 생성·검수·인용 검사 함수를 사용하며 응답 원문과 최종 사용자 응답을 따로 기록합니다.

## 새 하이브리드 검색을 한 번만 공유하는 A/B

고정된 표본부터 실행할 수 있습니다. 아래 일곱 문항 중 기존 진단에 사용한 문항이 포함돼 있어 성능 추정에는 독립 문항을 분리합니다. R3-10은 기존 OS 사양 비교가 유지되는지 보는 대조군입니다.

```powershell
python .\run_scope.py --repo "$runner\source" --chunks $chunks --env $envFile --cases .\fresh-250-questions.json --ids D3-S44-03 R-12 R-22 R3-10 R3-24 R3-39 R3-45 --capture-live --outdir .\capture-seven
python .\run_scope.py --repo "$runner\source" --chunks $chunks --env $envFile --cases .\capture-seven\captured.jsonl --live --outdir .\live-seven
```

첫 명령은 문항당 원질문 하이브리드 검색 1회를 실행하고, 범위 보완 전후 후보 본문·순서·추가 메타데이터를 보관합니다. 생성 호출은 0회입니다. 둘째 명령은 저장 후보를 읽고, A와 B의 실제 요청이 변한 문항에 한해 A/B 각각 두 번 생성합니다. 정답표는 입력에 쓰지 않습니다. `--include-unchanged`를 붙이면 동일 패킷에도 두 방식 각각 두 번을 생성합니다. `--ids`를 생략하면 지정한 파일의 모든 문항을 처리합니다.

## 판독

```powershell
python .\grade_runs.py .\live-four
# live-four/grade-sheet.jsonl을 PDF로 판독하고 표시한 필드 및 pdf_reason을 채웁니다.
python .\grade_runs.py .\live-four --grades .\live-four\grade-sheet.jsonl
```

먼저 `blinded.jsonl`과 원문 PDF로 판독합니다. `private-runs.jsonl`에는 문항·회차별 생성 원문, 최종 답, 사용량, 방식 키가 있습니다. `packets.jsonl`에는 허용 목록, 실제 전달되는 발췌·참조 쪽·API 요청, SHA-256 해시, 두 종류의 토큰 추정치가 있습니다. 응답을 확인할 때 근거가 있는 요구 전체, 사용자가 확인 요청한 미기재 사항, 필수 인용, 정상 거부, 근거 없는 단정을 구별합니다. 두 회차 모두 통과했을 때 문항 통과로 집계합니다. `actual-input-check.json`에서 공식 API의 입력 사용량을 검증하며 출력 토큰도 따로 집계합니다. `current_judge_only.json`은 네 문항의 독립 채점 자료입니다.

`wire_tokens`는 전체 직렬화 요청의 토큰 수, `field_tokens`는 시스템 지시문과 입력 문자열의 토큰 합입니다. 두 상한을 모두 적용합니다. 배포본의 같은 출력 스키마를 사용한 현장 네 문항·두 회차는 API의 입력 사용량이 `field_tokens + 68`과 일치했습니다. 이 관찰은 새 실험에서 API가 반환하는 usage로 다시 확인합니다.
