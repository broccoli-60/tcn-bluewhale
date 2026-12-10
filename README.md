<p align="center">
  <img src="docs/images/logo.png" width="96" alt="TCN BlueWhale 로고">
</p>

<h1 align="center">TCN BlueWhale</h1>

<p align="center">
  열차 통신망(TCN)의 TRDP 패킷을 직접 만들어 보내고, 받은 패킷을 규격 필드 단위로 해석하는 Windows 시험 도구
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/PySide6-Qt-41CD52?logo=qt&logoColor=white" alt="PySide6">
  <img src="https://img.shields.io/badge/Npcap-packet%20capture-1679A7" alt="Npcap">
  <img src="https://img.shields.io/badge/Built%20with-Claude%20Code-191919?logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/tests-35%20passing-0E8A5F" alt="tests">
</p>

> **포트폴리오용 쇼케이스 저장소입니다.**
> 이 도구는 재직 중인 철도차량 제조사의 업무용으로 개발했습니다. 소스코드와 고객사 장비 설정은 회사 자산이라 공개하지 않고, 이 저장소에는 기능, 구조, 개발 과정만 정리했습니다.

## 한눈에 보기

| | |
|---|---|
| **무엇을** | IEC 61375-2-3 TRDP(Train Real-time Data Protocol) PD/MD 패킷 송수신 · 분석 GUI |
| **왜** | Wireshark만으로는 패킷 바이트를 규격 필드로 바로 읽을 수 없어, 현장 시험 때마다 표준 문서를 손으로 대조해야 했음 |
| **어떻게** | Claude Code와 대화하며 현장 관찰 → 구현 → 자동 테스트·실측 검증 → exe 배포 루프를 반복 |
| **규모** | Python 약 25,000줄, 모듈 20여 개, 자동 테스트 35개 |
| **기간** | 2026.07 – 2026.09 (현재 저장소 기준) |
| **개발** | 2인 공동 개발 (팀 선임 TL · 본인 구현 주도), [역할 상세](#맡은-역할) |
| **사용처** | 해외 전동차 프로젝트의 열차 통신망 통합시험, 협력사 요청 시뮬레이터 제공 |

## 화면

두 가지 모드로 동작합니다. 모든 화면은 다크 모드이고, 실제 장비 대신 더미 패킷을 넣어 렌더링했습니다(IP, ComID, UUID, 차량명 모두 가상 값).

### Mode 1. 통신 송수신 · 데이터 분석

TRDP PD/MD 패킷을 직접 만들어 보내고, 들어오는 패킷을 송신원별로 모아 실시간으로 확인합니다.

![Mode 1 - 통신 송수신](docs/images/mode1_comm.png)

- **TX**: ComID, 목적지, 페이로드(`{count}`, `{bcc1}` 자리표시자)를 지정해 단발 또는 주기 전송
- **RX**: 송신원 IP·ComID별로 행을 나눠 길이와 수신 수를 표시하고, 행마다 캡처 시작/중지와 CSV 내보내기
- **데이터 분석**: 수신 페이로드에서 원하는 필드를 골라 시간축 그래프로 겹쳐 보기 (송신원·ComID별 시리즈)

![Mode 1 - 수신 데이터 그래프](docs/images/mode1_graph.png)

### Mode 2. ECSC-ECSP · 열차 구성정보 제어 & 모니터링

열차 편성 관리 장비(ECSP)에 제어 텔레그램을 보내고, 장비가 알려주는 열차 구성정보(TTDB)를 받아 편성도와 필드 단위로 보여줍니다.

| 제어 & 상태 모니터링 | 열차 구성정보 (Operational Directory) |
|---|---|
| ![Mode 2 - 제어](docs/images/mode2_ecsc_control.png) | ![Mode 2 - 편성도](docs/images/mode2_ecsc_topology.png) |

- **제어**: Leading Request / Inhibit / Sleep Mode를 토글해 Control Telegram(ComID 120)을 주기 전송
- **상태 모니터링**: ComID 100(TTDB 상태), 121(ECSP 상태)을 받아 trnDirState, etbLeadState 같은 값을 의미와 함께 색으로 표시
- **구성정보 조회**: ComID 102~110 요청을 보내고, 응답(103·109 등)으로 Consist와 차량 배치를 A End ~ B End 편성도로 그림 (Lead Car 표시 포함)
- **패킷 상세**: Packet Log의 행을 누르면 필드 트리와 Raw Hex가 나오고, 필드를 고르면 해당 바이트 구간이 강조됨

## 주요 기능

**송신 (TX)**
- TRDP PD/MD, UDP, NTP, TCP(Client/Server), UDP Raw 5가지 전송 방식을 한 화면에서 전환
- ComID, Sequence Counter, FCS(CRC32)까지 직접 지정하거나 자동 계산
- 비트 단위 페이로드 빌더: 드래그로 비트 범위 선택, 일괄 Set/Clear, 값 우클릭 메뉴
- `{count}`, `{bcc1}` 같은 자리표시자로 반복 전송 시 값을 자동 변경
- 송신 대상 여러 개를 CSV로 한꺼번에 불러와 여러 장비를 동시에 대신함
- UDP Raw: Source Port, DSCP, ECN, IPv4 Options 설정 (비정상 패킷 시험용)

**수신 (RX)**
- Npcap(wpcap.dll)으로 NIC 드라이버 수준 타임스탬프 캡처. Npcap이 없으면 raw socket으로 자동 전환
- 송신원별 실시간 수신 카운트, 패킷 상세 보기, 수신 데이터 그래프
- 캡처 이력을 밀리초 단위 타임스탬프와 함께 CSV로 내보내기

**ECSC-ECSP 모드 (열차 편성 관리 장비와 통신)**
- Lead / Inhibit / Sleep 제어 텔레그램을 실제 장비와 주고받음
- TTDB(ComID 100~141) 응답을 필드 단위로 디코드하고 열거형 값의 의미를 함께 표시
- 응답을 바탕으로 열차 편성(Consist)을 A End ~ B End 그림으로 시각화
- 필드를 클릭하면 Raw Hex에서 해당 바이트 구간이 강조됨

## 구조

```mermaid
flowchart LR
    subgraph UI["PySide6 UI"]
        MW["메인 윈도우<br/>TX · RX 패널"]
        PB["비트 단위<br/>페이로드 빌더"]
        EC["ECSC-ECSP 모드<br/>편성도 · 패킷 상세"]
    end
    subgraph TX["송신"]
        TR["TRDP 헤더<br/>ComID · SeqCnt · FCS"]
        MD["MD 패킷<br/>UUID 세션"]
        TCP["TCP<br/>Client · Server"]
        RAW["UDP Raw<br/>IPv4 · UDP 헤더 직접 생성"]
    end
    subgraph RX["수신"]
        NP["Npcap 캡처<br/>드라이버 타임스탬프"]
        SK["raw socket<br/>자동 대체"]
        DEC["TTDB 디코더<br/>ComID 100~141"]
    end
    CSV[("CSV<br/>송신 정의 · 수신 이력")]

    MW --> TR & TCP & RAW
    PB --> TR
    EC --> MD --> TR
    NP & SK --> DEC --> EC
    NP & SK --> MW
    CSV <--> MW
```

자세한 모듈 구성은 [docs/architecture.md](docs/architecture.md)에 있습니다.

## AI와 개발한 방식

기획서나 와이어프레임 없이, 현장에서 관찰한 내용을 그대로 Claude Code에 전달하며 개발했습니다.

```mermaid
flowchart LR
    A["① 현장 관찰을<br/>그대로 전달"] --> B["② Claude Code가<br/>IEC 61375와 대조해 구현"]
    B --> C["③ 자동 테스트 +<br/>실제 장비 응답으로 검증"]
    C --> D["④ exe로 빌드해<br/>현장 PC에 배포"]
    D --> E["⑤ 현장 재시험 결과"]
    E --> A
```

- 기능이 클 때는 **설계 문서(spec) → 구현 계획(plan) → 단계별 커밋** 순서로 진행했습니다. 예: Npcap 타임스탬프 전환, 비트 드래그 선택, 수신 빌더 그룹화.
- AI가 만든 디코더는 **실제 장비에서 캡처한 패킷을 테스트 데이터로** 삼아 검증했습니다. 문서만 보고 짠 코드는 실측과 어긋나는 경우가 있었기 때문입니다.

자세한 과정과 사례는 [docs/ai-workflow.md](docs/ai-workflow.md)에 있습니다.

## 기술적으로 어려웠던 점

**1. 수신 시각이 Wireshark와 맞지 않음**
Python에서 `recvfrom()` 직후 `time.time()`으로 시각을 찍으면, 패킷이 몰릴 때 스레드 스케줄링 지연만큼 실제 도착 시각과 어긋났습니다. Npcap 패킷 헤더의 드라이버 타임스탬프를 쓰도록 수신 경로를 바꾸고, Npcap이 없는 PC에서는 기존 방식으로 자동 전환하게 했습니다. CSV 내보내기도 초 단위에서 밀리초 단위로 바꿨습니다.

**2. 규격 문서와 실제 장비 구현의 차이**
문서만으로는 모호한 필드가 있었습니다. 실측 캡처와 대조해 응답 끝부분 필드를 빠뜨려 이후 값이 1바이트씩 밀리던 디코드 버그를 찾았고, 해당 캡처를 회귀 테스트 데이터로 고정했습니다. 장비가 규격의 일부 요청에 응답하지 않는 경우는 여러 경로로 실측해 "미구현"으로 결론 내리고 매뉴얼에 기록했습니다.

**3. 수신 상세 창이 버벅임**
패킷이 들어올 때마다 표 전체를 다시 그려, 짧은 주기의 PD 패킷이 몰리면 화면이 멈췄습니다. 표 갱신을 묶어서 처리하도록 바꿔 해결했습니다.

## 맡은 역할

팀 선임(TL)과 2인이 공동 개발했습니다. TL이 초기 틀과 방향을 잡고, 구현은 제가 더 많이 맡았습니다.

| | 팀 선임 (TL) | 전유경 |
|---|---|---|
| **기획 · 설계** | 초기 구조 설계, 기능 기획 | 세부 기능 설계 (spec · plan 문서) |
| **구현** | TCP · UDP Raw 송신 모드 이식 | 구현 대부분. ECSC-ECSP 모드 주도 (화면 개편, TTDB 디코드, 편성도), 수신 경로 Npcap 전환, 비트 단위 페이로드 빌더, 수신 빌더 그룹화, 다크 모드 |
| **검증 · 배포** | 코드와 결과 검토, 실제 장비 기준 검증 보완 | 자동 테스트, 현장 재시험, exe 빌드 · 배포, README와 매뉴얼 |

## 기술 스택

`Python 3.12` · `PySide6` · `psutil` · `ctypes + Npcap(wpcap.dll)` · `socket / struct` · `unittest` · `PyInstaller` · `Claude Code`
