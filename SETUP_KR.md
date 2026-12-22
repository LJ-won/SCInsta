# SCInsta iOS 공앱 광고차단 빌드 & 1주일 실사용 트러블슈팅 리포트 (Windows + iPhone)

이 포크 저장소(`LJ-won/SCInsta`)는 순정 인스타그램 iOS 앱(`v458.0.0` 기준)에 광고차단 트윅(`SCInsta v1.1.1`)을 주입하고, **실제 1주일 실사용(2026.12.14 ~ 12.22)** 과정에서 발생한 빌드·실행·7일 무선 자동갱신 이슈를 모두 해결해 반영한 커스텀 브랜치입니다.

---

## 적용된 커스텀 패치 요약
1. **TestFlight 베타 업데이트 팝업 영구 차단** (`src/Features/General/BlockTestFlightNag.x`)
   - 사이드로드 환경에서 뜨는 *"Instagram 베타를 업데이트하세요 (TestFlight)"* 강제 팝업(`TestFlightUpdateNudgeViewController`)을 `UIViewController` 프리젠트 시점에서 원천 차단
2. **최신 인스타 `SCInsta Settings` 설정창 복구** (`src/Features/General/SCSettingsMenuEntry.x`)
   - 프로필 우측 상단 **`☰`** 탭 시 `Instagram Settings` / `SCInsta Settings` 선택 시트 표시
3. **GitHub Actions CI 최적화 & 자동 확장 제거** (`.github/workflows/buildapp.yml`)
   - `macos-15-intel` + `ldid` 단독 설치 + `ipapatch.macos-amd64` + `Extensions / PlugIns / Watch` 자동 제거(`zip -d`)

---

## 1주일 실사용 트러블슈팅 리포트 (Problem → Cause → Fix)

### 1) GitHub Actions macOS 빌드 실패 (대기열·Homebrew 충돌·아키텍처 오류)
- **증상:**
  - `macos-latest`(`macos-26`) 러너 배정 대기열 15분 초과로 자동 취소, `macos-14`는 지원 종료(`not supported`).
  - `macos-15-intel` 전환 후 `brew install`이 기존 `/usr/local/bin/openssl` 심볼릭 링크 충돌로 exit code `1` 발생.
  - 패키징 직전 단계에서 `./ipapatch: Bad CPU type in executable` 오류 발생.
- **원인:** 워크플로우가 `ipapatch.macos-arm64`를 하드코딩하고 있었고, sideload 빌드에는 불필요한 `dpkg`/`make`까지 소스 컴파일하며 빌드 시간이 25분 이상 지연됨.
- **해결:**
  - `sudo rm -f /usr/local/bin/openssl || true` 선행 후 `ldid`만 설치하도록 경량화.
  - `ipapatch.macos-arm64` → **`ipapatch.macos-amd64`** 교체로 빌드 성공 확인.

### 2) 무료 Apple ID 설치 시 코드 서명 오류 (`0xe8008014`)
- **증상:** `InstagramExtensionLockScreenCamera.appex` 서명 검증 실패(`The executable contains an invalid signature`)로 설치 불가.
- **원인:** 무료 Apple ID로는 잠금화면 카메라 등 특수 권한이 필요한 App Extension을 서명할 수 없고 주간 App ID 10개 한도도 빠르게 소진됨.
- **해결:** `buildapp.yml` 패키징 단계에 `zip -d ... "Payload/*.app/Extensions/*" "Payload/*.app/PlugIns/*" "Payload/*.app/Watch/*"`를 추가해 빌드 산출물 자체에서 확장을 자동 제거.

### 3) 실사용 중 강제 팝업("Instagram 베타를 업데이트하세요") & `☰` 설정창 미작동
- **증상:**
  - 설치 다음 날부터 인스타 실행마다 TestFlight 베타 업데이트 전체 화면 팝업이 차단됨.
  - 최신 인스타 UI 변경으로 기존 길게 누르기 제스처로 `SCInsta Settings`가 열리지 않음.
  - Sideloadly의 `Sideload Spoofer` 옵션을 켜면 실행 직후 크래시(튕김) 발생.
- **원인:**
  - 사이드로드 영수증(`sandboxReceipt`) 환경에서 `v458.0.0`의 빌드 날짜(`FBBuildTime`)가 10일을 넘기면서 인스타 내부 `TestFlightUpdateNudgeViewController`가 강제 호출됨.
  - 이미 `ipapatch`가 적용된 IPA에 `Sideload Spoofer`를 중복 주입하면 런타임 후킹이 충돌함.
- **해결:**
  - `BlockTestFlightNag.x` 및 `SCSettingsMenuEntry.x` 패치를 `main`에 반영해 재빌드.
  - Sideloadly 설치 시 **`Sideload Spoofer` OFF** 유지로 크래시·베타 팝업·설정창 문제 동시 해결.

### 4) 7일 차 서명 만료 — `Sideloadly` 무선(`@Wi-Fi`) 자동 갱신 미작동 (3중 원인 해결)
- **증상:** 7일 경과 시점에 서명이 만료되어 인스타 실행 불가. PC의 `Sideloadly Daemon`에 앱은 등록되어 있으나 USB를 뽑으면 `Refresh Now`가 비활성화되고 `<no devices detected>` 상태가 지속됨.
- **원인 분석 (실측 진단):**
  1. 공유기 내부망 통신 및 아이폰 Wi-Fi 동기화 포트(`TCP 62078`) 직접 연결 테스트 결과 **`OPEN`** 확인 → 공유기 AP 격리 문제는 아님.
  2. Windows 방화벽에 `AppleMobileDeviceService.exe` 및 `Sideloadly`의 `Private` 인바운드 규칙 누락.
  3. **핵심 원인 A (`dnssd.dll` 누락):** 최신 Apple `iTunes64Setup.exe`에서 `Bonjour64.msi`가 제외되었고, 기존 게임 런처(Blizzard)가 설치한 축소판 Bonjour만 존재해 `C:\Windows\System32\dnssd.dll`이 아예 없는 상태였음.
  4. **핵심 원인 B (MAC 주소 불일치):** 정품 Apple `Bonjour64.msi` 설치 후 `dns-sd -B _apple-mobdev2._tcp`로 아이폰 mDNS 신호 수신에는 성공했으나, 아이폰 **`비공개 Wi-Fi 주소`(`고정`/`순환`)**가 가짜 랜덤 MAC을 송출해 PC Lockdown에 저장된 실제 하드웨어 MAC과 불일치 → `AppleMobileDeviceService`가 기기를 무시함.
- **해결:**
  1. Apple 공식 `Bonjour Print Services`에서 `Bonjour64.msi`를 추출·설치해 64비트/32비트 `dnssd.dll` 확보.
  2. Windows 방화벽 `Private` 프로필에 `AppleMobileDeviceService.exe`, `sideloadly.exe`, `sideloadlydaemon.exe`, `mDNSResponder.exe` 인바운드 허용.
  3. 아이폰 집 Wi-Fi(2.4G / 5G 모두) **`비공개 Wi-Fi 주소 → 끔(Off)`**으로 변경.
  4. **결과:** USB 연결 없이 **`@Wi-Fi` 기기 인식 및 `Refresh Now` 활성화** 확인, 96시간(4일) 주기 자동 갱신 정상화 완료!

---

## 빠른 세팅 체크리스트 (재설치 / 새 PC용)
1. **GitHub Actions 빌드:** 복호화 순정 Instagram `.ipa`를 임시 `temp` 릴리스에 업로드 → `Actions → Build and Package SCInsta` 실행 → 완성본 다운로드 후 `temp` 삭제
2. **Windows 필수 설치:**
   - 클래식 64비트 iTunes (`https://www.apple.com/itunes/download/win64`, Microsoft Store 버전 X)
   - Apple 정품 `Bonjour64.msi` (`https://support.apple.com/kb/DL999` → `C:\Windows\System32\dnssd.dll` 존재 확인)
   - Sideloadly (`https://sideloadly.io/`)
3. **무선 자동 갱신 필수 조건:**
   - iTunes: **`Wi-Fi를 통해 이 iPhone과 동기화`** 체크 후 `적용`
   - 아이폰: 집 와이파이(2.4G/5G 모두) **`비공개 Wi-Fi 주소 → 끔(Off)`**
   - Sideloadly: **`Sideload Spoofer` OFF**, `Start` 왼쪽 **`🔄` 자동 갱신 ON**, 트레이 우클릭 **`Automatically Launch on System Boot`** ON
