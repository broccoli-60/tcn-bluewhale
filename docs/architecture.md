# 구조

[← README로 돌아가기](../README.md)

## 모듈 구성

| 영역 | 모듈 | 줄 수 | 하는 일 |
|---|---|---:|---|
| 진입점 | `bluewhale.py` | 24 | 기존 메인 윈도우에 TCP·UDP Raw 송신 모드를 조합해 실행 |
| 메인 화면 | `main.py` | 6,364 | TX/RX 패널, TRDP 헤더 생성(CRC32 FCS), 자동 반복 전송 |
| 수신 | `rx_mode.py` | 6,075 | 수신 스레드(Npcap · raw socket), TRDP PD/MD 헤더 파싱, 패킷 뷰어 |
| 수신 | `rx_graph.py` | 1,028 | 수신 값 시계열 그래프 |
| 편성 관리 | `ecsc_ecsp.py` | 3,034 | ECSC-ECSP 제어 텔레그램, TTDB 요청·응답 디코드, 편성도 |
| 송신 | `tx_builder.py` | 2,716 | 비트 단위 페이로드 빌더 |
| 송신 | `tx_targets_dialogs.py` | 1,947 | 송신 대상 여러 개 관리 |
| 송신 | `md_packet.py` | 184 | MD 패킷 헬퍼, UUID v1 세션 ID |
| 송신 | `tcp_client.py` · `tcp_server.py` · `tcp_transport.py` | 211 | 작업 스레드가 소켓을 소유하는 TCP 송수신 |
| 송신 | `udp_raw_packet.py` | 113 | IPv4/UDP 헤더와 체크섬을 직접 만들어 raw socket으로 송신 |
| 데이터 | `Tx_csv_loader.py` · `Rx_CsvExport.py` | 506 | 송신 정의 CSV 불러오기, 수신 이력 CSV 내보내기 |
| 문서화 | `generate_manual*.py` · `take_screenshots.py` | 2,409 | 실제 화면을 캡처해 Word 매뉴얼을 자동 생성 |

## 수신 경로

```mermaid
flowchart TB
    NIC["네트워크 카드"] --> Q{"Npcap 설치됨?"}
    Q -- 예 --> NP["Npcap 캡처<br/>BPF 필터 · 드라이버 타임스탬프"]
    Q -- 아니오 --> SK["raw socket<br/>+ 경고 표시"]
    NP --> PD["_process_datagram()<br/>공통 처리"]
    SK --> PD
    PD --> P1["TRDP PD/MD 헤더 파싱<br/>Sequence · FCS · BCC 검증"]
    P1 --> V1["패킷 뷰어 · 송신원별 카운트"]
    P1 --> V2["TTDB 디코드<br/>(ECSC-ECSP 모드)"]
    P1 --> V3["CSV 내보내기<br/>밀리초 타임스탬프"]
```

두 수신 방식이 같은 `_process_datagram()`을 거치도록 먼저 리팩터링한 뒤 Npcap 경로를 추가했습니다. 그래서 수신 방식이 바뀌어도 파싱·표시 로직은 그대로입니다.

## 설계 원칙

- **기존 코드를 크게 고치지 않고 덧붙이기:** TCP·UDP Raw 모드는 `main.py`를 수정하지 않고 `bluewhale.py`에서 조합했습니다. 새로 추가한 파일은 300줄 이하로 유지했습니다.
- **소켓은 작업 스레드만 다루기:** UI 스레드는 송신 요청을 큐에 넣고 완료 신호만 받습니다. 화면이 멈추지 않고 종료도 깔끔합니다.
- **규격의 가정을 문서로 남기기:** 규격 발췌본에 없는 필드 크기 같은 가정은 코드 옆 문서에 적어, 실제 장비와 다를 때 어디를 고칠지 바로 알 수 있게 했습니다.

## 테스트

| 파일 | 개수 | 검증 내용 |
|---|---:|---|
| `test_ttdb_telegrams.py` | 23 | 실제 장비에서 캡처한 TTDB 응답을 고정 데이터로 써서 디코드 결과 확인 |
| `test_tx_transports.py` | 6 | TCP 양방향 송수신·재접속·바인드 실패 처리, UDP Raw 헤더 체크섬과 크기 초과 거부 |
| `test_tx_modes_ui.py` | 6 | 모드별 화면 전환, 반복 전송이 정확한 횟수에서 멈추는지, 기존 UDP/NTP/TRDP 루프백 |

UI 화면은 `render_tx_modes.py`로 화면 없이(offscreen) 렌더링해 확인했습니다. 이 저장소의 스크린샷이 그 결과입니다.
