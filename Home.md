## 이슈 생성하기
1. `issues` 탭 클릭 -> `New issue`
![스크린샷 2025-03-21 오후 10 32 55](https://github.com/user-attachments/assets/4d516045-1c82-4275-874d-d2e1c6933946)
2. **신규 문제 제출 시** 빨간 박스 클릭 or **문제 풀이 작성 시** 파란 박스 클릭
![스크린샷 2025-03-21 오후 10 33 06](https://github.com/user-attachments/assets/c8895cf4-b12d-4a01-8719-8a62cce266c0)
3. `제목`, `assignee`, `label`, `project` 설정 후 `create`
![스크린샷 2025-03-21 오후 10 33 52](https://github.com/user-attachments/assets/0022163a-05ad-4546-9942-4c552d0ff0e8)
4. 자동 이슈 생성 (issue number 확인)
- 파란색이 `issue number`
- 초록색은 생성된 `branch name`
![스크린샷 2025-03-21 오후 10 34 13](https://github.com/user-attachments/assets/f492cc45-bdeb-4600-b78e-f1bd9dc6ef2f)
5. 에디터 터미널에 아래와 같이 작성
```
git fetch
git checkout feat/issue-{number}
```
6. 문제 풀이 or 신규 문제 작성
- 문제 풀이는 해당 하는 문제 폴더 하위에 `{name}.js` 파일 생성 후 문제 풀이 작성
- 신규 문제 제출은 해당하는 level 폴더 하위에 README.md 작성

![스크린샷 2025-03-21 오후 10 35 39](https://github.com/user-attachments/assets/b634816c-b741-42fd-8d7b-090da67e64f4)

7. 작업이 완료되면 터미널에 아래와 같이 작성(스테이징 -> 커밋 -> 푸시)
```
git add .
git commit -m "커밋메세지 작성"
git push
```
## PR 올리기
1. `Pull requests` -> `New Pull request`
![스크린샷 2025-03-21 오후 10 37 46](https://github.com/user-attachments/assets/6b86ecb1-d123-44d0-91d7-1ba2ef9c7b18)
2. 작업한 이슈 브랜치를 main에 merge 요청 후 `create Pull request` 
![스크린샷 2025-03-21 오후 10 38 02](https://github.com/user-attachments/assets/90bad90d-7275-4e96-bd2f-547a9bfed43b)
3. 제목,내용 작성 -> `reviewers`, `assignees`, `labels`, `projects` 설정 -> `create pull request `
![스크린샷 2025-03-21 오후 10 39 14](https://github.com/user-attachments/assets/b4851aaa-7f01-494f-be57-edd93e0c5ca4)

## 코드 리뷰 하기
1. 리뷰를 할 PR 클릭 -> 본문 확인 후 변경된 파일 보기(files changed)
![스크린샷 2025-03-21 오후 11 01 32](https://github.com/user-attachments/assets/b0465519-5ab0-4156-a638-918bc3b02fa2)
2. 리뷰 진행
- 변경된 파일에서 수정요청 & 피드백 & 칭찬 등 남길때는 + 버튼을 클릭하면 코드 선택이 가능합니다.
- 한번 클릭 시 1줄 선택, 클릭 드래그 시 여러줄 선택
- 코멘트 작성하고 `start a review`
![스크린샷 2025-03-21 오후 11 02 15](https://github.com/user-attachments/assets/c2c18629-f50b-4bda-bac8-e0d1dab2f765)
3. 리뷰 등록
- Finsh your review 클릭
- 코멘트 달고, 하단 옵션 선택
  - comment : 말그대로 그냥 댓글(PR 승인 조건에 들어가지않음)
  - approve : 승인
  - request changes : 수정 요청(승인 x)
- 옵션 선택 후 `submit review` 클릭
![스크린샷 2025-03-21 오후 11 02 57](https://github.com/user-attachments/assets/9ed8e0dd-3577-4655-9783-71df420dbe82)

## 코드 리뷰 재요청 하기
1. request changes가 달릴 경우 해당 브랜치에서 수정 진행 후 push
2. request changes를 달아준 리뷰어에게 `reply` 코멘트(ex: 수정했습니다.) 달아주고, `Re-request Review`로 리뷰 재요청
- 수정 요청을 확인한 리뷰 작성자는 코멘트 확인 후 `resolve` 클릭 -> `approve` 남겨주기
![스크린샷 2025-03-21 오후 11 03 34](https://github.com/user-attachments/assets/8ab8c916-62ee-4f7d-abf1-7734280d58f5)

## 완료된 PR merge하기
1. 모든 리뷰어(2명 이상)가 approve를 남겼을 경우 PR 하단에 `merge pull request` 버튼이 활성화 되면 클릭하여 merge 진행






