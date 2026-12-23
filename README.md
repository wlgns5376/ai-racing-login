# AI 레이싱 로그인 중계

구글 로그인 결과(`state`, `code`, `error`)를 `https://ai-racing.apps.grok.bot/auth/google/callback`으로 넘기는 정적 페이지다. 구글이 `apps.grok.bot` 주소를 리디렉션 URI로 받지 않아서 쓴다. 비밀값은 없고, 아무것도 저장하지 않는다.
