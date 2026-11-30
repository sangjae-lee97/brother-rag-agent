# 지표 리포트 · prod-reasoning-v3-1126-r2

| 지표 | 값 | 분모 |
|---|---|---|
| Hit@5 | 44/45 (97.8%) | 정답형 |
| Evidence | 27/45 (60.0%) | 근거 채점 대상 정답형 |
| Answer | - | 채점된 정답형 (미채점 45) |
| 정답형인데 거부 | 0/45 | 정답형 |
| Abstention | 5/5 (100.0%) | 근거 없음·범위 밖 |
| False Answer | 0/5 | 근거 없음·범위 밖 |
| P50 / P95 | 24712 / 47233 ms | 완료 50건, 평가기 왕복 |
| 토큰 | 5,290,923 (입력 4,987,915 · 출력 303,008) | 응답 usage |
| 비용 | - | --price-in/--price-out |
| 상태 | {'OK': 45, 'NO_EVIDENCE': 5} | 전체 50 |

## 문항별

| 문항 | 유형 | 상태 | Hit@5 | Evidence | Answer | 거부 | 모델 | 인용 | 답변 |
|---|---|---|---|---|---|---|---|---|---|
| R5-01 | answerable | OK | O | X | - |  |  | INKJET64, INKJET459, INKJET458 | 따라서 180 mm 문서 5매의 연속 급지는 DCP-T830DW만 지원하며, 330 mm 문서 5매의 연속 급지는 두 모델 모두 지원하지 않습니 |
| R5-02 | answerable | OK | O | O | - |  |  | INKJET146, INKJET152, INKJET153, INKJET147 | 두 모델 모두 다음과 같습니다.  ① **[페이지에 맞춤]**은 Legal 크기 문서에는 사용할 수 없습니다. 또한 스캐너 유리 위 문서가 3도 |
| R5-03 | answerable | OK | O | X | - |  |  | INKJET164, INKJET166, INKJET460 | ① 아니요. 수동 팩스 송신은 흑백 팩스에서만 사용할 수 있습니다. ② 제공된 설명 발췌에는 ‘통화 종료 시 팩스 송신’의 컬러 송신 가능 여부 |
| R5-04 | answerable | OK | O | O | - |  |  | INKJET102, INKJET103 | ① 파일 이름은 20자 이하일 때만 색인 시트에 올바르게 인쇄됩니다. 따라서 25자 파일 이름은 올바르게 인쇄되지 않습니다. 영숫자 이외 문자가 |
| R5-05 | answerable | OK | O | O | - |  |  | INKJET42, INKJET61, INKJET77 | ① 안 됩니다. DCP-T835DW 용지함에는 봉투용지를 최대 10매까지 넣을 수 있으므로 12매는 한 번에 넣지 마십시오. 인쇄면이 아래를 향 |
| R5-06 | answerable | OK | O | O | - |  |  | LASER64, LASER75, LASER74 | ① MFC-L2885DW에서 Windows [보안 인쇄]로 전송한 문서는 인쇄 전에 제품 전원이 꺼지면 보안 데이터가 삭제됩니다. 정상적으로 인 |
| R5-07 | answerable | OK | O | O | - |  |  | LASER56, LASER136, LASER138 | 두 모델 모두 다음과 같습니다.  ① 잉크젯 인쇄용 용지 또는 무탄소 용지는 사용하지 마십시오. 사용하면 용지 걸림이나 제품 손상이 발생할 수  |
| R5-08 | answerable | OK | O | O | - |  |  | INKJET277, LASER426, INKJET276, LASER415, LASER416 | ‘보고서_2026.pdf’처럼 한글 파일명인 문서는 한국에서 두 모델 모두 다운로드할 수 없어 인쇄할 수 없습니다. 한국에서는 Brother W |
| R5-09 | answerable | OK | O | O | - |  |  | LASER245, LASER246, INKJET211, INKJET212 | ① 두 모델 모두 [설정(+이미지)] 또는 [오류만(+이미지)]을 선택했더라도 실시간 송신이 [설정]이면 첫 페이지 이미지가 송신 확인 리포트에 |
| R5-10 | answerable | OK | X | X | - |  |  | INKJET7 | ① 포트 위치 - **DCP-T730DW:** USB 포트는 제품 측면(외부)에 있습니다. 이 모델의 안내에는 측면 USB 포트가 표시되어 있으 |
| R5-11 | answerable | OK | O | X | - |  |  | LASER1 | ① 두 모델 모두 토너 카트리지·드럼 유니트 어셈블리를 설치하기 전에 **주황색 부품**을 분리합니다.  ② 두 모델 모두 유선 연결 케이블 규 |
| R5-12 | answerable | OK | O | O | - |  |  | INKJET235, LASER271 | / 모델 / Windows Server: 스캔·PC-FAX / Windows Server에서 표에 지원되는 기능 / macOS PC-FAX /  |
| R5-13 | answerable | OK | O | O | - |  |  | INKJET413, LASER534 | 네 모델 모두 메뉴 설정은 정전 후에도 영구 저장되어 손실되지 않지만, 대비·해외 모드 같은 임시 설정은 손실됩니다.  / 모델 / 날짜 및 시 |
| R5-14 | answerable | OK | O | O | - |  |  | INKJET356, LASER484 | ① 두 모델 모두 [기본(VoIP 경우)]을 선택하면 모뎀 속도가 9,600bps로 낮아지고 ECM(오류 정정 모드)이 해제됩니다. 전화선 간섭 |
| R5-15 | answerable | OK | O | X | - |  |  | INKJET450, LASER617 | ① 두 모델 모두 기본 암호는 제품 뒷면의 “Pwd” 표시에서 확인할 수 있고, 암호를 잊으면 제품을 출하 시 기본 설정으로 재설정합니다. 재설 |
| R5-16 | answerable | OK | O | X | - |  |  | INKJET287, INKJET293, LASER432, LASER438, LASER433 | ① **MFC-T930DW와 MFC-L2885DW**에서 드라이버 설치 없이 AirPrint로 Mac에서 바로 팩스를 송신할 수 있습니다. Ai |
| R5-17 | answerable | OK | O | X | - |  |  | INKJET202, INKJET201, INKJET203, LASER234, LASER235 | **① 벨울림과 [벨소리 지연]** - **MFC-T930DW:** 외부 TAD는 **4회 벨소리 내에 응답**해야 하며 **2회 벨소리**가  |
| R5-18 | answerable | OK | O | O | - |  |  | INKJET416, LASER541, INKJET417 | DCP-T830DW의 절전 시간은 1~60분, MFC-L2805DW는 최대 50분이므로 DCP-T830DW가 최대 설정 시간을 10분 더 길게  |
| R5-19 | answerable | OK | O | O | - |  |  | INKJET64, LASER52 | ADF 문서 규격 비교: - DCP-T730DW: 길이 210–355.6 mm, 너비 139.7–215.9 mm, 무게 64–90 g/m²(범위 |
| R5-20 | answerable | OK | O | O | - |  |  | INKJET413, LASER534 | 유지 시간은 MFC-T930DW 약 24시간, MFC-L2805DW 약 2시간, MFC-L2885DW 약 60시간입니다. ① 가장 긴 MFC-L |
| R5-21 | answerable | OK | O | O | - |  |  | INKJET155, LASER143 | ① 최소 여백 기준은 DCP-T530DW가 위쪽·왼쪽 3mm 이상, MFC-L2805DW가 위쪽·왼쪽 4.0mm 이상이므로 차이는 1mm이며 M |
| R5-22 | answerable | OK | O | O | - |  |  | INKJET67 | / 작업 / 상단+하단 불가능 영역 / 왼쪽+오른쪽 불가능 영역 / /---/---:/---:/ / ① 팩스(A4, 스캐너 유리) / 6mm ( |
| R5-23 | answerable | OK | O | O | - |  |  | INKJET464, LASER630, LASER631 | ① 동봉품을 제외한 공칭 출력량 기준으로 필요한 교체용 소모품은 다음과 같습니다. - MFC-T930DW: 검정 잉크병 BTD100BK는 약 7 |
| R5-24 | answerable | OK | O | O | - |  |  | LASER623 | ① 비품 포함 중량이 가장 큰 모델은 MFC-L2885DW(11.8 kg), 가장 가벼운 모델군은 HL-L2464DW와 DCP-L2605DW(각 |
| R5-25 | answerable | OK | O | X | - |  |  | INKJET460, INKJET73, INKJET86, INKJET147 | 두 모델의 질문 항목은 같습니다: 배율 비 16배, N in 1 최대 16페이지, 복사 매수 1~999매, 회색조 256레벨, 포스터 분할 2x |
| R5-26 | answerable | OK | O | X | - |  |  | INKJET308, INKJET310, LASER451 | ① **MFC-T930DW:** 팩스 또는 팩스 저널 리포트를 전송하기 전에 기지국 ID를 설정해야 합니다. 먼저 **[중지/나가기]**를 눌러 |
| R5-27 | answerable | OK | O | X | - |  |  | INKJET368, INKJET435, INKJET269 | ① [기기 재설정] 후 주소록, 관리자 암호, 네트워크 설정은 유지됩니다. 팩스 데이터와 통화 이력도 팩스 기능이 있는 모델에서는 유지됩니다.  |
| R5-28 | answerable | OK | O | O | - |  |  | LASER386, LASER388, LASER389 | ① Secure Function Lock 3.0이 실행되면 제품은 자동으로 일반 사용자 모드(Public Mode)로 전환됩니다. 일부 기능은  |
| R5-29 | answerable | OK | O | O | - |  |  | LASER349, LASER347, LASER353, LASER345, LASER354 | 두 모델 모두 다음과 같습니다.  ① [Common Name (일반 이름)]은 64바이트보다 짧아야 합니다. SSL/TLS 통신으로 제품에 접속 |
| R5-30 | answerable | OK | O | O | - |  |  | LASER370, LASER343 | 두 모델 모두에 해당합니다.  ① [SNMP v1/v2c read-write access]는 사용자를 인증하지 않고 데이터도 암호화하지 않으므로 |
| R5-31 | answerable | OK | O | O | - |  |  | LASER395, LASER356 | 두 모델(MFC-L2805DW와 MFC-L2885DW)에 동일하게 적용됩니다.  ① SSL 또는 TLS를 선택하면 [서버 인증서 확인]이 자동으 |
| R5-32 | answerable | OK | O | O | - |  |  | LASER515, LASER514 | ① Brother는 드럼 수명의 합리적인 판별 기준으로 **드럼 회전 수**를 사용합니다. 드럼이 정격 페이지 배출량에 해당하는 출고 시 설정된 |
| R5-33 | answerable | OK | O | O | - |  |  | INKJET143, INKJET381 | ① 발췌에는 DCP-T835DW와 MFC-T930DW의 [보안 스캔] 활성화나 [Protocol (프로토콜)] 메뉴 설정 절차가 없어, 먼저 확 |
| R5-34 | answerable | OK | O | X | - |  |  | LASER477, LASER523, LASER443, LASER520, LASER525 | DCP-L2605DW: ① 94 mm 간격의 점·반복 표식은 드럼에 라벨 접착제 같은 이물질이 붙었거나 드럼이 손상된 경우일 수 있습니다. 먼저 |
| R5-35 | answerable | OK | O | O | - |  |  | LASER456, LASER455 | ① **[연결 오류 07]**: 날짜와 시간 설정이 올바르지 않습니다. 날짜와 시간을 올바르게 설정하십시오. 전원 코드가 연결되지 않았으면 날짜 |
| R5-36 | answerable | OK | O | X | - |  |  | INKJET379, INKJET401, INKJET81, INKJET406 | 두 모델 모두 ① 프린트 헤드 청소, ② 운반 후 인쇄 정렬 조정, ③ 용지 급지 조정, ④ Windows 얼룩 감소를 사용할 수 있습니다. M |
| R5-37 | answerable | OK | O | O | - |  |  | LASER306, LASER490 | 두 모델 모두 다음과 같습니다.  ① [네트워크 구성 보고서]의 IP 주소가 0.0.0.0이면 1분 정도 기다렸다가 보고서를 다시 인쇄하십시오. |
| R5-38 | answerable | OK | O | X | - |  |  | LASER176, LASER233 | ① MFC-L2805DW는 동일한 전화선에 연결된 컴퓨터에서 팩스를 송신할 때 제품이 방해하면 [팩스 감지]를 [끄기]로 설정합니다. (팩스)  |
| R5-39 | answerable | OK | O | O | - |  |  | LASER498, LASER130 | 두 모델(DCP-L2640DW, MFC-L2885DW)에 공통으로 적용됩니다.  ① iOS 장치에서 여러 페이지 문서를 인쇄했는데 첫 페이지만  |
| R5-40 | answerable | OK | O | X | - |  |  | LASER58, LASER386, LASER385 | / 모델 / ① Windows [보안 인쇄] / ② [Secure Function Lock 3.0] / ③ [ADF에서 양면 팩스 송신] / ④ |
| R5-41 | answerable | OK | O | X | - |  |  | LASER538, LASER79 | ③ [인쇄 옵션]을 거치지 않고 바로 [시험 인쇄]로 진입하는 유일한 대상 모델은 HL-L2464DW입니다. ② 대상 5종 중 해당 [볼륨] 조 |
| R5-42 | answerable | OK | O | X | - |  |  | LASER528, LASER583, LASER576 | ③ [부품 수명] 메뉴에서 [토너]와 [드럼]을 선택하는 모델은 HL-L2464DW, DCP-L2605DW, DCP-L2640DW, MFC-L2 |
| R5-43 | answerable | OK | O | X | - |  |  | INKJET26, INKJET34, INKJET366 | ① 세 조건을 모두 충족하는 3종은 **DCP-T830DW, DCP-T835DW, MFC-T930DW**입니다. 세 모델 모두 USB/이더넷 포 |
| R5-44 | answerable | OK | O | O | - |  |  | LASER375, LASER173 | ① 대상 레이저 5종 모두 다음 IEEE 802.1x 인증 방법을 지원합니다. - **EAP-TTLS 내부 인증 방법 4가지:** CHAP, M |
| R5-45 | answerable | OK | O | X | - |  |  | INKJET398, INKJET120 | 따라서 패턴 샘플은 DCP-T530DW가 별도이고 DCP-T730DW·DCP-T830DW·DCP-T835DW가 공통이며, [잉크] 버튼 진입과  |
| R5-46 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-47 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-48 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-49 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-50 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
