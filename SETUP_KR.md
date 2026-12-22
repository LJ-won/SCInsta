# SCInsta iOS 공앱 광고차단 빌드 & 무선 자동갱신 완벽 가이드 (Windows + iPhone)

이 포크 저장소(`LJ-won/SCInsta`)는 순정 인스타그램 iOS 앱에 광고차단 트윅(`SCInsta`)을 주입하고, 최신 인스타 버전에서도 안정적으로 동작하도록 아래 패치가 반영되어 있습니다.

## 적용된 커스텀 패치
1. **TestFlight 베타 업데이트 팝업 영구 차단** (`src/Features/General/BlockTestFlightNag.x`)
   - 사이드로드 환경에서 뜨는 *"Instagram 베타를 업데이트하세요 (TestFlight)"* 강제 팝업(`TestFlightUpdateNudgeViewController`)을 실행 시점에서 원천 차단합니다.
2. **최신 인스타 `SCInsta Settings` 설정창 복구** (`src/Features/General/SCSettingsMenuEntry.x`)
   - 프로필 우측 상단 **`☰`** 버튼을 누르면 `Instagram Settings` / `SCInsta Settings` 선택 메뉴가 표시됩니다.
3. **GitHub Actions CI 안정화 & 자동 최적화** (`.github/workflows/buildapp.yml`)
   - `macos-15-intel` 러너 + `ipapatch.macos-amd64` + 불필요한 패키지 제거(`ldid`만 설치)
   - 무료 Apple ID 서명 오류(`0xe8008014`) 방지를 위해 `Extensions / PlugIns / Watch` 자동 제거 포함

---

## 1. GitHub Actions로 광고제거 공앱 `.ipa` 빌드하기 (맥 불필요)
1. 깨끗한 복호화 순정 Instagram `.ipa`를 준비합니다 (`cryptid = 0`).
2. 이 저장소의 **Releases → Create a new release**에서 임시 태그(`temp`)를 만들고 `.ipa`를 첨부해 발행합니다.
3. 발행된 `.ipa` 파일의 직접 다운로드 URL을 복사합니다.
4. **Actions → `Build and Package SCInsta` → `Run workflow`**에 URL을 넣고 실행합니다 (`Upload Artifact` 체크).
5. 완료 후 **Artifacts** (또는 Draft Release)에서 `SCInsta_sideloaded_v*.ipa`를 다운로드합니다.
6. 완료 후 임시 `temp` 릴리스와 태그는 삭제합니다.

---

## 2. Windows `Sideloadly` 설치 & 7일 무선(`@Wi-Fi`) 자동 갱신 세팅
무료 Apple ID는 7일마다 재서명이 필요하지만, `Sideloadly` 무선 자동 갱신을 한 번만 정확히 세팅하면 **USB 연결 없이 4일(96시간)마다 백그라운드로 자동 갱신**됩니다.

### 필수 설치 프로그램 (Windows PC)
1. **클래식 64비트 iTunes** (Microsoft Store 버전 X — Apple 공식 웹 설치본: `https://www.apple.com/itunes/download/win64`)
2. **Apple 정품 Bonjour (`Bonjour64.msi`)** — ⚠️ *최신 `iTunes64Setup.exe`에는 `Bonjour64.msi`가 빠져 있거나, 게임 런처(Blizzard 등)가 깔아둔 축소판 Bonjour 때문에 `C:\Windows\System32\dnssd.dll`이 누락되는 경우가 매우 흔합니다!*
   - Apple 공식 `Bonjour Print Services for Windows` (`https://support.apple.com/kb/DL999`)에서 `Bonjour64.msi`를 설치해 `C:\Windows\System32\dnssd.dll`이 존재하는지 반드시 확인하세요.
3. **Sideloadly** (`https://sideloadly.io/`)

### 최초 1회 설정 체크리스트
1. **iTunes Wi-Fi 동기화:** 아이폰 USB 연결 → iTunes → 아이폰 아이콘 → **`Wi-Fi를 통해 이 iPhone과 동기화`** 체크 → **`적용`**
2. **아이폰 `비공개 Wi-Fi 주소` 끄기 (핵심!):**
   - 아이폰 **`설정 → Wi-Fi → 집 와이파이 옆 (i)`** → **`비공개 Wi-Fi 주소` → `끔 (Off)`**
   - ⚠️ **`고정(Fixed)`이나 `순환(Rotating)`을 쓰면 가짜 랜덤 MAC 주소가 전송되어 PC의 Apple Lockdown에 저장된 실제 하드웨어 MAC과 불일치하므로 `@Wi-Fi` 인식이 절대 되지 않습니다!**
   - 집에 2.4G / 5G 와이파이가 2개 있다면 **둘 다 `끔`**으로 맞춰두세요.
3. **Windows 방화벽 확인:**
   - 집 PC 네트워크 프로필이 **`개인(Private)`**인지 확인
   - `sideloadly.exe`, `sideloadlydaemon.exe`, `AppleMobileDeviceService.exe`, `mDNSResponder.exe`가 `Private` 방화벽 인바운드 허용 상태인지 확인
4. **Sideloadly 설치 옵션:**
   - `Start` 버튼 왼쪽의 **파란색 자동 갱신(`🔄`)** 켜기
   - **`Advanced Options` → `Sideload Spoofer`는 반드시 OFF** (`ipapatch`와 중복 충돌로 실행 시 튕김)
   - 설치 후 `Sideloadly Daemon` 트레이 아이콘 우클릭 → **`Automatically Launch on System Boot`** 체크 확인
   - USB를 뺀 상태에서 `Sideloadly`에 **`@Wi-Fi`**가 뜨고 `Refresh Now`가 활성화되면 완료!
