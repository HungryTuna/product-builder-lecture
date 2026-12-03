# 로또 번호 생성기 — 프로덕트 빌더 강의 실습 예제

프레임워크 없이 **HTML·CSS·JavaScript만으로** 만든 미니 웹앱입니다. Google **Firebase Studio**
(Project IDX) 환경에서 AI(Gemini)와 함께 웹앱을 만드는 실습 예제로, 로또 번호 생성 · 다크/라이트
테마 전환 · 문의 폼을 한 페이지에 담았습니다.

## 기능

- **로또 번호 생성** — 버튼을 누르면 1~45에서 중복 없는 6개를 뽑아 오름차순으로 보여 줍니다.
- **다크/라이트 테마** — 우측 상단 토글로 전환하고, 선택을 `localStorage`에 저장해 다시 열어도 유지합니다.
- **문의 폼** — 이름·이메일·회사·메시지를 Formspree로 전송합니다(서버 코드 없음). `fetch`로 보내고
  성공·검증 오류·네트워크 오류를 폼 아래 메시지로 알려 줍니다.
- **Google Analytics** — 페이지 방문 집계 태그가 들어 있습니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 한 페이지 마크업 — 테마 토글, 번호 생성, 결과 영역, 문의 폼 |
| `style.css` | 기본(라이트) 스타일. 색은 CSS 변수로 정의 |
| `dark-mode.css` | `body.dark-mode`일 때 적용되는 다크 테마 |
| `main.js` | 번호 생성 · 테마 토글/저장 · 문의 폼 제출 처리 |
| `blueprint.md` | 프로젝트 청사진 — 기능 정의와 작업 계획 |
| `GEMINI.md` | Firebase Studio에서 AI 에이전트가 따르는 웹 프로젝트 개발 가이드 |
| `.idx/dev.nix` | Firebase Studio 환경 정의 (Node.js 20·Python 3, 웹 미리보기) |
| `.idx/mcp.json` | Firebase MCP 서버 설정 |

## 실행

Firebase Studio에서 이 저장소를 열면 `.idx/dev.nix`의 웹 미리보기(`python3 -m http.server`)가
자동으로 뜹니다. 로컬에서는 별도 빌드 없이 정적 서버로 열면 됩니다.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

의존성 설치나 빌드 단계가 없는 순수 정적 파일이라, 파일을 고치고 새로고침하면 바로 반영됩니다.

## 참고

- 새 기능을 붙일 때는 `index.html` → `style.css`(또는 `dark-mode.css`) → `main.js` 순으로
  연결하면 되고, `blueprint.md`에 기능과 계획을 먼저 적어 두는 방식으로 진행했습니다.
- 이 저장소는 공개 강의 예제입니다. 실제 서비스에 붙일 때는 폼 수신처(Formspree)·분석 ID를
  본인 것으로 바꿔 쓰세요.
