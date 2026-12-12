# NVIDIA AI Chat PWA

태블릿/모바일 브라우저에서 실행 가능한 정적 웹 채팅 앱입니다.

## 실행
정적 웹 호스팅(GitHub Pages, Netlify 등)에 이 폴더의 파일을 업로드하고 HTTPS 주소로 접속하세요. 브라우저 메뉴에서 **홈 화면에 추가**를 선택하면 앱처럼 실행됩니다.

## 설정
NVIDIA Build에서 발급한 API 키, 계정에서 사용 가능한 모델 ID, API base URL을 입력 후 설정 저장을 누릅니다. 기본 URL은 `https://integrate.api.nvidia.com/v1`입니다.

## 주의
- 브라우저의 CORS 정책에 따라 직접 호출이 차단될 수 있습니다. 그 경우 키를 서버에 보관하는 backend proxy 방식으로 전환해야 합니다.
- API 키를 웹 호스팅 저장소나 공개 코드에 넣지 마세요. 이 앱은 입력 키를 브라우저 localStorage에 저장하므로 개인 기기에서만 사용하고, 공유 기기에서는 저장하지 마세요.
- 정적 웹앱이므로 APK가 아니라 브라우저/PWA입니다.
