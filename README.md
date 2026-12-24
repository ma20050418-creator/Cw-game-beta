# 체스 왕국 (안드로이드 베타)

군주를 지키며 병사를 배치하는 체스 행마 로그라이크 게임입니다. 인터넷 연결과 권한 없이 실행됩니다.

## 설치 (테스터)

1. [최신 릴리스](../../releases/latest)에서 `chess-kingdom.apk`를 받습니다.
2. 받은 파일을 열고, 안드로이드가 물으면 "출처를 알 수 없는 앱" 설치를 허용합니다.
3. 의견은 게임의 **설정 → 의견 보내기**로 보내 주세요.

안드로이드 7.0 이상이 필요합니다. 기록은 휴대폰에만 저장되고, 앱을 지우면 사라집니다. **설정 → 기록 옮기기**에서 코드를 복사해 두면 다시 불러올 수 있습니다.

## APK 만들기 (개발자)

`main` 브랜치에 올리면 GitHub Actions가 APK를 만들어 릴리스에 올립니다. Actions 탭에서 직접 실행할 수도 있습니다.

**처음 한 번: 서명 열쇠 등록.** 저장소의 Settings → Secrets and variables → Actions → New repository secret에서 이름을 `SIGNING_KEY`로 하고, 따로 보관한 열쇠 글자를 붙여넣습니다. 열쇠가 매번 같아야 새 버전을 기존 앱 위에 설치할 수 있습니다. 열쇠는 저장소에 올리지 마세요.

## 구조

- `app/src/main/assets/index.html`: 게임 전체
- `app/src/main/java/.../MainActivity.java`: 게임을 띄우는 화면, 공유와 뒤로 가기
- `.github/workflows/apk.yml`: 자동 빌드

글꼴 Jua와 IBM Plex Sans KR은 빌드할 때 받아 넣으며, SIL Open Font License를 따릅니다.
