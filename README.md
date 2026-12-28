# noobcoderbkr

**문제를 측정하고, 회귀 기준을 지키며, 바로 실행되는 결과물로 배포하는 개발자입니다.**

Flutter(Dart) + Python 데스크톱 앱, Raspberry Pi 기반 IoT/임베디드 시스템, Cloudflare Workers 모니터링 대시보드를 만듭니다.

[![GitHub](https://img.shields.io/badge/GitHub-noobcoderbkr-181717?style=flat-square&logo=github)](https://github.com/noobcoderbkr)
[![Public Project](https://img.shields.io/badge/Latest_Release-RegionCompositor_v0.2.2-0969DA?style=flat-square)](https://github.com/noobcoderbkr/region-compositor/releases/latest)

---

## Engineering Principles

- **Measure First**: 추측 대신 벤치마크로 병목을 확인하고 수치로 개선 효과를 검증합니다.
- **Regression Safety**: 최적화·리팩토링 전후에 픽셀 기준값, 단위/통합 테스트, CI 워크플로우로 동일 동작을 보장합니다.
- **Shippable Packaging**: 별도 환경 구성 없이 실행 가능한 단독 EXE / 설치 파일과 `SHA256SUMS.txt` 체크섬을 함께 배포합니다.
- **Security by Default**: 기본 비밀번호 제거, default-deny MQTT 제어, 읽기 전용 게이트웨이 등 운영 경계를 먼저 설계합니다.

---

## Selected Projects

### 1. [RegionCompositor](https://github.com/noobcoderbkr/region-compositor) `Public`
> **Stable Diffusion 게임 스프라이트 제작용으로 설계된 Flutter Windows 이미지 영역 합성 앱** · `Flutter` `Dart` `Python` `Pillow` `GitHub Actions`

- **아키텍처**: Flutter UI와 로컬 headless Python/Pillow 워커를 분리해 서버·AI 모델·API 키 없이 100% 로컬에서 처리
- **성능 최적화**: 128 MiB 디코딩 픽셀 캐시, 경량 무손실 미리보기 PNG 압축, 불필요한 베이스 이미지 복사 제거로 **4K(3840×2160) 반복 미리보기 처리 시간 609.3 ms → 221.1 ms (약 2.76× 단축)**
- **정합성 검증**: **27개 픽셀 회귀 기준값** 유지, 원본 해상도 PNG 저장 시 캐시 우회(직접 원본 로드), 미리보기 11프레임 픽셀 동일성 확인
- **배포/품질**: 단일 Setup EXE + 휴대용 ZIP + `SHA256SUMS.txt`, 한/영 UI 실시간 전환, GitHub Actions Windows CI

### 2. [Extended Gallery](https://github.com/noobcoderbkr/Extended-Gallery) `Public`
> **대량 다중 폴더 Windows 사진 슬라이드쇼 뷰어** · `Flutter` `Python` `Pillow` `Windows`

- **성능 최적화**: 디렉터리 엔트리 재사용(심볼릭 링크·Windows reparse point는 개별 해석 유지)으로 **25폴더 / 사진 10,000장 + 기타 2,000파일 스캔 시간 1.1115 s → 0.1143 s (약 9.7× 단축)**
- **검증**: Python 테스트 **59개**, Flutter 테스트 **25개**, 정적 분석 및 Python 미설치 단독 EXE 스모크 테스트 자동화
- **배포**: Python 환경 없이 실행되는 Windows x64 단독 EXE, 한/영 언어 전환

### 3. [ESP32 4-Key BLE Macro Pad](https://github.com/noobcoderbkr/esp32-4key-ble-macropad) `Public`
> **DOIT ESP32 + Cherry MX 4키 블루투스 매크로 키패드** · `ESP32` `NimBLE` `C++` `Arduino` `3D Printing (STL)`

- **기구 설계 반복 개선**: 핀 상향(Pins-UP) 실장, USB-C 라운드 컷아웃(`R2.0 mm`), 타이바 보강 U-포크 클램프, 핀/듀폰 여유 `0.83 mm`, 상판 배선 여유 `10.9 mm` (`v4 → v10` 서포트 불필요 watertight STL 3종)
- **펌웨어**: `NimBLE` 기반 `ESP_PWR_LVL_P9`, 12 ms 디바운스, 150 ms 재연결 유예, 연결 해제 시 상태 초기화, `GPIO 12` 스트래핑 핀 가이드

### 4. HD Black Box `Private`
> **Raspberry Pi 4 전후방 블랙박스 · 백엔드 · 관제 시스템** · `Raspberry Pi` `Python` `Docker` `MQTT` `Kakao Maps`

- **구성**: Pi 4 듀얼 카메라(IMX219/OV5647)·GPS·ADXL345 충격 감지·부저 → Docker 백엔드(원본 저장·재생 변환·영상-지도 동기화 API) → Mosquitto MQTT 기기별 ACL 중계
- **보안/CI**: 알려진 기본 삭제 비밀번호 제거 및 서버 측 인증 유지, MQTT 공개 제어 기본값 `0`(default-deny) 전환, Compose 검증 CI 구성

### 5. Project Box Monitor `Private`
> **Raspberry Pi 터치 LCD · 웹 통합 모니터링 대시보드** · `Cloudflare Workers` `JavaScript` `Raspberry Pi`

- **아키텍처**: 로그인 브라우저/LCD → Cloudflare Worker → Access로 보호된 Tunnel → 로컬 읽기 전용 게이트웨이
- **설계**: 데이터 특성별 폴링 주기 분리(PC 리소스 1s / 할당량 1m / 날씨 15m / F1 일정·순위 30m)로 UI 반응성(200ms)과 API 부하를 분리

---

## Team Collaboration

- **[pleos_GGWUNG_R (꿩알)](https://github.com/CHAEMUNJEONG/pleos_GGWUNG_R)** `Public` — 현대자동차그룹 차량용 앱 개발 공모전 시제품 협업 (주행 점수 · 탐험 스탬프 · 주간 리그)

---

## Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Desktop / Mobile** | Flutter, Dart, Windows x64 Packaging, Inno/Single-EXE |
| **Backend / Processing** | Python, Pillow, Node.js, Cloudflare Workers |
| **IoT / Hardware** | ESP32 (NimBLE), Arduino C++, Raspberry Pi 4, Docker, MQTT, FDM 3D CAD (STL) |
| **Frontend / Maps** | JavaScript, HTML/CSS, Kakao Maps |
