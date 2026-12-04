# find-skills

Vercel Labs의 `find-skills` 스킬을 수정 없이 그대로 보관한 저장소입니다. 사용자가 "이런 일을 도와주는 스킬이 있어?"라고 물을 때 Claude가 스킬을 찾고 설치하도록 안내하는 스킬입니다.

- 원본: https://github.com/vercel-labs/skills (`skills/find-skills`), 커밋 `57217cf`
- 라이선스: MIT (`LICENSE` 파일에 원저작권 표기가 있습니다)
- 이 저장소의 `SKILL.md`는 원본과 내용이 같습니다.

## 쓰는 방법
- 저장소에 넣기: 이 폴더 전체를 `.claude/skills/find-skills/`에 복사합니다.
- 명령으로 설치하기: `npx skills add <계정>/find-skills`

## 주의
이 스킬은 `npx skills find`와 `npx skills add`를 쓰라고 안내합니다. 외부 패키지를 실행하고, 검색어가 skills.sh로 전송됩니다. 설치 전에 `SKILL.md`를 직접 읽어 보세요.
