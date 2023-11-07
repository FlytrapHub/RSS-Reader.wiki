## Rule
- 수, 금요일에 PR을 작성한다.
    - 다 완성하지 못해도 PR을 작성한다.
- PR에 어떤식으로 문제를 해결했는지 이내로 작성한다.
- PR 하나당 규모는 300 code line 내외로 한다. (너무 큰 규모의 PR은 지양)
- merge 후 브랜치는 함께 삭제합니다.

## Git Flow (Branch Convention)

```
main
  - sprint
    - week1/feat#19
    - week2/feat#29
```


## Commit convention

```
[TAG]: TITLE (#ISSUE_NUMBER)

e.g.) feat: RSS 주소 등록 기능 추가 (#19)
```

- **`Feat` : 새로운 기능 추가**
- `**Fix` : 버그 수정**
- **`Refactor` : 코드 리팩토링**
- **`Style` : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우**
- `**Design` : CSS 등 사용자 UI 디자인 변경**
- `**Test` : 테스트 코드**
- **`Docs` : 문서 수정**
- **`Chore` : 빌드 업무 수정, 패키지 매니저 수정 → 패키지 설치할때 chore 쓴다!, lint, prettier 설치 등..**
- `**Remove` :  디렉토리 및 파일명 변경**


## PR Template

- 제목은 key change를 요약해서 짓습니다.

```
## 🔑 Key Changes

## 👩‍💻 To Reviewers

## Related to
- #issueNumber
```
