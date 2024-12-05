## formatter
vscode 이용 시 C# extension 설치 후 `shift` + `alt` + `f` 단축키([자동 정렬](https://code.visualstudio.com/docs/editor/codebasics#_formatting))를 이용해 C# formatter를 이용합니다

## C# style guide
- Indentation style : [Allman style](https://en.wikipedia.org/wiki/Indentation_style#Allman_style)
- Names of classes, methods : `PascalCase`
- Names of public fields, local variables, parameters: `camelCase`
- Filenames and directory names : `PascalCase`, e.g. `MyFile.cs`.

## git commit convention
커밋 메시지의 기본 형식은 다음과 같습니다
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

type은 커밋의 유형을 간단히 나타냅니다.
|type|의미|
|-----|---
|Feat|새로운 기능 추가|
|Fix|버그 수정|
|Docs|문서 수정|
|Refactor|리팩토링|
|Comment|주석 추가 및 변경|

제목과 본문의 경우 한글로 작성합니다.

예시는 다음과 같습니다

```
Feat: 드론의 3차원 이동 구현
```

## PR & Branch

* PR(Pull Request) 및 브랜치 규칙에 대한 추가 합의
    * PR 타이틀 : Commit Convention과 동일한 네이밍 룰 적용
    * PR description : 해당 PR이 다루는 백로그 넘버 + 한줄 설명
    * 브랜치 이름 : Commit Convention과 같이 카테고리 사용(ex. feat/~)
    * PR 리뷰: 수정할 사항 없어도 한 줄 의견은 남기기

* PR 관련 코멘트 내용 합의
    * [합의 회의록 원본 확인하기](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-1)
    * 개인 작업일 때, Driver 입장: Conflict 날 경우에는 System으로 인한 어쩔 수 없는 Conflict인지, 아니면 코드 기반 변경이라 Conflict를 resolve하는 방법을 따로 챙겨야 하는지 (따로 챙긴다면, Conflict 발생한 해당 코드를 어떻게 수정해서 merge해야 하는지) 안내
    * 개인 작업일 때, Navigator 입장: 주된 리뷰어라서, 자기 컴퓨터에서 잘 돌아가는지, 기능 구현 잘 되었는지 확인 + 디자인 패턴 등 각 스프린트에 추가된 구성요소 관련 내용 리뷰 (부족하면 수정 요청)
    * PP일 때, 둘 중 아무나: 디자인 패턴 등 각 스프린트에 추가되는 구성요소 관점에서 어떤 걸 중점으로 구현 했는지 대략적인 설명 + 개인작업 Driver와 같이 Conflict 해소 내용
    * 전체 대상이라 참여할 때: 테스트 결과랑 기능 구현 중점으로만

## 추가 규칙 (12.04.)
> [스프린트3 리뷰 미팅에서 결정된 내용](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Sprint-Review-Meeting#%EC%83%81%EA%B8%B0-%EC%82%AC%ED%95%AD%EC%9D%84-%EA%B8%B0%EB%B0%98%EC%9C%BC%EB%A1%9C-%EA%B0%9C%EC%84%A0%ED%95%A0-%EB%B0%A9%ED%96%A5-%EB%B0%8F-%EA%B7%9C%EC%B9%99)
* Merge 관련해서 코드 협업 규칙 추가 신설
    * 되도록 PR이 올라와 있을 때는, 해당 PR을 merge하기 전까지 새로운 브랜치를 안파기
    * 좀 더 자주, 더 적은 백로그를 담아서 PR을 진행하기
        * 특정 백로그가 완료되지 않아도, 우선 코드 구현 내용에 대해 바로 PR을 올리기
        * 꼭 태스크 완료가 아니어도, 새로운 코드를 생성했거나, 유의미한 변화가 있다고 판단될 경우 PR 올리기
        * 백로그를 마쳤을 때는 PR을 PM이 테스트하고 머지
        * 백로그가 완성이 안됐으면 정상 테스트는 어려우므로 PM은 열리는지 여부, Conflict 잘 해소되었는지 당부 정도를 진행하고 머지
* 코드 재사용 관련 원칙 신설
    * 다른 사람의 코드를 참조해 재사용할 때에는, 되도록 파일 자체를 복사하고 편집하지 않고, 새 코드 파일을 생성한 뒤에 코드 내용에 코드를 복붙해서 수정하기
        * Git에서 두 파일을 동일 파일로 인식해 한 파일만 남기고 Conflict를 조정하는 형태로 원하지 않는 삭제가 발생하기 때문

