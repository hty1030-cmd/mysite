# 개인 브랜딩 홈페이지 (프로젝트 지침)

1페이지짜리 정적 홈페이지(`index.html`). DB·서버 기능 없음.

## 배포
- **Vercel CLI로 직접 배포하지 않는다.** (`vercel deploy` 금지)
- 배포는 GitHub 저장소 `https://github.com/hty1030-cmd/mysite.git` 의 `main` 브랜치에 푸시하면 Vercel이 자동으로 가져가 배포하도록 설정되어 있다.
- 변경 사항은 커밋 후 `git push`로 올리는 것까지만 한다.

## 로컬 미리보기
- 로컬 서버 포트는 **8100 고정**. 다른 포트를 쓰지 않는다.
- 실행: `python -m http.server 8100` (설정은 `.claude/launch.json`의 `local-8100`)
- 주소: http://localhost:8100

## 기타
- 이미지는 웹에서 무료로 쓸 수 있는 것(Unsplash 등)만 사용한다.
- 연락처·이름·수치는 예시 값이며 사용자가 실제 정보로 교체한다.
