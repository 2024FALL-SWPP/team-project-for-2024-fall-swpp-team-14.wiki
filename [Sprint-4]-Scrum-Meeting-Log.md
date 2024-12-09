# 첫 스크럼 전 페어별 PP/개인 작업 분류 결과 공유
### 예시
> 이전 스프린트에 비해 일정 계획 입력 란이 추가되었습니다. 킥오프 시점에 예상되는 일정 계획 상의 시작, 종료일을 입력해주세요. <br/>
> 일정을 미리 계획할 때에는 스프린트 전반부에 대부분의 태스크를 수행할 수 있도록 배정하여 후반부에 테스트 및 머지 작업의 여유 기간을 마련해주세요. <br/>

|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|PP|-|POOO | Backlog Title | 11.20. | 11.21.| 1 |중간| Description.
|개인|김OO|POOO | Backlog Title | 11.23. | 11.23.| 1 |중간| Description.

<br/>

### Pair 1 

|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|편예빈|P92 | UI Test (1) Screen UI |12.13|12.14| 1 |낮음| 게임 화면 (초기, 메뉴, 게임 오버, 스테이지/맵 클리어 등) UI에 대한 테스트를 진행합니다.
|개인|오하준|P95 | Mission Test (1) Tutorial |12.09.|12.16.| 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.
|PP|-|P157 | Refactoring (2) Interaction Manager |12.09.|12.09.| 1 | 낮음 | Interaction Manager를 당초 설계 Singleton 패턴 적용했다가 수정되며 코드가 혼잡해져 정리를 진행
|개인|오하준|P158 | Debugging (1) Mac Environment Error |12.04|12.06| 4 | 높음 | Mac 환경 내에서 현재 구현물 확인 불가 이슈. 스프린트3 페어2 브랜치 구현물을 페어1에서 받아서 실행하려고 할 때, MapV2 오픈 시 무한 로딩 이슈가 발생함을 확인. 스크럼 미팅 진행 중 확인해본 결과 현재 PC 플랫폼 차이 및 Rive 관련 이슈 의심 중. 소요 시간 초과 시 미해결로 간주하고 안정적으로 스프린트 운영하기 위해 백로그 할당 조정
|개인|편예빈|P159 | Debugging (2) Tutorial UI Revision |12.07|12.13| 6 | 높음 | 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키). 
|PP|-|P154 | Debugging (2-1) Tutorial UI Revision - Interaction Sight Error |12.09.|12.09.| 2 | 높음 | 상호작용 후 시선 아래 이동에 대한 시선 변동 수정.
|개인|오하준|P161 | Debugging (4) Tutorial Last Interaction Error |12.08|12.09| 2.5 | 높음 | 튜토리얼 미션 수행 과정에서 마지막 미션인 컴퓨터 상호작용(2번째 상호작용)이 작동하지 않아 마지막 미션 클리어 및 맵 클리어가 되지 않는 오류 해결.
|개인|편예빈|P165 | Debugging (8) Initial Screen Typing Animation |12.05|12.07|2 | 낮음 | 게임 초기 시작화면에서 다른 기능 구현 내용과의 충돌로 기존 타이핑 애니메이션이 작동하지 않아 다시 작동되도록 수정 필요.
|개인|오하준|P167 | Initial Screen & Map Select Screen BGM |12.08|12.09|1.5 | 낮음 | 게임 시작화면, 맵 선택 화면용 BGM을 추가하기. 이를 통해 기존에 아무런 소리가 나지 않으니 굉장히 심심하게 느껴지는 부분을 보완해 게임성을 높임. (예빈님이 이전에 찾아둔 BGM 에셋 활용 참고)
|개인|오하준|P176 | Integrated testing on Interaction |12.08|12.09| 2 | 낮음 | 드론의 상호작용 대상이 화면 가운데에 와야 함을 테스트하기 위해, 노트북 물체를 이동시켜 상호작용 가능 메시지 뜨는 걸로 Integrated 테스트

<br/>

### Pair 2 

|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|박세현|P93 | UI Test (2) Ingame UI |12.16.|12.16.| 1 |높음| 인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행합니다.
|개인|박세현|P96 | Mission Test (2) Map2 Mission 1,2 |12.16.|12.16.| 1 |낮음| 맵2 미션 1,2 수행 플레이 테스트를 진행합니다.
|개인|이민재|P98 | Mission Test (3) Map2 Mission 3 |12.16.|12.16.| 1 |중간| 맵2 미션 3 수행 플레이 테스트를 진행합니다.
|개인|이민재|P99 | Mission Test (4) Map2 Mission 4 |12.16.|12.16.| 1 |높음| 맵2 미션 4 수행 플레이 테스트를 진행합니다.
|PP|-|P156 | Refactoring (1) Robot Contoller Script |12.12.|12.12.| 3 | 낮음 | 로봇컨트롤러 스크립트가 자세별로 나뉘어진 부분을 하나로 통합. 원래 상속받은 개체에 집어넣는 형태로 동작 구현 겹치는 부분 넣어 수정.
|PP|-|P160 | Debugging (3) Map mission select & Restart |12.12.|12.12.| 3 | 높음 | 맵 선택 화면에서 특정 미션을 클릭하거나, 혹은 특정 미션 수행 중 게임 오버가 되었을 때, 전체 게임의 초기 지점이 아닌 해당 미션의 초기 시작점에서 재시작하며, 인게임 미션 UI도 해당 미션부터 재시작하는 것으로 조정한다.
|PP|-|P162 | Debugging (5) Map Clear Handling |12.13.|12.13.|1 | 높음 | 튜토리얼 맵, 메인 맵의 미션이 모두 완료되면 맵 클리어 UI 를 정상적으로 디스플레이, 작동합니다.
|PP|-|P163 | Debugging (6) Main Map UI Deletion during Interaction |12.13.|12.13.| 3 | 낮음 | 메인 맵 노트북 상호작용 미션 시, F키를 통한 상호작용 진행 중 상태일 때, F키 안내 UI를 비롯한 전체 UI가 사라지지 않음 해결.
|PP|-|P164 | Debugging (7) Main Map Escape Condition |12.13.|12.13.|1 | 중간 | 탈출 루트에 대해 명확히 Rive 문구를 수정해, 플레이어가 게임의 의도대로 탈출 경로 이동하도록 변경.
|PP|-|P166 | Escape BGM Implementation |12.16.|12.16.|2 | 낮음 | 메인맵 마지막 탈출 미션 수행 시 긴박함을 높이기 위해 청각적 효과를 제공합니다. 이를 위해, 탈출 미션 시작(서버실 상호작용 완료) 시 BGM이 긴박한 배경음악으로 변경됩니다. 해당 음악은 탈출 미션 성공(맵 클리어) 시 종료되며 원래 BGM을 다시 재생시킵니다.
|PP|-|P168 | Export (1) Research and Test |12.11.|12.11.| 2 | 높음 | 어떤 형태로 Export해서 데모를 제공할 지 미리 리서치하여 Export 가이드라인 및 형식 등을 정의합니다. 또한, 미리 현재의 게임 상태를 기준으로 Export를 시험 삼아 진행합니다.
|PP|-|P169 | Export (2) Export and Build |12.16.|12.16.| 2 | 높음 | 최종적으로 제출할 게임 산출물을 Export하여 제작합니다. 

<br/>

-------------------------

<br/>

# 12/05 (Thu) Meeting
## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|오하준|P158 | Debugging (1) Mac Environment Error |12.04|12.06| 4 | 높음 | Mac 환경 내에서 현재 구현물 확인 불가 이슈. 스프린트3 페어2 브랜치 구현물을 페어1에서 받아서 실행하려고 할 때, MapV2 오픈 시 무한 로딩 이슈가 발생함을 확인. 스크럼 미팅 진행 중 확인해본 결과 현재 PC 플랫폼 차이 및 Rive 관련 이슈 의심 중. 소요 시간 초과 시 미해결로 간주하고 안정적으로 스프린트 운영하기 위해 백로그 할당 조정
|개인|편예빈|P165 | Debugging (8) Initial Screen Typing Animation |12.05|12.07|2 | 낮음 | 게임 초기 시작화면에서 다른 기능 구현 내용과의 충돌로 기존 타이핑 애니메이션이 작동하지 않아 다시 작동되도록 수정 필요.

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
12월 8일까지 작업 계획 없음

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 5일 21시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 12.04. 페어1 건의에 따라 백로그 분리 신설 진행
    * 분리 대상: P159 Debugging (2) Tutorial UI Revision
        * 기존 명세: 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키). 상호작용 후 시선 아래 이동에 대한 시선 변동 수정.
        * 명세 변경: "상호작용 후 시선 아래 이동에 대한 시선 변동 수정."을 상기 명세에서 제거, 다른 백로그로 분리해 진행
        * 변경 사유: [예빈님과 페어로 할 작업 논의하던 중에 P159의 다른 작업은 예빈님 작업하셨던 거라 혼자하실 수 있을 것 같은데 그 중에서 상호작용 후 시선 아래 이동에 대한 시선 변동 수정 작업은 현재 원인 파악부터 해야 하고 같이 하는게 효율이 좋은 작업일 것 같다는 생각이 들어 이 작업만 페어로 하는 건 어떨까 하는 의견이 나왔습니다.](https://2024fallswppimo.slack.com/archives/C07JFNUNN4B/p1733321134548099)
        * P159 변경 내용: 
            * 변경된 명세: 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키).
            * 소요 시간 변경: 8 -> 6 (우선순위는 높음으로 유지)
    * 신설 백로그: P154 Debugging (2-1) Tutorial UI Revision - Interaction Sight Error
        * 명세: 상호작용 후 시선 아래 이동에 대한 시선 변동 수정.
        * 소요 시간: 2, 우선순위: 높음
* (오하준님) P158 작업 현황 및 계획 공유
    * 현재 12월 4일 시작 계획이나 프로그래밍 로그 확인 불가
        * 로그 더 빈번히 작업하기로 협의함
    * 12월 4일 밤부터 틈틈히 하고 있는데, 현재 3시간 정도 소요해서 작업해 원인 파악함
    * 카메라 컴포넌트에 Rive Script에서 Command Buffer를 추가로 달아 오류가 발생하는 듯함. 
        * Mac과 Windows 플랫폼별 그래픽 관련 사양 차이로 오류가 발생하는 것으로 추정.
        * 원인은 파악되었으나, 고치기는 어려운 원인으로 파악됨. 
        * 튜토리얼 관련 작업만 하고, 튜토리얼 작업 커밋 시에는 해당 파일 제외하고 커밋하도록 진행. 
* (편예빈님) P165 작업 현황 및 계획 공유
    * 현재 12월 5일 시작 계획이나 프로그래밍 로그 확인 불가
        * 로그 더 빈번히 작업하기로 협의함
    * 작업 내용 공유: 거의 다 마무리했으나, 그걸 변경함으로써 이전 작업들과 문제 일으키지는 않는지 확인 예정

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 5일 21시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 지난 킥오프 때 테스트 관련 백로그 취지 이야기한 것과 다르게 테스트 백로그를 가장 먼저 진행
    * P93, 96, 98, 99를 Export 백로그(P169) 직전에 해야 할 것으로 보이는데 일정 수정 관련 논의 요청
        * 일정 계획 과정에서 월요일, 16일까지 작업이 완료되어야 할 것으로 예상함.
        * 16일 월요일로 일정 수정 완료

<br/>

## 기타 논의 필요 사항
* 노트북 대여 및 개발 환경 마련 상황 공유
    * 대여 비용 & 1회 7일 가능한 것으로 절차 번거로움 등 고려해 대여 미진행하고, 문제 있는 부분 주석 처리해서 맥으로 튜토리얼 작업 진행 예정

<br/>

## 미팅 사진
![image](https://github.com/user-attachments/assets/fa795d3f-10ac-447a-af47-b5fe3fc25520)
![image](https://github.com/user-attachments/assets/0d1ce2d6-9176-47e2-b131-f69ce4e592e4)

<br/>



-------------------------

<br/>

# 12/07 (Sat) Meeting
## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|오하준|P158 | Debugging (1) Mac Environment Error |12.04|12.06| 4 | 높음 | Mac 환경 내에서 현재 구현물 확인 불가 이슈. 스프린트3 페어2 브랜치 구현물을 페어1에서 받아서 실행하려고 할 때, MapV2 오픈 시 무한 로딩 이슈가 발생함을 확인. 스크럼 미팅 진행 중 확인해본 결과 현재 PC 플랫폼 차이 및 Rive 관련 이슈 의심 중. 소요 시간 초과 시 미해결로 간주하고 안정적으로 스프린트 운영하기 위해 백로그 할당 조정
|개인|편예빈|P159 | Debugging (2) Tutorial UI Revision |12.07|12.13| 6 | 높음 | 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키). 
|개인|편예빈|P165 | Debugging (8) Initial Screen Typing Animation |12.05|12.07|2 | 낮음 | 게임 초기 시작화면에서 다른 기능 구현 내용과의 충돌로 기존 타이핑 애니메이션이 작동하지 않아 다시 작동되도록 수정 필요.

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
12월 11일까지 작업 계획 없음

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 7일 21시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* P158 작업 완료된 것으로 확인됨 - 오하준님 재확인 및 추가 코멘트 있는지 확인 진행
    * 추가 코멘트 없음. 
* P165 작업 완료된 것으로 확인됨 - 편예빈님 재확인 및 추가 코멘트 있는지 확인 진행
    * 추가 검토 결과 수정 추가 사항 없어 백로그 완료 관련 신규 PR 및 내비게이터 리뷰 필요
    * PR 오늘 주석 달아서 올릴 예정
        * 하준님 리뷰 내일 오후 중에 예정
            * PM 테스트 및 머지는 그 직후 ASAP으로 
* P159 Debugging (2) Tutorial UI Revision 편예빈님 12월 7일 작업 착수 계획
    * 현재 시점 프로그래밍 로그 확인 불가: 진행 상황 확인 필요
    * 확인 결과 오늘까지인 과제 때문에 오늘 작업 시작 못할 듯
        * 내일 밤이나 월요일 중에 시작할 예정이나 끝내는 일정은 변경 없을 계획. (이미 일정 계획 수립 때에 해당 변동성 반영해 길게 잡음)

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 7일 21시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 별도 논의 필요 내용 없음

<br/>

## 기타 논의 필요 사항
* 금번 P165 머지 과정에서 정한 신규 규칙
    * 백로그를 온전히 완성하지 않은 PR이라면, 내비게이터 리뷰 없이, PM이 잘 열리는지 (게임 플레이가 돌아는 가는지)만 확인하고 머지.
    * 백로그를 온전히 완성한 PR이라면, 내비게이터 리뷰 및 테스트를 진행하고 PM 테스트
        * 단, 백로그를 완성했을 때 올리는 PR은 리뷰어의 편의를 위해, 해당 백로그 구현 내용이 어느 파일 어디에 해당하는지 히스토리를 종합하여 정리 전달하기
* (오하준님) 테스팅 관련해서 12월 11일에 추가할 테스트 관련 백로그 추가 아이디어
    * 드론의 상호작용 대상이 화면 가운데에 와야 함을 테스트하기 위해, 노트북 물체를 이동시켜 상호작용 가능 메시지 뜨는 걸로 Integrated 테스트
        * 백로그 추가 편성 요청에 따라 관련 백로그 신설: 소요 시간 2, 우선 순위 낮음 12.8 ~ 12.9 작업 계획. 

<br/>

## 미팅 사진
![image](https://github.com/user-attachments/assets/9aa484aa-5e52-4ebe-bc69-8df18c9660db)
![image](https://github.com/user-attachments/assets/708b2d0e-84c5-4e44-b975-6ab7be9e1b62)

<br/>


-------------------------

<br/>

# 12/09 (Mon) Meeting
## 테스팅 관련 수업 내용 (from PM)
### 12/09 (Mon) Testing Week 8
* Test coverage and code quality metrics
    * Software Quality Assurance
        * Write sufficient test code
        * Keep the code quality high
    * How Much Testing?
        * Bad: “Until time to ship”
        * A bit better: code-to-test ratio
            * 1.2 ~ 1.5: reasonable
            * Often much higher for production systems
        * Better question: “how thorough is my testing?”
            * Formal methods
            * Coverage measurement
            * We focus on the latter (though the former is useful for mission-critical systems)
    * How Much Code Quality?
    * Test Coverage Metrics
        * Code-to-test ratio <= 1:2
            * Formula = lines of test / lines of code
            * 2 or higher for many production systems
        * Test coverage (statement) 90% or more
            * Formula = (# statements executed by tests) / (# total statements)
            * Coverage = % of covered code of total available code
            * Types based on coverage unit
                * C0: every statement (line of code)
                * C1: every branch
                * C1+ every subexpression in conditional
                * C2: every path
        * Testing Methods for High Coverage
            * Equivalence testing
            * Boundary testing
            * Control-flow testing
            * State-based testing
    * Code Quality Metrics
        * Assignment-Branch-Condition score (ABC score) <20 per method
            * A: # of assignments or variables changed (state change)
            * B: # of branches (different execution paths)
            * C: # of conditions (different execution paths)
        * Cyclomatic complexity <10 per method
            * CC = E - N + 2P
                * E = # of edges: between 2 consecutive commands
                * N = # of nodes: indivisible groups of commands
                * P = # of connected components: connected subgraph not part of another subgraph (usually 1)
* Testing in development process
    * Test-Driven Development (TDD)
        * Process
            * Write test that specifies desired behavior
            * Run test (test will fail)
            * Write code that makes the test pass
            * Refactor code to improve readability and structure (test must always pass)
    * Continuous Integration (CI) and Continuous Development (CD)
        * Developers work on separate branches
        * Individual work is integrated into a single main branch
        * CI system automatically builds and tests the entire system

<br/>

## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|오하준|P95 | Mission Test (1) Tutorial |12.09.|12.16.| 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.
|PP|-|P157 | Refactoring (2) Interaction Manager |12.09.|12.09.| 1 | 낮음 | Interaction Manager를 당초 설계 Singleton 패턴 적용했다가 수정되며 코드가 혼잡해져 정리를 진행
|개인|편예빈|P159 | Debugging (2) Tutorial UI Revision |12.07|12.13| 6 | 높음 | 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키). 
|PP|-|P154 | Debugging (2-1) Tutorial UI Revision - Interaction Sight Error |12.09.|12.09.| 2 | 높음 | 상호작용 후 시선 아래 이동에 대한 시선 변동 수정.
|개인|오하준|P161 | Debugging (4) Tutorial Last Interaction Error |12.08|12.09| 2.5 | 높음 | 튜토리얼 미션 수행 과정에서 마지막 미션인 컴퓨터 상호작용(2번째 상호작용)이 작동하지 않아 마지막 미션 클리어 및 맵 클리어가 되지 않는 오류 해결.
|개인|오하준|P167 | Initial Screen & Map Select Screen BGM |12.08|12.09|1.5 | 낮음 | 게임 시작화면, 맵 선택 화면용 BGM을 추가하기. 이를 통해 기존에 아무런 소리가 나지 않으니 굉장히 심심하게 느껴지는 부분을 보완해 게임성을 높임. (예빈님이 이전에 찾아둔 BGM 에셋 활용 참고)
|개인|오하준|P176 | Integrated testing on Interaction |12.08|12.09| 2 | 낮음 | 드론의 상호작용 대상이 화면 가운데에 와야 함을 테스트하기 위해, 노트북 물체를 이동시켜 상호작용 가능 메시지 뜨는 걸로 Integrated 테스트

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
12월 11일까지 작업 계획 없음

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 9일 16시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* P157, 161, 167, 176의 경우 기존 계획과 합치하게 작업 완료 확인
* P95 Mission Test (1) Tutorial 12월 9일 시작 계획, 일정 계획이 길게 잡혀 있음 - 오하준님 일정 계획 근거 및 현황 확인 필요
    * 일정 계획 근거: 
    * 현황 확인
* P159 Debugging (2) Tutorial UI Revision 0.3시간 작업 확인 - 편예빈님 작업 현황 확인 필요
    * 일정 변동 필요성 확인: 
    * 작업 현황 확인: 
* P154 Debugging (2-1) Tutorial UI Revision - Interaction Sight Error 0.25시간 작업 확인  - 페어 현황 확인 필요
    * 프로그래밍 백로그 상 자동으로 디버깅 완료되었다는 설명 확인
    * 오류 원인 및 개선 경위에 대한 구체적인 설명 확인
    * 우선 기존 PR 테스트, 머지 과정에서 해당 오류를 인식하고 플레이 테스트 진행하진 않았지만, 튜토리얼 맵 내 테스트 과정에서는 해당 오류 발생하지 않았음. 
        * 메인맵 대상 플레이 테스트도 본 아젠다 세팅 과정에서 추가 진행해본 결과, 해당 오류 발생하지 않음을 메인맵 1층 노트북 상호작용에서 확인. 
        * 따라서 자동 완료 처리 진행 예정.
<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 9일 16시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 별도 논의 필요 내용 없음

<br/>

## 기타 논의 필요 사항
* 입력

<br/>

## 미팅 사진

<br/>


-------------------------

<br/>

# 12/12 (Thu) Meeting
## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 OO일까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 입력

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 OO일까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 입력

<br/>

## 기타 논의 필요 사항
* 입력

<br/>

## 미팅 사진

<br/>


-------------------------

<br/>

# 12/14 (Sat) Meeting
## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 OO일까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 입력

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 OO일까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 입력

<br/>

## 기타 논의 필요 사항
* 입력

<br/>

## 미팅 사진


<br/>