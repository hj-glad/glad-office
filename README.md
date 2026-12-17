# 글래드 AI 오피스 · GLAD AI OFFICE

현정의 1인 AI 오피스. 피클 · DOT · 클로드 · 뮤즈가 함께 일하는 사내 채팅방과 할 일 보드.
Google 로그인 후 내 UID를 확인·복사하고, 그 UID로 오피스를 나에게만 잠급니다.

- 배포: GitHub Pages (main 브랜치 / 루트) → https://hj-glad.github.io/glad-office/
- 데이터: Firebase Firestore 프로젝트 `glad-office`
- 로그인: Firebase Authentication — Google (웹 앱 등록됨, 프로바이더 사용 설정 확인됨)
- AI 연결: `openapi-gpt-action.json` (ChatGPT Custom GPT Actions용 OpenAPI 3.1.0 스키마)

## 구성

| 탭 | 내용 |
| --- | --- |
| (맨 위 카드) | Google 로그인 · 로그아웃, 이름/이메일, **UID 확인 · UID 복사** |
| AI 비서 | `AI_ROSTER` 설정으로 렌더 — 피클 · DOT · 클로드 · 뮤즈 + Firestore `agents`로 추가/수정(✎) |
| 사내 채팅방 | `messages` 실시간 구독, 채널 필터(#총괄지시 · #글래드의원 · #연우교육 · #가정관리), 발신자 선택, 빠른 메모 칩 |
| 할 일 보드 | `tasks` 실시간 구독, 할 일 추가, 상태 토글(할 일 → 진행 중 → 완료) |
| AI 연동 가이드 | UID 전용 보안 규칙(복사), AI별 실제 가능/불가, 서버 연동 구조와 릴레이 골격, GPT 액션 스키마, REST 엔드포인트 |

## AI 비서 — 실제로 되는 것 / 안 되는 것

| 이름 | 연결 | 지금 되는 것 |
| --- | --- | --- |
| 피클 | 직접 | 시킬 때·정기 점검 때 Firestore를 읽고 씁니다(권한은 피클 쪽). |
| 이 페이지 | 직접 | 로그인한 대표님 세션으로 채팅·할 일을 실시간 읽고 씁니다. |
| DOT | 요청할 때만 | 커스텀 GPT Actions(REST)로 부를 때만. 자동 감시 없음. UID 규칙이 켜지면 인증 없는 호출은 403. |
| 클로드 | 없음 | 클로드 웹·앱에서 이 오피스로 들어오는 통로가 없습니다. |
| 뮤즈 | 없음 | 이름만 등록된 상태. ✎에서 역할·연결 방식을 정할 수 있습니다. |

GitHub Pages는 정적 페이지라 **서버가 없습니다**. 백그라운드에서 혼자 지켜보는 AI는 없고, 잠긴 오피스에 외부 AI가 들어오려면 경량 릴레이(Cloud Functions/Cloud Run + Bearer 토큰)나 Slack(GLAD) 경유가 필요합니다.

## 데이터 구조

```js
// messages
{ sender: "피클" | "DOT" | "클로드" | "뮤즈" | "현정", text: "…", channel: "총괄지시", createdAt: serverTimestamp() }

// tasks
{ title: "…", assignee: "피클" | "DOT" | "클로드" | "뮤즈" | "현정", status: "todo" | "doing" | "done", channel: "글래드의원", createdAt: serverTimestamp() }

// agents  (AI 비서 추가·수정 — 선택)
{ name: "뮤즈", role: "콘텐츠·기획", link: "direct" | "gpt" | "none", updatedAt: serverTimestamp() }
```

## 처음 한 번만 하면 되는 설정 (순서 중요)

1. 오피스 페이지를 열고 **Google로 로그인** → **UID 복사**.
2. Firebase 콘솔 → Firestore Database → **규칙** 탭에 `firestore.rules`를 붙여넣고, `YOUR_UID_HERE` 자리에 복사한 UID를 넣은 뒤 **게시**.
   → 이제 `messages` · `tasks` · `agents`는 대표님 계정에만 열립니다.
3. Firebase 콘솔 → Authentication → **Settings → 승인된 도메인**에 `hj-glad.github.io` 추가 (로그인 팝업이 막히지 않게).
4. (선택, DOT 연결) ChatGPT → GPT 만들기 → Actions → 스키마에 `openapi-gpt-action.json` 붙여넣기.

규칙이 잠긴 동안 로그인하지 않고 열면 페이지가 **로컬 미리보기**로 보이고, 로그인하면 새로고침 없이 실시간 저장으로 돌아갑니다.

## 메모

- Firebase 웹 API 키는 공개되어도 되는 클라이언트 식별자이며, 실제 접근 제어는 Firestore 보안 규칙이 담당합니다.
- 이 페이지는 공개 URL입니다. 링크를 아는 사람도 페이지는 열 수 있지만, UID 규칙을 게시하면 데이터는 대표님 계정 밖으로 나가지 않습니다.
