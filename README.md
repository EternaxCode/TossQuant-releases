# TossQuant 릴리스

토스증권 Open API로 한국 주식을 거래하는 이항트리 브래킷 자동매매 앱 **TossQuant**의 설치 파일과 업데이트가 올라오는 곳입니다.
소스 코드는 비공개 저장소에 있습니다.

## 설치 (Apple Silicon Mac, macOS 12 이상)

1. [최신 릴리스](https://github.com/EternaxCode/TossQuant-releases/releases/latest)에서 `TossQuant_x.y.z_aarch64.dmg`를 받습니다.
2. 열어서 TossQuant를 응용 프로그램 폴더로 옮깁니다.
3. 서명되지 않은 앱이라 처음 한 번은 Finder에서 **우클릭 → 열기**를 해야 합니다.
4. 앱이 처음 뜨면 **API 키** 창이 나옵니다. 토스증권 Open API의 Client ID와 Secret을 넣으면 자동으로 시작합니다.

키는 이 컴퓨터의 앱 데이터 폴더(`~/Library/Application Support/com.eternaxcode.tossquant/.env`)에만 저장됩니다.
권한은 본인만 읽기 가능입니다.

## 업데이트

앱이 켜질 때와 6시간마다 이 저장소의 `latest.json`을 확인합니다. 새 버전이 있으면 설치할지 묻습니다.
메뉴 **TossQuant → 업데이트 확인…**으로 바로 확인할 수도 있습니다.
업데이트 파일은 앱에 들어 있는 공개키로 서명을 검증한 뒤에만 설치됩니다.

## 주의

- 기본은 **모의투자**입니다. 실전 주문은 설정·플래그·환경변수 3중 잠금을 모두 풀어야 나갑니다.
  여기에 더해 확률 보정 점수가 기저율보다 나을 때만 신규 진입합니다.
- 이 앱은 도구이며 투자 조언이 아닙니다. 기본 전략은 일봉 실데이터 백테스트에서 수익을 내지 못했습니다.
