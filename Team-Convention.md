# 팀 컨벤션

## 🙋‍♂️커밋 메시지 양식

- `feat`: 새로운 기능(feature)
- `fix`: 버그 수정
- `docs`: Document 변경 사항
- `style`: 코드 포매팅에 관한 스타일 변경(세미콜론 까먹음 등)
- `test`: Test Code만 따로 작성했을 경우
- `css`: CSS만 수정했을 경우
- `refactor`: 이미 있는 코드에 대한 리팩토링
- `build`: 빌드 관련 파일 수정
- `chore`: 그 외의 작은 수정들

## ✋Issue 등록

- 앞으로 진행할 Task를 미리 Issue에 등록해둔 뒤 개발

## 📢Pull Request

- Issue에 올라온 Task를 끝내면 Pull Request를 통해 Code Review를 받은 후, develop 브랜치에 merge한다

## 🔨Branch

## `main`
- 최종적으로 배포하는 브랜치
- 배포에 사용된다
## `develop`
- 배포 전인 공용 브랜치
- feature 브랜치로부터 merge를 받는다.
- 개발 중에 버그를 발견하면 이 브랜치에 직접 commit함
## `feature`
- 새로운 기능 개발용 브랜치
- 반드시 develop으로부터 시작되고, develop 브랜치에 merge함
- feature/기능이름 예) `feature/new-feature`
## `hotfix`
- 다음 배포 전까지 급하게 고쳐야하는 버그를 처리하는 브랜치
- 버그 수정을 진행한 뒤 main, develop 브랜치에 merge함
- hotfix/버그이름 예) `hotfix/bug`