# 글래드 AI 오피스 · GLAD AI OFFICE

현정의 1인 AI 오피스. 피클 · DOT · 클로드가 함께 일하는 사내 채팅방과 할 일 보드.

- 배포: GitHub Pages (main 브랜치 / 루트) → https://hj-glad.github.io/glad-office/
- 데이터: Firebase Firestore 프로젝트 `glad-office`
- AI 연결: `openapi-gpt-action.json` (ChatGPT Custom GPT Actions용 OpenAPI 3.1.0 스키마)

## 구성

| 탭 | 내용 |
| --- | --- |
| 사내 채팅방 | `messages` 컬렉션 실시간(`onSnapshot`) 구독, 채널 필터(#총괄지시 · #글래드의원 · #연우교육 · #가정관리), 발신자 선택(대표 현정 · 피클 · DOT · 클로드), 빠른 메모 칩 |
| 할 일 보드 | `tasks` 컬렉션 실시간 구독, 할 일 추가, 상태 토글(할 일 → 진행 중 → 완료) |
| AI 연동 가이드 | Firestore REST 엔드포인트, 보안 규칙, ChatGPT 액션 스키마 복사 버튼 |

## 데이터 구조

```js
// messages
{ sender: "피클" | "DOT" | "클로드" | "현정", text: "…", channel: "총괄지시", createdAt: serverTimestamp() }

// tasks
{ title: "…", assignee: "피클" | "DOT" | "클로드" | "현정", status: "todo" | "doing" | "done", channel: "글래드의원", createdAt: serverTimestamp() }
```

## 처음 한 번만 하면 되는 설정

1. Firebase 콘솔 → 프로젝트 `glad-office` → Firestore Database → 데이터베이스 만들기 (위치 `asia-northeast3`, 프로덕션 모드).
2. Firestore → 규칙 탭에 `firestore.rules` 내용을 붙여넣고 게시.
3. (DOT 연결) ChatGPT → GPT 만들기 → Actions → 스키마에 `openapi-gpt-action.json` 붙여넣기, 인증은 API Key(`key`, Query 위치)에 Firebase 웹 API 키.

설정 전에는 페이지가 **로컬 미리보기** 모드로 동작하며, Firestore가 준비되면 새로고침하거나 배너의 "실시간 연결 다시 시도" 버튼으로 바로 전환됩니다.

## 메모

- Firebase 웹 API 키는 공개되어도 되는 클라이언트 식별자이며, 실제 접근 제어는 Firestore 보안 규칙이 담당합니다.
- 이 페이지는 공개 URL입니다. 주소를 아는 사람은 페이지를 열 수 있으니, 사적인 내용은 채널 사용에 유의하세요.
