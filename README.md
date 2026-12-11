# ai-office-web

AI 비서실 대시보드(정적 페이지). GitHub Pages에 그대로 올리면 됩니다.
비밀값은 넣지 않고 `config.js`의 공개 값 2개만 채웁니다.

## 화면

- **Google 로그인 게이트**: 허용된 계정만 통과. 세션 토큰은 `sessionStorage`에만 저장하고, 401이면 로그아웃 화면으로 돌아갑니다.
- **탭 2개**: `비서실 지시` / `에이전트 채팅방`. 피드는 25초(지시 탭)·28초(채팅 탭)마다 동기화합니다.
- **말풍선**: 내 말은 오른쪽 노랑(#FFEE00), 피클은 왼쪽 민트, 메타 뮤즈는 왼쪽 연보라. 메시지마다 `회의 n/m` 배지.
- **중재문 접기**: 2턴 이후 메시지는 가운데 회색 알약(`회의 2/4 · 피클에게 전달 중`)으로 접히고, 눌러야 본문이 펼쳐집니다.
- **입력창 위 선택**: `1회 질문` / `자동 회의` 토글 + `4턴·6턴·8턴` 알약(기본 4턴). 선택은 `sessionStorage`에 저장되고 placeholder·힌트 문구가 턴 수에 맞게 바뀝니다.
- 390px 폭까지 확인하도록 반응형으로 작성했습니다.

## 설정

`config.js`:

```js
window.AI_OFFICE_CONFIG = {
  GOOGLE_CLIENT_ID: "<Google OAuth 웹 클라이언트 ID>",
  RELAY_BASE: "https://<Render 주소>",
};
```

## 배포

1. 이 폴더를 공개 저장소(`ai-office-web`)로 올립니다.
2. 저장소 Settings → Pages → Branch `main` / root → Save.
3. Google Cloud Console의 OAuth 클라이언트에 **승인된 JavaScript 원본**으로 `https://<아이디>.github.io` 를 추가합니다.
4. Render의 `ALLOWED_ORIGINS`에 같은 주소를 넣습니다.

## 확인한 것 / 확인하지 못한 것

- 코드 구조·문법은 정적 검토했고, 서버 API와의 계약(요청/응답 필드)은 pytest로 검증된 릴레이와 일치시켰습니다.
- 실제 Google 로그인과 화면 렌더링은 **클라이언트 ID·배포 주소가 없어 아직 눈으로 확인하지 못했습니다.** 계정이 준비되면 390px·1280px 두 폭에서 확인해야 합니다.
