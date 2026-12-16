<p align="center">
  <img src="docs/icon.png" width="128" alt="MyWidget icon">
</p>

<h1 align="center">MyWidget</h1>

<p align="center">주간 날씨와 주식·지수 차트를 보여주고 트레이에서 설정하는 바탕화면 위젯</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><a href="README.md">English</a> | <b>한국어</b></p>

바탕화면에 반투명 카드 두 개가 뜹니다. 날씨 카드는 내 위치의 현재 날씨와 7일 예보를 보여주고, 카드 색이 하늘(맑음·흐림·비·눈·밤)을 따라 바뀝니다. 증시 카드는 코스피·코스닥·나스닥과 직접 추가한 종목의 차트를 보여줍니다. 모든 설정은 트레이 아이콘 우클릭 메뉴에서 합니다.

## 다운로드

최신 설치 파일은 [Releases](https://github.com/mrkim0118/MyWiget_Release/releases/latest) 페이지에서 받습니다:

- `MyWidget-Setup-<version>.exe`: 설치 파일 (현재 사용자용으로 설치, 시작 메뉴와 바탕화면 아이콘 생성)

## 주요 기능

- **주간 날씨**: 현재 기온, 체감 온도, 습도, 바람, 온도 범위 막대와 강수 확률이 있는 7일 예보
- **하늘색 카드**: 날씨 카드 배경이 지금 날씨와 낮·밤에 따라 바뀜
- **지역**: 기본은 현재 위치(Windows 위치 서비스, 안 되면 IP 기반), 원하는 지역 검색 가능
- **주식 차트**: 종목마다 현재가, 전일 대비 등락, 영역 차트 (상승 빨강, 하락 파랑), 마우스를 올리면 그 시점 값 표시
- **차트 단위**: 분봉·일봉·주봉·월봉
- **내 종목**: 국내·해외 주식과 지수를 검색해 추가하거나 삭제
- **트레이 메뉴**: 위젯별 표시/숨김, 항상 위, 투명도, 갱신 주기, 위치 초기화, 업데이트 확인, 종료
- **위젯 우클릭 메뉴**: 날씨 카드를 우클릭하면 지역 설정, 증시 카드를 우클릭하면 차트 단위와 종목 설정
- **업데이트 확인**: 실행할 때 최신 릴리스를 확인하고, 새 버전이 있으면 받아서 설치할지 묻습니다
- **위젯 두 개 분리**: 각각 원하는 곳으로 끌어 놓으면 위치를 기억

## 요구 사항

- Windows 10/11 (WebView2, Windows 11에는 기본 포함)
- 정확한 현재 위치를 원하면 Windows 위치 서비스 켜기 (선택)

## 사용법

설치 파일을 실행한 뒤, 바탕화면이나 시작 메뉴에서 MyWidget을 실행합니다. 위젯은 화면 오른쪽 위에 나타납니다.

### 조작

| 동작 | 결과 |
|---|---|
| 위젯 왼쪽 드래그 | 해당 위젯 이동 (위치 저장) |
| 차트에 마우스 올리기 | 그 시점의 날짜와 값 표시 |
| 날씨 위젯 우클릭 | 지역, 새로고침, 투명도, 숨기기 |
| 증시 위젯 우클릭 | 차트 단위, 종목 추가·삭제, 새로고침, 투명도, 숨기기 |
| 트레이 아이콘 우클릭 | 전체 설정, 업데이트 확인, 종료 |

### 트레이 메뉴

| 항목 | 내용 |
|---|---|
| 날씨/증시 위젯 보기 | 위젯별 표시·숨김 |
| 날씨 지역 | 현재 위치 (자동) 또는 지역 검색… |
| 차트 단위 | 분봉 / 일봉 / 주봉 / 월봉 |
| 종목 | 종목 추가…(검색) / 종목 삭제 |
| 항상 위, 투명도, 갱신 주기 | 창 옵션 |
| 지금 새로고침, 위치 초기화, 업데이트 확인, 종료 | 동작 |

## 데이터와 설정

| Data | Location |
|---|---|
| 설정 (종목, 지역, 옵션) | `%APPDATA%\com.manggdy.mywidget\settings.json` |
| 위젯 위치 | `%APPDATA%\com.manggdy.mywidget\.window-state.json` |

폴더를 지우면 모두 기본값으로 돌아갑니다.

## 제한 사항

- 주식 데이터는 네이버 증권의 비공식 API를 사용하므로 예고 없이 바뀔 수 있습니다.
- 해외 종목(나스닥 등)은 분봉이 없어 분봉 모드에서 "데이터가 없는 종목"으로 표시됩니다.
- 분봉은 가장 최근 거래일 하루치만 보여줍니다.
- Windows 위치 서비스가 꺼져 있으면 IP 기반(ipwho.is)으로 위치를 찾아 수십 km 틀릴 수 있습니다. 지역 이름을 얻기 위해 좌표를 bigdatacloud.net에 보냅니다.


## 사용한 라이브러리

- [Tauri](https://tauri.app/), [tauri-plugin-window-state](https://github.com/tauri-apps/plugins-workspace)
- [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/)
- [ureq](https://github.com/algesten/ureq)
- 데이터: [Open-Meteo](https://open-meteo.com/), 네이버 증권, [OpenStreetMap Nominatim](https://nominatim.org/), [BigDataCloud](https://www.bigdatacloud.com/), [ipwho.is](https://ipwho.is/)
