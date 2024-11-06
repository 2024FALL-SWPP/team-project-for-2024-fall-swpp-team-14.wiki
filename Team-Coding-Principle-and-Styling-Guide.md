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