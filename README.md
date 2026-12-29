# noobcoderbkr

안녕하세요. 필요해서 직접 만들어 쓰는 윈도우 데스크톱 앱이나 라즈베리파이·ESP32 하드웨어 프로젝트를 주로 올립니다.

기능을 고칠 때는 직접 시간을 재거나 테스트로 확인하고, 다른 사람도 별도 환경 설정 없이 바로 켜볼 수 있게 실행 파일이나 STL까지 정리해 두는 편입니다.

## 공개 프로젝트

- **[RegionCompositor](https://github.com/noobcoderbkr/region-compositor)** — Stable Diffusion으로 게임 스프라이트를 만들 때 두 이미지에서 원하는 영역만 골라 합성하려고 만든 Windows 앱입니다. Flutter 화면에 Python/Pillow 엔진을 로컬로 붙였고, 4K 미리보기 캐싱으로 반복 처리 시간을 609.3ms에서 221.1ms로 줄였습니다(기존 픽셀 기준값 27개 유지).
- **[Extended Gallery](https://github.com/noobcoderbkr/Extended-Gallery)** — 여러 폴더에 흩어진 사진을 한꺼번에 슬라이드쇼로 보려고 만든 Windows 뷰어입니다. 폴더 25개(사진 10,000장) 스캔을 1.11s에서 0.11s로 줄였고, Python/Flutter 테스트와 단독 EXE 빌드를 묶어 두었습니다.
- **[ESP32 4-Key BLE Macro Pad](https://github.com/noobcoderbkr/esp32-4key-ble-macropad)** — DOIT ESP32와 Cherry MX 스위치 4개로 만든 블루투스 매크로 키패드입니다. Arduino/NimBLE 펌웨어와 서포트 없이 출력되는 3D 프린팅 케이스(`v4 → v14`) STL을 올려 두었습니다.
- **[pleos_GGWUNG_R (꿩알)](https://github.com/CHAEMUNJEONG/pleos_GGWUNG_R)** — 현대자동차그룹 차량용 앱 공모전 시제품에 같이 참여했습니다(주행 점수 · 탐험 스탬프 · 주간 리그).

## 비공개로 작업 중인 것들

- **HD Black Box** — Raspberry Pi 4 전후방 카메라 블랙박스. Docker 백엔드, Mosquitto MQTT(기기별 ACL), 카카오맵 연동 웹 대시보드를 구성했고, 기본 삭제 비밀번호 제거와 MQTT 기본 비공개 설정까지 정리해 두었습니다.
- **Project Box Monitor** — Raspberry Pi 4의 480×320 터치 LCD와 브라우저에서 보는 개인 대시보드. PC 리소스·날씨·F1 일정 등을 Cloudflare Workers와 Access 보호 읽기 전용 게이트웨이로 받아옵니다.

## 주로 쓰는 것들

- **앱**: Flutter, Dart, Windows 패키징
- **백엔드 / 처리**: Python, Pillow, Node.js, Cloudflare Workers
- **하드웨어 / 인프라**: ESP32(NimBLE), Arduino C++, Raspberry Pi 4, Docker, MQTT, FDM 3D 프린팅(STL), GitHub Actions
- **웹**: JavaScript, HTML/CSS, Kakao Maps
