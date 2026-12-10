# PDF 리더 (Android)

폰에 있는 PDF를 골라 읽는 빈 PDF 리더 앱입니다. 앱 안에 PDF나 이미지를 넣지 않습니다.

## 기능

- **PDF 불러오기**: 안드로이드 파일 선택기(SAF)로 폰 저장소의 PDF를 열어 봅니다
- **페이지 넘김**: 화면 왼쪽 탭 = 이전 페이지, 오른쪽 탭 = 다음 페이지, 좌우 스와이프도 지원
- **줌**: 더블탭으로 2배 줌 토글, 핀치 줌(최대 4배), 줌 상태에서 드래그로 이동
- **페이지 이동**: 하단 슬라이더, 페이지 번호 입력
- **북마크**: 페이지별 ★ 토글, 북마크 목록에서 탭하면 해당 파일·페이지로 이동
- **이어보기**: 파일별 마지막으로 읽던 페이지를 자동 저장하고, 최근에 읽은 파일 목록에서 이어서 봅니다
- 검정 배경, 최소한의 버튼, 읽기 방해 없는 UI

## 기술

- 웹앱 + [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174 (빌드 시 다운로드)
- [Capacitor](https://capacitorjs.com/) 7로 Android 앱으로 감쌈
- GitHub Actions에서 debug APK 빌드 (`.github/workflows/android.yml`)

## APK 받기

[Releases](../../releases/tag/debug-build)에서 `app-debug.apk`를 받아 설치하세요.
debug APK라 별도 서명이 필요 없습니다. 설치 시 "알 수 없는 앱 설치 허용"이 필요할 수 있습니다.
