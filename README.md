# Production Desk — 공식 설치 파일 및 자동 업데이트 배포판

이 저장소는 **Production Desk**의 설치 파일(`.dmg`, `.exe`, `.AppImage`)과 Ed25519 서명 기반 자동 업데이트 매니페스트(`latest.json`, `SHA256SUMS.txt`)만 배포하는 공개 릴리즈 전용 저장소입니다.

## 다운로드

👉 [최신 릴리즈(Releases) 페이지 바로가기](https://github.com/gun3301/Production-Desk-Releases/releases/latest)

- **macOS (Apple Silicon M1 / M2 / M3 / M4):** `ProductionDesk-*-macos-arm64.dmg`
- **Windows (x64):** `ProductionDesk-*-windows-x64-setup.exe` 또는 `-portable.zip`
- **Linux (x64):** `ProductionDesk-*-linux-x64.AppImage` 또는 `.deb`

---

## macOS (Apple Silicon) 첫 설치 및 실행 안내

현재 macOS 배포본은 Apple 유료 공증(Notarization) 없이 서명된 빌드이므로, **최초 1회**만 macOS 보안 격리 속성(`com.apple.quarantine`)을 해제해 주어야 정상 실행됩니다.

### 설치 순서 (약 30초)

1. 최신 릴리즈에서 `ProductionDesk-*-macos-arm64.dmg` 파일을 다운로드하고 엽니다.
2. `Production Desk.app` 아이콘을 **응용 프로그램(Applications)** 폴더로 드래그해 복사합니다.
3. macOS **터미널(Terminal)** 앱을 열고 아래 명령 1줄을 복사·붙여넣기한 뒤 `Enter`를 누릅니다.

```bash
xattr -cr "/Applications/Production Desk.app"
```

4. 이제 응용 프로그램 폴더에서 **Production Desk**를 실행합니다.

### 자동 업데이트 안내

- **최초 1회 실행 이후부터는 앱 내부에서 바로 업데이트됩니다.**
- Production Desk의 업데이터는 `latest.json`과 패키지 파일의 **Ed25519 디지털 서명 및 SHA-256 해시**를 직접 검증한 뒤 `.app`을 안전하게 교체합니다.
- 브라우저를 거치지 않고 앱 내부에서 직접 교체되므로, 이후 업데이트에서는 Gatekeeper 경고나 터미널 명령을 다시 입력할 필요가 없습니다.

### 현재 macOS 지원 범위 참고

- **macOS에서 바로 사용 가능:** 프로젝트 자동 매핑, 스토리보드·연출 요소·파일 이미지 그리기, 다중 프레임 영상 리뷰, 3D 콕핏, 샷 리스트·대본·피드백·AI 대화 연결, 로컬 PDF 내보내기, 자동 업데이트.
- **추후 업데이트로 추가 예정 (현재 Windows 전용):** Higgsfield 다운로드 자동 네이밍, 앱 내 마이크 음성 입력, 폴더 실시간 자동 감시(macOS에서는 새로고침 버튼으로 즉시 반영).