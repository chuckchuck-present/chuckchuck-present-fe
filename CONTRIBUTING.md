# 협업 규칙

## 브랜치

| 브랜치 | 용도 | 어디서 만들고 | 어디로 합치나 |
|---|---|---|---|
| `main` | 운영에 배포된 코드 | - | - |
| `dev` | 다음 배포를 모으는 곳 | `main` | `main` |
| `feat/*` `fix/*` `docs/*` `refactor/*` `chore/*` | 작업 하나 | `dev` | `dev` |
| `hotfix/*` | 운영 긴급 수정 | `main` | `main`, 이어서 `dev` |

이름은 `feat/upload-pdf`처럼 영어 소문자와 하이픈으로 씁니다.

## 작업 순서

1. `git switch dev && git pull`
2. `git switch -c feat/작업-이름`
3. 커밋하고 push한 뒤 `dev`로 PR을 엽니다.
4. 확인받고 **Squash and merge**로 합칩니다. 작업 브랜치는 지웁니다.
5. 배포할 때 `dev` → `main` PR을 열고 **Create a merge commit**으로 합칩니다. `dev`는 지우지 않습니다.

`main`과 `dev`에는 직접 push하지 않습니다.

## 커밋과 PR 제목

`종류(범위): 내용` 형식입니다. 예: `feat(report): 발표 점수 그래프 추가`

| 종류 | 언제 |
|---|---|
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서 |
| `refactor` | 동작이 같은 코드 정리 |
| `test` | 테스트 |
| `chore` | 설정, 의존성, 빌드 |

## 비밀 값

API 키, 비밀번호, `.env`, 사용자 개인정보는 커밋하지 않습니다.
