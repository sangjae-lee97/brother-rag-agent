# 지표 리포트 · prod-reasoning-v3-1126-heavy-b

| 지표 | 값 | 분모 |
|---|---|---|
| Hit@5 | 43/45 (95.6%) | 정답형 |
| Evidence | 29/45 (64.4%) | 근거 채점 대상 정답형 |
| Answer | 0/1 (0.0%) | 채점된 정답형 (미채점 44) |
| 정답형인데 거부 | 0/45 | 정답형 |
| Abstention | 5/5 (100.0%) | 근거 없음·범위 밖 |
| False Answer | 0/5 | 근거 없음·범위 밖 |
| P50 / P95 | 24964 / 47192 ms | 완료 49건, 평가기 왕복 |
| 토큰 | 5,324,238 (입력 4,993,169 · 출력 331,069) | 응답 usage |
| 비용 | - | --price-in/--price-out |
| 상태 | {'OK': 44, 'TIMEOUT': 1, 'NO_EVIDENCE': 5} | 전체 50 |

## 문항별

| 문항 | 유형 | 상태 | Hit@5 | Evidence | Answer | 거부 | 모델 | 인용 | 답변 |
|---|---|---|---|---|---|---|---|---|---|
| R5-01 | answerable | OK | O | X | - |  |  | INKJET64, INKJET461 | **ADF 급지 판정** - **DCP-T730DW:** ① 길이 180 mm 문서는 지원하지 않습니다. ADF 길이 범위가 210–355.6  |
| R5-02 | answerable | OK | O | O | - |  |  | INKJET146, INKJET152, INKJET147, INKJET153 | ① **[페이지에 맞춤]** - **DCP-T530DW:** Legal 크기 문서에는 사용할 수 없습니다. 스캐너 유리 위 문서가 3도 이상 기 |
| R5-03 | answerable | OK | O | O | - |  |  | INKJET164, INKJET165, INKJET166, INKJET460 | 컬러 팩스로는 세 방식 모두 보낼 수 없습니다. MFC-T930DW에서 ① 수동 팩스 송신, ② 통화 종료 시 팩스 송신, ③ 동보 전송은 각각 |
| R5-04 | answerable | OK | O | O | - |  |  | INKJET102, INKJET103 | ① 파일 이름이 25자이면 20자 이하가 아니므로 색인 시트에 올바르게 인쇄되지 않습니다. 파일 이름에 영숫자 이외 문자가 있으면 색인 시트에서 |
| R5-05 | answerable | OK | O | O | - |  |  | INKJET42, INKJET77 | ① 안 됩니다. DCP-T835DW 용지함에는 봉투용지를 최대 10매까지 넣을 수 있으므로 12매를 한 번에 넣지 마십시오. 인쇄면이 아래를 향 |
| R5-06 | answerable | OK | O | O | - |  |  | LASER64, LASER74, LASER75 | ① MFC-L2885DW에서 Windows [보안 인쇄]로 보낸 문서는 4자리 암호를 제품 제어판에 입력하기 전에는 인쇄되지 않습니다. 인쇄 전 |
| R5-07 | answerable | OK | O | O | - |  |  | LASER56, LASER136, LASER138 | 두 모델 모두 다음과 같습니다.  - **DCP-L2640DW**: ① 잉크젯 인쇄용 용지나 무탄소 용지를 사용해 제품이 손상된 경우, 그 손상 |
| R5-08 | answerable | OK | O | O | - |  |  | INKJET277, LASER426, INKJET276, LASER416, LASER415 | **‘보고서_2026.pdf’ 다운로드·인쇄:** 두 모델 모두 한국에서는 한글 파일명 문서를 다운로드할 수 없습니다. 한국에서는 Brother |
| R5-09 | answerable | OK | O | O | - |  |  | INKJET211, INKJET212, LASER245, LASER246 | ① 두 모델 모두 [설정(+이미지)] 또는 [오류만(+이미지)]으로 설정했더라도 **실시간 송신이 [설정]이면** 송신 확인 리포트에 첫 페이지 |
| R5-10 | answerable | OK | X | X | - |  |  | INKJET7 | ① **포트 위치** - **DCP-T730DW:** USB 포트가 제품 측면(외부)에 있습니다. 해당 안내에는 유선 네트워크 포트가 명시되어  |
| R5-11 | answerable | OK | O | X | - |  |  | LASER1 | ① 두 모델 모두 토너 카트리지·드럼 유니트 어셈블리를 설치하기 전에 주황색 부품을 분리합니다.  ② 두 모델의 USB 케이블은 2m 이하의 U |
| R5-12 | answerable | OK | O | O | - |  |  | INKJET235, LASER271, LASER629 | ① **Windows Server**(기본 네트워크 기능 표 기준) - **MFC-T930DW:** 네트워크 스캔과 PC-FAX 송신·수신은 지 |
| R5-13 | answerable | OK | O | O | - |  |  | INKJET413, LASER534 | 네 모델 모두 메뉴 설정은 정전 후에도 영구 저장되어 손실되지 않지만, 대비·해외 모드 같은 임시 설정은 손실됩니다.  / 모델 / 날짜·시간  |
| R5-14 | answerable | OK | O | O | - |  |  | INKJET356, LASER484 | ① 두 모델 모두 [기본(VoIP 경우)]을 선택하면 모뎀 속도가 9,600bps로 낮아지고 ECM(오류 정정 모드)이 해제됩니다. 두 모델의  |
| R5-15 | answerable | OK | O | O | - |  |  | INKJET450, INKJET411, LASER532, LASER617 | ① 두 모델 모두 기본 암호는 제품 뒷면의 “Pwd” 표시에서 확인하고, 암호를 잊으면 제품을 출하 시 기본 설정으로 재설정합니다. 이때 암호도 |
| R5-16 | answerable | OK | O | X | - |  |  | INKJET287, INKJET293, LASER432, LASER438, INKJET288 | ① AirPrint로 드라이버 설치 없이 Mac에서 바로 팩스를 보낼 수 있는 모델은 **MFC-T930DW와 MFC-L2885DW**입니다.  |
| R5-17 | answerable | OK | O | X | - |  |  | INKJET201, INKJET202, INKJET203, LASER234, LASER235 | **MFC-T930DW와 MFC-L2885DW 모두** 외부 TAD는 2회 벨울림으로 설정하는 것이 권장됩니다. TAD가 응답하기 전에는 Bro |
| R5-18 | answerable | OK | O | O | - |  |  | INKJET416, LASER541, INKJET417 | 절전 모드 카운트다운 최대 시간은 DCP-T830DW가 60분(1~60분 설정), MFC-L2805DW가 50분이므로 DCP-T830DW가 10 |
| R5-19 | answerable | OK | O | O | - |  |  | INKJET64, INKJET459, LASER624, LASER52 | ① 최소 길이가 가장 짧은 문서는 DCP-L2640DW의 147.3 mm이고, 최소 길이 요구가 가장 긴 모델은 DCP-T730DW의 210 m |
| R5-20 | answerable | OK | O | O | - |  |  | INKJET413, LASER534 | - MFC-T930DW: 약 24시간 유지 - MFC-L2805DW: 약 2시간 유지 - MFC-L2885DW: 약 60시간 유지  ① 가장 긴 |
| R5-21 | answerable | OK | O | O | - |  |  | INKJET155, LASER143 | ① 최소 여백 기준은 DCP-T530DW가 3mm 이상, MFC-L2805DW가 4.0mm 이상이므로 차이는 1mm이며 MFC-L2805DW가  |
| R5-22 | answerable | OK | O | O | - |  |  | INKJET67 | ① 팩스(A4, 스캐너 유리): 상단+하단 3+3=6mm, 왼쪽+오른쪽 3+3=6mm. ② 팩스(A4, ADF): ADF 사용 시 각 불가능 영 |
| R5-23 | answerable | OK | O | O | - |  |  | INKJET464, LASER630, LASER631 | ① 동봉품을 제외한 교체용 소모품의 공칭 출력량 기준으로, MFC-T930DW의 검정 잉크병 BTD100BK(약 7,500페이지)는 2개 분량입 |
| R5-24 | answerable | OK | O | O | - |  |  | LASER623 | ① 비품 포함 중량 순서는 HL-L2464DW·DCP-L2605DW(각 10.1 kg), DCP-L2640DW(11.4 kg), MFC-L280 |
| R5-25 | answerable | OK | O | X | - |  |  | INKJET460, INKJET73, INKJET86, INKJET71, INKJET79 | 두 모델의 값은 같습니다.  - **DCP-T730DW**: ① [사용자(25-400%)]의 최대 확대율은 400%, 최소 축소율은 25%이므로 |
| R5-26 | answerable | OK | O | X | - |  |  | INKJET308, INKJET310, LASER451 | ① **MFC-T930DW:** 팩스 또는 팩스 저널 리포트를 다른 팩스기로 보내기 전에 기지국 ID를 설정해야 합니다. 오류는 [중지/나가기] |
| R5-27 | answerable | OK | O | X | - |  |  | INKJET368, INKJET269 | ① [기기 재설정] 후 유지되는 항목 - **DCP-T830DW:** 관리자 암호와 네트워크 설정이 유지됩니다. 주소록·팩스 데이터·통화 이력은 |
| R5-28 | answerable | OK | O | O | - |  |  | LASER386, LASER388, LASER389 | ① MFC-L2885DW에서 Secure Function Lock 3.0이 실행되면 제품은 자동으로 **일반 사용자 모드**로 전환됩니다.  ② |
| R5-29 | answerable | OK | O | O | - |  |  | LASER347, LASER345, LASER354, LASER353 | 두 모델(DCP-L2640DW, MFC-L2885DW)에 동일하게 적용됩니다.  ① [Common Name (일반 이름)]은 필수이며 64바이트 |
| R5-30 | answerable | OK | O | O | - |  |  | LASER370, LASER343, LASER618 | 두 모델 모두 동일하게 적용됩니다.  ① [SNMP v1/v2c read-write access]는 사용자를 인증하지 않고 데이터도 암호화하지  |
| R5-31 | answerable | OK | O | O | - |  |  | LASER395 | 두 모델 모두 아래 설정이 적용됩니다.  ① SSL 또는 TLS를 선택하면 [서버 인증서 확인] 확인란이 자동으로 선택되고, [포트] 값이 선택 |
| R5-32 | answerable | TIMEOUT | X | X | X |  |  |  |  |
| R5-33 | answerable | OK | O | O | - |  |  | INKJET381, INKJET452, INKJET143 | 두 모델(DCP-T835DW·MFC-T930DW) 모두 다음과 같습니다.  ① 웹 기반 관리의 [Network (네트워크)] > [Network |
| R5-34 | answerable | OK | O | X | - |  |  | LASER477, LASER521, LASER523, LASER443, LASER520 | DCP-L2605DW: ① 94 mm 간격의 점·반복 표식은 드럼 표면에 라벨 접착제 같은 이물질이 묻었거나 드럼 유니트가 손상된 경우일 수 있 |
| R5-35 | answerable | OK | O | O | - |  |  | LASER456, LASER455 | ① **[연결 오류 07]** 원인은 날짜와 시간 설정이 올바르지 않은 것입니다. 날짜와 시간을 올바르게 설정하십시오. 전원 코드가 연결되지 않 |
| R5-36 | answerable | OK | O | X | - |  |  | INKJET379, INKJET401, INKJET81, INKJET399, INKJET398 | 두 모델 모두 가로줄·텍스트 누락에는 프린트 헤드 점검·청소, 운반 후 번짐·흐릿함에는 인쇄 정렬 조정, 세로선에는 용지 급지 조정, 용지 건조 |
| R5-37 | answerable | OK | O | O | - |  |  | LASER306, LASER490 | 두 모델 모두 다음과 같습니다.  ① 네트워크 구성 보고서의 IP 주소가 `0.0.0.0`이면 1분 정도 기다렸다가 보고서를 다시 인쇄하십시오. |
| R5-38 | answerable | OK | O | X | - |  |  | LASER176, LASER233 | ① 같은 전화선의 컴퓨터에서 팩스를 보낼 때 Brother 제품이 방해하는 경우: - **MFC-L2805DW:** [팩스 감지]를 [끄기]로  |
| R5-39 | answerable | OK | O | O | - |  |  | LASER498, LASER130 | 두 모델 모두 다음과 같습니다.  ① iOS 장치에서 여러 페이지 문서를 인쇄할 때 첫 페이지만 인쇄되면 최신 버전의 OS를 실행 중인지 확인합 |
| R5-40 | answerable | OK | O | X | - |  |  | LASER58, LASER386, LASER385, LASER625, LASER154 | ④ [LDAP 인증]은 MFC-L2885DW만 지원하며, 나머지 대상 4종은 지원하지 않습니다. ④ [Active Directory 인증]은 M |
| R5-41 | answerable | OK | O | O | - |  |  | LASER405, LASER538, LASER79 | ① 4자리 암호 [설정 잠금] 지원 모델은 MFC-L2805DW와 MFC-L2885DW이며, 위 경로가 서로 다릅니다. ② 세 가지 볼륨 조정  |
| R5-42 | answerable | OK | O | X | - |  |  | LASER413, LASER528 | ① 두 기능의 유일한 대상 모델은 MFC-L2885DW입니다. ② [메인 홈 화면 설정]의 유일한 대상 모델도 MFC-L2885DW이나, LCD |
| R5-43 | answerable | OK | O | X | - |  |  | INKJET366 | ① 세 조건을 모두 기준으로 한 3종·2종 구분은 발췌만으로 확정할 수 없습니다. DCP-T530DW와 DCP-T730DW는 USB 포트가 제품 |
| R5-44 | answerable | OK | O | O | - |  |  | LASER375, LASER173 | ① 대상 레이저 5종 모두 같은 인증 방법을 지원합니다. - **EAP-TTLS 내부 인증 4가지:** CHAP, MS-CHAP, MS-CHAP |
| R5-45 | answerable | OK | O | X | - |  |  | INKJET398, INKJET98, INKJET461, INKJET178, INKJET176 | ① 인쇄 품질 확인 패턴 샘플 구분 및 진입 방식 - DCP-T530DW: 별도로 구분되는 패턴 샘플입니다. - DCP-T730DW·DCP-T8 |
| R5-46 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-47 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-48 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-49 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
| R5-50 | no_evidence | NO_EVIDENCE | - | - | - | O |  |  | 제공된 설명서에서 질문을 뒷받침하는 근거를 찾지 못했습니다. |
