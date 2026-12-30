# 성경읽기표 (Android)

## APK 만드는 법

### 방법 1. GitHub에서 자동으로 만들기 (PC에 설치할 것 없음)
1. GitHub에 로그인 → 오른쪽 위 `+` → `New repository` → 이름 아무거나 → `Create repository`
2. 만들어진 저장소 화면에서 `uploading an existing file` 클릭
3. 이 압축을 푼 폴더 **안의 내용 전체**(app, gradle, .github, build.gradle 등)를 끌어다 놓고 `Commit changes`
   - `.github` 폴더가 숨김 폴더라 안 보이면, 탐색기에서 숨김 파일 보기를 켜 주세요.
4. 위쪽 `Actions` 탭 → `Build APK` 작업이 끝날 때까지 3~5분 기다리기
5. 끝난 작업을 눌러 아래 `Artifacts`의 `성경읽기표-apk`를 내려받기 → 압축을 풀면 APK가 있어요
6. 휴대폰으로 APK를 옮겨 설치 ("출처를 알 수 없는 앱 설치" 허용 필요)

### 방법 2. Android Studio
1. Android Studio에서 이 폴더를 `Open`
2. 메뉴 `Build > Build App Bundle(s) / APK(s) > Build APK(s)`
3. `app/build/outputs/apk/` 안의 APK를 휴대폰에 설치

## 참고
- 앱 화면은 `app/src/main/assets/index.html` 한 파일에 있어요. PC 브라우저로 열면 바로 볼 수 있어요.
- Pretendard 글꼴은 인터넷에서 처음 한 번 불러와요. 인터넷이 없으면 휴대폰 기본 글꼴로 보여요.
  늘 Pretendard로 보이게 하려면 `PretendardVariable.woff2` 파일을 `app/src/main/assets/`에 넣고,
  index.html의 Pretendard `<link>` 줄을 아래로 바꾸세요.
  `<style>@font-face{font-family:"Pretendard Variable";src:url(PretendardVariable.woff2) format("woff2");font-weight:45 920}</style>`
- 기록은 휴대폰 안에만 저장돼요. 앱을 지우거나 폰을 바꾸기 전에 `설정 > 내보내기`로 백업하세요.
- 이 APK는 직접 설치용 테스트 서명이에요. 나중에 Play 스토어에 올리려면 따로 서명 키를 만들어야 해요.
