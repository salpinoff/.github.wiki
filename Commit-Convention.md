## 개요 
[샐핀오프(salpinoff)](https://github.com/salpinoff) 팀에서 사용하는 커밋 컨벤션입니다. 규칙은 [husky](https://typicode.github.io/husky/)와 함께 [lint-staged](https://www.npmjs.com/package/lint-staged)를 사용하여 확인됩니다. 

## 커밋 메시지 형식
```shell
<type>[scope]: <subject>

[body]

[footer(s)]
```
- 커밋 메시지의 어떤 행도 **100자**를 초과할 수 없습니다. 이는 GitHub 및 다른 Git 도구들에서 원활히 읽힐 수 있도록 하기 위함입니다. 
- 커밋 메시지는 단일의 머리말(header), 본문(body) 그리고 꼬리말(footer)으로 구성되며 빈 줄로 구분됩니다.

### Revert
이전 커밋을 되돌리는 경우,  
- 커밋의 머리말(header)은 **`revert:`** 로 시작하며, 되돌린 커밋의 머리말(header)로 이어져야 합니다.  
- 본문은 아래 내용을 포함해야 합니다. (여기서 해시(hash)는 되돌리는 커밋을 식별하는 SHA를 의미합니다.)   

    ```shell
    This reverts commit <hash>.
    ```
### 메시지 머리말(header)
메시지 머리말은 **유형(type)**, (선택적으로) **범위(scope)**, **제목(subject)** 을 포함하는 단일 행으로 구성합니다.  

#### 허용된 <타입>
> 빠르고 명확한 소통을 위해 타입 이전에 이모지를 추가하여 표시합니다.  
> 해당 작업은 자동화되어 처리되며

- **feat** (feature)
- **fix** (bug fix)
- **docs** (documentation)
- **style** (formatting, missing semi colons, …)
- **refactor**
- **test** (when adding missing tests)
- **chore** (maintain)


#### 허용된 <스코프>
- 

### 메세지 본문(body)

### 메세지 꼬리말(footer)

#### 주요 변경 사항 
!BREAKING CHANGE


커밋 타입 | 의미
-- | --
:sparkles: Feat | 새로운 기능 추가
:bug: Fix | 버그 수정
:memo: Docs | 문서 수정
:art: Style | 코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우
:recycle: Refactor` | 코드 리팩토링
:white_check_mark: Test | 테스트 코드, 리팩토링 테스트 코드 추가
`Chore` | 패키지 매니저 수정, 그 외 기타 수정
:lipstick: Design | CSS 등 사용자 UI 디자인 변경
:bulb: Comment | 필요한 주석 추가 및 변경
:truck: Rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
:fire: Remove | 파일을 삭제하는 작업만 수행한 경우
:zap: Perf | 성능 개선
:boom: !BREAKING CHANGE | 커다란 API 변경의 경우
:ambulance: !HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우


***

이 문서는 [AngularJS Git Commit Message Conventions](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit)를 기반으로 합니다. 올바른 형식의 커밋 메시지의 예는 [커밋 기록을](https://github.com/salpinoff/salpinoff_FE/commits/main/) 참조하세요.
