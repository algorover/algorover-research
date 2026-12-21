<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./readme-assets/algorover-logo-white.png">
  <source media="(prefers-color-scheme: light)" srcset="./readme-assets/algorover-logo-black.png">
  <img src="./readme-assets/algorover-logo-black.png" alt="AlgoRover Research" width="320">
</picture>

# AlgoRover Research — 전략 리서치 MCP 서버

[English](README.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

[![Latest release](https://img.shields.io/github/v/release/algorover/algorover-research)](https://github.com/algorover/algorover-research/releases/latest)

**AlgoRover Research는 Codex에서 공개된 트레이딩 전략을 찾고 과거 데이터로 백테스트를 실행할 수 있는 클라우드 MCP 서비스입니다. 코드를 작성하거나 거래소나 브로커 API 키를 제공할 필요 없이 전략 프리셋을 선택해 시작할 수 있습니다.**

공개된 트레이딩 전략을 검색하고 MCP 대화형 카드에서 전략 버전, 벤치마크 근거, 실행 가능한 프리셋, 시장과 기간을 확인한 뒤, Binance, OKX, Alpaca에서 지원되는 프리셋으로 최근 30일, 90일 또는 365일 과거 데이터 백테스트를 준비하세요. 실행 전에 설정을 검토하고, 완료 후 지표, 거래 내역, 리서치 보고서를 확인할 수 있습니다.

백테스트는 AlgoRover 클라우드에서 실행됩니다. 플러그인을 사용하기 위해 로컬 Runtime, Python, Docker 또는 AlgoRover 메인 앱을 설치하거나 거래소나 브로커 계정을 연결할 필요가 없습니다.

[Research 웹사이트](https://research.algorover.ai/app/strategies?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko) · [웹사이트](https://www.algorover.ai/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko) · [AlgoRover Live](https://github.com/algorover/algorover-hub) · [도움말](https://www.algorover.ai/en/help/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko)

[주요 기능](#주요-기능) · [빠른 시작](#빠른-시작) · [지원 범위](#사용-환경-및-지원-범위) · [사용 흐름](#사용-흐름) · [데이터와 권한](#계정-데이터-및-권한) · [자주 묻는 질문](#자주-묻는-질문) · [라이선스 범위](#배포-및-라이선스-범위)

## 빠른 시작

### Codex의 도움으로 설치하기

다음 요청을 Codex에 보내세요. 브라우저가 열리면 직접 로그인하고 요청된 권한을 확인한 뒤 승인하세요.

```text
플러그인 마켓플레이스 https://github.com/algorover/algorover-research 를 추가하고 algorover-research-github에서 algorover-research-cloud를 설치해 주세요. 브라우저에서 Research 로그인과 권한 승인을 완료하도록 도와주세요. 설치가 끝나면 플러그인을 활성화하는 방법과 전략 목록을 열기 위해 보낼 첫 메시지를 알려주세요.
```

### 명령어로 설치하기

플러그인을 지원하는 Codex 클라이언트에서 다음 명령어를 순서대로 실행하세요.

```bash
codex plugin marketplace add algorover/algorover-research
codex plugin add algorover-research-cloud@algorover-research-github
codex mcp login algorover-research
```

마지막 명령어는 브라우저에서 권한 승인 페이지를 엽니다. AlgoRover 계정으로 로그인하고 요청된 권한을 확인한 뒤 접근을 허용하세요.

### 첫 대화 시작하기

설치 후 새 Codex 대화를 열어 플러그인을 불러오세요. 클라이언트에 플러그인 다시 불러오기 기능이 있다면 해당 기능을 사용해도 됩니다. 새 대화에서 `@AlgoRover Research`를 선택하고 다음 메시지를 보내세요.

```text
AlgoRover Research를 시작하고 싶어요. 전략 목록을 열고 첫 과거 데이터 백테스트를 준비하도록 도와주세요.
```

대화형 카드에서 전략을 선택하고 상세 정보와 사용 가능한 프리셋을 확인한 뒤 백테스트 설정을 검토하세요. Research 도구가 보이지 않으면 플러그인 연결을 확인하세요.

이 메시지는 전략 목록을 열며 백테스트를 시작하지 않습니다. 전략 버전, 프리셋, 시장과 기간을 검토하고 미리보기 설정을 승인한 뒤 작업을 시작하세요.

아래 이미지는 Codex에서 반환된 MCP 전략 목록 카드입니다.

![AlgoRover Research MCP 전략 목록 카드](./readme-assets/research-strategy-catalog.png)

[최신 플러그인 다운로드](https://github.com/algorover/algorover-research/releases/latest). 직접 다운로드하는 경우 같은 릴리스에 첨부된 `SHA256SUMS`로 ZIP 파일의 체크섬을 확인하세요.

## 주요 기능

- 공개된 트레이딩 전략을 검색하고 버전, 전략 패키지 라이선스, 실행 가능한 프리셋을 확인합니다.
- 지원되는 시장과 프리셋으로 최근 30일, 90일 또는 365일 백테스트를 준비하고, 실행 전에 설정을 검토합니다.
- 백테스트를 실행하고 진행 상태를 확인하며, 아직 끝나지 않은 작업을 취소합니다.
- 성과 지표, 거래 내역, 작업 이력을 확인하고 리서치 보고서를 다운로드합니다. 필요한 경우 공개된 전략 패키지의 다운로드 링크를 요청할 수 있습니다.
- 특정 백테스트 결과 또는 전체 Research 데이터 삭제를 요청합니다. 삭제에는 별도 승인이 필요합니다.

사용 가능한 전략, 시장, 프리셋과 지표는 서비스의 응답을 따릅니다. 프리셋 준비가 필요한 전략은 해당 단계를 먼저 진행합니다. 준비에 실패하면 플러그인이 서비스에서 반환한 이유를 표시합니다.

## 작동 방식

| 구성 요소 | 역할 |
| --- | --- |
| Codex | 리서치 질문을 전달하고 도구 응답 확인 |
| Research 클라우드 플러그인 | 지원되는 요청을 호스팅된 MCP 서비스에 연결 |
| 호스팅된 Research 서비스 | 전략 검색, 설정 준비, 과거 데이터 백테스트 실행 |
| MCP 대화형 카드와 Research 웹사이트 | 전략 카드 탐색, 설정과 작업 상태 확인, 결과 검토, 보고서 다운로드 |

MCP 주소는 `https://research.algorover.ai/mcp`입니다. 리서치 작업과 결과는 로그인한 계정에 연결됩니다. 다운로드한 보고서는 사용자가 선택한 위치에 저장됩니다.

## 사용 환경 및 지원 범위

| 항목 | 지원 범위 |
| --- | --- |
| 저장소에서 제공하는 클라이언트 플러그인 | 플러그인을 지원하는 Codex |
| 연결 | 호스팅된 Research MCP 서비스에 접근할 수 있는 인터넷 연결 |
| 인터페이스 언어 | 영어, 중국어 간체 |
| 백테스트 거래소/브로커 | BINANCE, OKX, ALPACA. 선택한 전략과 실행 가능한 프리셋에 따라 달라짐 |
| 기간 | 최근 30일, 90일 또는 365일 |
| 개인 백테스트와 보고서 | AlgoRover 로그인 및 Research OAuth 승인 |

전략 목록에는 클라우드 백테스트에서 아직 지원하지 않는 거래 장소가 표시될 수 있습니다. 선택한 전략이 반환하는 실행 가능한 프리셋과 시장을 확인하세요. 목록에 거래 장소 필터가 보인다고 해서 해당 거래 장소에서 백테스트를 실행할 수 있는 것은 아닙니다.

로컬 Runtime, Python, Docker, 거래소나 브로커 계정과 거래소 API 키는 필요하지 않습니다. 다른 AI 클라이언트는 각각 지원되는 MCP 연결과 권한 승인 설정이 필요합니다. 이 저장소는 Codex 플러그인을 제공합니다.

## 사용 흐름

| 단계 | 작업 | 확인할 내용 |
| --- | --- | --- |
| 탐색 | MCP 카드로 공개된 전략 목록 검색 | 전략 규칙, 버전, 벤치마크 근거와 실행 가능한 프리셋 |
| 준비 | 전략 상세 카드에서 실행 가능한 프리셋과 기간 선택 | 전략 버전, 거래 장소, 시장, 매개변수, 백테스트 시작일과 종료일 |
| 승인 | 카드에서 백테스트 미리보기 검토 | 작업 생성 전 정확한 입력값 |
| 실행 | 승인한 과거 데이터 테스트 시작 | 작업 ID, 상태, 서비스 오류 |
| 검토 | 지표, 거래 내역, 보고서 확인 | 보고서에 표시된 비용, 가정, 한계와 데이터 출처 |

### 1. 전략 찾기

```text
EMA 눌림목 전략을 찾고 공개된 버전, 지원 시장과 실행 가능한 프리셋을 보여주세요.
```

### 2. 백테스트 준비하기

```text
사용 가능한 ETH 프리셋을 선택해 최근 90일 백테스트를 준비해 주세요. 실행 전에 전략 버전, 프리셋, 시장, 매개변수, 시작일과 종료일을 보여주세요.
```

아래 이미지는 프리셋과 기간 선택 기능을 포함한 MCP 전략 상세 카드입니다.

![AlgoRover Research MCP 전략 상세 카드와 백테스트 설정](./readme-assets/research-backtest-configuration.png)

카드에는 설정과 시장 데이터, 목록 근거, 패키지 및 라이선스 섹션이 있으며, My strategies에서 잔액·레버리지·수수료를 조정하는 링크도 제공됩니다.

### 3. 실행하고 검토하기

```text
방금 확인한 설정으로 백테스트를 시작해 주세요. 완료되면 지표, 거래 내역, 보고서에 나온 비용과 가정을 보여주고 보고서 다운로드 링크를 알려주세요.
```

결과를 검토할 때는 전략 버전, 시장, 프리셋, 기간과 보고서의 비용 가정을 함께 확인하세요. 과거 백테스트 결과는 미래 수익을 보장하지 않습니다.

## 계정, 데이터 및 권한

전략 검색과 백테스트 설정 미리보기는 로그인 없이 이용할 수 있습니다. 백테스트 실행, 개인 작업 조회와 개인 보고서 다운로드에는 로그인과 권한 승인이 필요합니다.

- `research:read`: 로그인한 계정의 작업, 결과와 보고서 읽기.
- `research:run`: 로그인한 계정의 백테스트 작업 시작 및 취소.
- `research:delete`: Research 데이터 삭제. 빠른 설치 명령어에는 이 추가 권한이 포함되지 않습니다.

플러그인은 작업에 필요한 전략 참조, 시장, 프리셋과 기간을 AlgoRover Research 서비스에 전송합니다. 작업과 결과는 로그인한 계정에 귀속되며, 다른 대화에서도 조회할 수 있습니다. 개인 데이터 접근에는 계정 권한이 적용됩니다.

특정 결과 삭제를 요청하거나 전체 Research 데이터 삭제를 명시적으로 요청할 수 있습니다. 클라이언트에서 추가 삭제 권한을 승인하거나 Research 웹사이트에서 데이터를 관리하세요. Research 데이터 삭제와 로그인에 사용하는 AlgoRover 계정 삭제는 별개의 작업입니다.

로그인과 권한 승인은 브라우저에서 완료하세요. 대화에 비밀번호, 접근 토큰 또는 거래소·브로커 API 키를 공유하지 마세요.

## 자주 묻는 질문

### AlgoRover Research는 무료인가요?

AlgoRover Research는 무료로 사용할 수 있습니다. 유료 구독이나 체험 만료가 없습니다. 개인 백테스트 실행에는 AlgoRover 계정이 필요하며, 사용 중인 AI 도구나 모델 제공자의 요금은 별도입니다. 무료 사용에도 서비스 한도가 적용되며, 전략 패키지 다운로드 한도는 백테스트 사용량과 별도로 계산됩니다. [가격 및 서비스 한도](https://www.algorover.ai/en/pricing/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko)를 참고하세요.

### 어떤 거래소와 브로커, 백테스트 기간을 지원하나요?

클라우드 백테스트는 현재 Binance, OKX, Alpaca를 지원하며, 최근 30일, 90일 또는 365일 데이터를 사용합니다. 거래 장소, 종목, 주기, 프리셋은 선택한 전략에서 사용 가능해야 합니다. 목록에 거래 장소 라벨이 보인다고 해서 해당 거래 장소의 클라우드 백테스트가 보장되는 것은 아닙니다.

### 백테스트는 어디서 실행되나요?

호스팅된 AlgoRover Research 서비스에서 실행됩니다. MCP 주소는 `https://research.algorover.ai/mcp`이며 로컬 Runtime은 필요하지 않습니다.

### Claude, Cursor 등 다른 MCP 클라이언트에서도 사용할 수 있나요?

이 저장소는 Codex 클라우드 플러그인과 설치 패키지를 배포합니다. 다른 MCP 클라이언트는 호환되는 원격 MCP 연결, Research OAuth 승인, 각자의 연결 설정이 필요합니다. MCP 프로토콜을 지원한다고 해서 로그인, 도구, 대화형 카드가 반드시 작동하는 것은 아니므로, 사용 전에 해당 클라이언트의 공식 안내를 확인하세요.

### 거래소나 브로커 API 키가 필요한가요?

Research는 공개된 과거 시장 데이터를 사용하므로 거래소나 브로커 API 키가 필요하지 않습니다. 백테스트 실행에는 AlgoRover 계정이 필요합니다.

### Research로 거래할 수 있나요?

Research는 과거 데이터로 백테스트를 실행합니다. 거래소 모의 거래와 실거래 실행은 [AlgoRover Live](https://github.com/algorover/algorover-hub)를 참고하세요.

### 플러그인을 어떻게 업데이트하나요?

```bash
codex plugin marketplace upgrade algorover-research-github
codex plugin add algorover-research-cloud@algorover-research-github
```

설치된 버전은 Codex 플러그인 상세 정보에서 확인하세요. Research 카드는 설치된 플러그인 버전을 자동으로 감지할 수 없습니다. 업데이트 후 카드를 다시 여세요.

## 연결 문제

`OAuth authorization required`, `reauthenticationRequired` 또는 `notLoggedIn`이 표시되면 클라이언트에서 Research를 다시 연결하거나 로그인 명령어를 다시 실행하세요. 브라우저 로그인을 마치고 요청된 권한을 승인한 뒤, 클라이언트가 연결을 확인하면 다시 시도하세요. Google 계정 확인만으로 Research 로그인이나 플러그인 연결이 완료되지는 않습니다.

콜백 시간이 초과되면 새로 권한 승인을 시작하세요. 연결된 클라이언트가 도구를 불러오기 위해 새 대화를 요구할 때만 새 대화를 시작하세요. 서비스에 연결할 수 없다면 네트워크와 클라이언트의 MCP 연결 상태를 확인하세요.

전체 Research 데이터 삭제가 끝나면 같은 AlgoRover 계정으로 다시 로그인하고 권한을 승인해 새 리서치를 시작할 수 있습니다. 삭제된 작업, 결과와 보고서는 사용할 수 없습니다. 삭제 처리 중에는 접근과 권한 승인이 일시 중지됩니다.

지원 요청 시 오류 메시지와 요청 ID를 포함하고, 비밀번호와 토큰은 제외하세요.

## 릴리스

[최신 버전과 설치 패키지](https://github.com/algorover/algorover-research/releases/latest) · [릴리스 이력](https://github.com/algorover/algorover-research/releases)

## 배포 및 라이선스 범위

이 저장소는 Codex 플러그인, 설정, 스킬과 설치 패키지를 제공합니다. Research 호스팅 서비스와 백테스트 엔진은 AlgoRover 서버에서 실행됩니다.

공개된 전략 패키지에는 각각의 라이선스가 적용될 수 있습니다. 사용, 수정 또는 재배포 전에 선택한 패키지의 라이선스를 확인하세요. 호스팅된 서비스 이용에는 [이용약관](https://www.algorover.ai/terms/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko)이 적용되며, 데이터 처리 방식은 [개인정보 처리방침](https://www.algorover.ai/privacy/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko)에 설명되어 있습니다.

## 배포사 및 지원

배포사: Rivendell Holdings Investment Limited.

[도움말 및 지원](https://www.algorover.ai/en/help/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko) · [문제 신고](https://github.com/algorover/algorover-research/issues) · [개인정보 처리방침](https://www.algorover.ai/privacy/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko) · [이용약관](https://www.algorover.ai/terms/?utm_source=github&utm_medium=referral&utm_campaign=algorover-research&utm_content=readme_ko)
