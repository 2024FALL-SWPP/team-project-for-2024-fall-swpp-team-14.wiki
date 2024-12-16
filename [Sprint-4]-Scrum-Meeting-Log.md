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
|개인|편예빈|P177 | Unit testing on tutorial UI space key trigger |12.13|12.14| 3 | 낮음 | 튜토리얼 맵에서 스페이스 키를 눌렀을 때 제대로 다음 나레이션으로 진행되는지 확인한다 (narrationInt 가 올라가는지 확인)

<br/>

### Pair 2 

|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|박세현|P93 | UI Test (2) Ingame UI |12.16.|12.17.| 1 |높음| 인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행합니다.
|개인|박세현|P96 | Mission Test (2) Map2 Mission 1,2 |12.16.|12.17.| 1 |낮음| 맵2 미션 1,2 수행 플레이 테스트를 진행합니다.
|개인|이민재|P98 | Mission Test (3) Map2 Mission 3 |12.16.|12.17.| 1 |중간| 맵2 미션 3 수행 플레이 테스트를 진행합니다.
|개인|이민재|P99 | Mission Test (4) Map2 Mission 4 |12.16.|12.17.| 1 |높음| 맵2 미션 4 수행 플레이 테스트를 진행합니다.
|PP|-|P156 | Refactoring (1) Robot Contoller Script |12.12.|12.12.| 3 | 낮음 | 로봇컨트롤러 스크립트가 자세별로 나뉘어진 부분을 하나로 통합. 원래 상속받은 개체에 집어넣는 형태로 동작 구현 겹치는 부분 넣어 수정.
|PP|-|P160 | Debugging (3) Map mission select & Restart |12.12.|12.12.| 3 | 높음 | 맵 선택 화면에서 특정 미션을 클릭하거나, 혹은 특정 미션 수행 중 게임 오버가 되었을 때, 전체 게임의 초기 지점이 아닌 해당 미션의 초기 시작점에서 재시작하며, 인게임 미션 UI도 해당 미션부터 재시작하는 것으로 조정한다.
|PP|-|P162 | Debugging (5) Map Clear Handling |12.13.|12.13.|1 | 높음 | 튜토리얼 맵, 메인 맵의 미션이 모두 완료되면 맵 클리어 UI 를 정상적으로 디스플레이, 작동합니다.
|PP|-|P163 | Debugging (6) Main Map UI Deletion during Interaction |12.13.|12.13.| 3 | 낮음 | 메인 맵 노트북 상호작용 미션 시, F키를 통한 상호작용 진행 중 상태일 때, F키 안내 UI를 비롯한 전체 UI가 사라지지 않음 해결.
|PP|-|P164 | Debugging (7) Main Map Escape Condition |12.13.|12.13.|1 | 중간 | 탈출 루트에 대해 명확히 Rive 문구를 수정해, 플레이어가 게임의 의도대로 탈출 경로 이동하도록 변경.
|PP|-|P166 | Escape BGM Implementation |12.16.|12.16.|2 | 낮음 | 메인맵 마지막 탈출 미션 수행 시 긴박함을 높이기 위해 청각적 효과를 제공합니다. 이를 위해, 탈출 미션 시작(서버실 상호작용 완료) 시 BGM이 긴박한 배경음악으로 변경됩니다. 해당 음악은 탈출 미션 성공(맵 클리어) 시 종료되며 원래 BGM을 다시 재생시킵니다.
|PP|-|P168 | Export (1) Research and Test |12.11.|12.11.| 2 | 높음 | 어떤 형태로 Export해서 데모를 제공할 지 미리 리서치하여 Export 가이드라인 및 형식 등을 정의합니다. 또한, 미리 현재의 게임 상태를 기준으로 Export를 시험 삼아 진행합니다.
|PP|-|P169 | Export (2) Export and Build |12.17.|12.17.| 2 | 높음 | 최종적으로 제출할 게임 산출물을 Export하여 제작합니다. 
|PP|-|P178 | Unit testing on Map initialization |12.16.|12.16.| 2 | 낮음 | 특정 지점 시작/재시작 시 드론 위치 의 설정이 정확하게 되는지 확인
|PP|-|P179 | Integrated testing on Exiting |12.16.|12.16.| 3 | 낮음 | 메인 맵의 종료 후 메인 메뉴로 돌아가서 다시 게임을 실행하는 상황을 가정, 음악과 UI가 정상적으로 출력되는지 확인
|개인|이민재|P182 | Debugging (8) NPC Robot Death Sound in Main Map |12.16.|12.17.| 1 |높음| [최종 플레이 테스트 중에 확인된 버그](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#issuecomment-2545520742)인, 맵2(메인맵)에서 적NPC 죽음 효과음 미재생 버그를 해소합니다. 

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
* "매뉴얼 테스트의 경우에도 해당하는 유저 스토리와 실제 실행 결과를 정리해서 제출하면 좋을 것."
* Test coverage and code quality metrics
    * Software Quality Assurance
        * Write sufficient test code
        * Keep the code quality high
    * How Much Testing? 테스트 방법에 대한 단계별 분류
        * Bad: “Until time to ship” 출시 전 계속 테스트
        * A bit better: code-to-test ratio 정량적 지표 활용
            * 1.2 ~ 1.5: reasonable (경험적 적정 수치)
                * (테스트 코드 양과 구현 코드 양 사이의 비율) 
                * (테스트 양이 구현 코드 대비 x배. 테스트 코드가 구현 코드보다 많아야.)
            * Often much higher for production systems
        * Better question: “how thorough is my testing?”
            * Formal methods: 프로그램 검증. Formal Verification. 
            * Coverage measurement: Cover의 단위에 따라 다소 상이. 
            * We focus on the latter (though the former is useful for mission-critical systems)
    * How Much Code Quality? 코드 퀄리티
        * 페어 프로그래밍 및 타인의 코드 리뷰 계속 받아보기
            * 코드 리뷰의 목적, 원하는 것을 명확히 하고, 리뷰 대상을 최소화해야 좋은 리뷰.
        * 어떻게 코드 퀄리티를 정량적으로 측정하는가?
            * ABC 스코어, Cyclomatic Complexity
    * Test Coverage Metrics
        * Code-to-test ratio <= 1:2
            * Formula = lines of test / lines of code (테스트 코드 / 내가 쓴 코드 라인 수)
            * 2 or higher for many production systems
            * 테스트 코드와 구현 코드의 포매팅이 동일하다는 기준. 
        * Test coverage (statement) 90% or more
            * 테스트 코드가 구현 로직의 얼만큼 커버하는가
            * Statement Coverage Formula = (# statements executed by tests) / (# total statements)
                * 특정 라인이 실행되었는가 실행되지 않았는가를 기준으로 구분해 비율 측정
            * Coverage = % of covered code of total available code
                * 앞선 Statement Coverage를 넘어서...
            * Types based on coverage unit
                * C0: every statement (line of code)
                * C1: every branch (분기 기준)
                * C1+ every subexpression in conditional (조건문 기준)
                * C2: every path (가능한 모든 Path 기준)
            * 테스트 케이스의 커버리지 확인
                * C0: 3줄 / 5줄 = 60%
                * C1: 1개 분기 중 True만 커버 = 50% (여러 분기의 경우 평균으로 구함)
                * C1+: 분기 내 여러 조건까지 고려 - 각 조건을 고려 = 100% (개별적으로 TF 다 나왔는지)
                    * 언어별, 컴파일러별로 상이할 수 있어 기준 확인 필요.
                * C2: 2 경로 중 1가지만 커버해 50%
        * Testing Methods for High Coverage
            * Equivalence testing
                * 검사 범위를 동등하게 나눈다. 논리적으로 동등한 것들을 하나씩 뽑아 테스트 케이스를 만든다.
            * Boundary testing
                * 엣지 케이스 위주의 테스트 케이스 설정.
            * Control-flow testing
                * 프로그램의 경로를 테스트 케이스가 최대한 많이 커버할 수 있도록 그려보며 설정. 
                * Unit 테스트처럼 테스트 범위가 작으면 가능하겠지만, 큰 기능일수록 매우 힘듦.
            * State-based testing
                * 게임에서 유용할 수 있는 테스트 방법
                * 특정 상태가 되게 설정한 후 테스트를 각각 진행. 
                * State Diagram 기반 모든 상태에 대해 테스트 케이스를 작성.
    * Code Quality Metrics (코드 퀄리티 관련 정량 지표)
        * 가독성, 사람이 이해하기 쉬운 코드인가
        * 직접 프로젝트에서 measure해보기를 권장.
        * Assignment-Branch-Condition score (ABC score) < 20 per method
            * A: # of assignments or variables changed (state change)
            * B: # of branches (different execution paths)
                * 조건문 아래에 실제로 실행이 되는 문구를 b로 판단하고, 조건 if문 줄 자체는 C로 인식.
            * C: # of conditions (different execution paths)
            * norm 평균 구하기: (A**2 + B**2 + C**2)**(0.5)
                * 왜 Sum을 사용하지 않았나? 한 종류에 편중된 것은 특히 더 안좋다는 맥락 및 의도.
        * Cyclomatic complexity < 10 per method
            * Control Flow Path를 그려놓았을 때
                * Logical한 Block과 분기를 통한 화살표 처리...
            * CC = E - N + 2P
                * E = # of edges: between 2 consecutive commands
                * N = # of nodes: indivisible groups of commands
                * P = # of connected components: connected subgraph not part of another subgraph (usually 1)
            * E를 더하는 이유: Edge, 분기가 많으면 복잡 
            * N을 빼는 이유: 일렬로 연결되어 있다면 단순하니 괜찮다

* Testing in development process
    * Test-Driven Development (TDD) 테스트 기반 개발
        * Process: 코드를 쓰기 전 테스트부터 쓰는 방법론. (기능에서 동작해야 하는 테스트 케이스를 우선 구현)
            * Write test that specifies desired behavior
            * Run test (test will fail): 테스트를 잘 써야 코드도 잘 쓰게 됨. 
            * Write code that makes the test pass
            * Refactor code to improve readability and structure (test must always pass)
        * 테스트 케이스를 쓰기 쉬운 경우 사용하기 적합
            * 인터페이스에 대한 작동이 아닌 적합성, 편의성은 실제 유저를 involve시키지 않는 한 테스트 어려움
    * Continuous Integration (CI) and Continuous Development (CD)
        * Continuous Integration (CI)
            * main 브랜치는 잘 작동함을 보장해야 하고, 신규 개발은 별도 브랜치에서 해야 하는데, 각각의 작업자가 서로 각자의 작업을 하다 한번에 커밋 및 머지를 하려하면, 동일 부분을 건드렸을 때 Conflict가 발생하기 쉬우므로, 그런 과정을 최대한 자주 하자는 의미. 최대한 딜레이 없이 커밋 및 머지하기. 
            * Developers work on separate branches
            * Individual work is integrated into a single main branch
            * CI system automatically builds and tests the entire system
                * 빌드가 잘 되는지, 추가된 부분을 포함해 테스트를 진행 후 머지.
        * Continuous Delivery / Deployment (CD)
            * 실제 유저에게 어떻게 개발 구현 내용을 전달하는가
            * 자동으로 테스트를 진행해 유저에게 전달까지 완료 시키는 자동화.
                * 일부 수동 작업이 포함되면 Delivery, 완전 자동화까지 이뤄내면 Deployment
                * 큰 팀이나 게임 프로젝트의 경우 Deployment, 즉 완전 자동화를 이루기는 어렵다. 
                    * 수동 테스트, 유저 테스트가 필수적이기 때문.

<br/>

### 12/09 (Mon) Refactoring Week 13
* "exe나 Web으로 플레이 가능 형태 파일을 export하기"
* Refactoring
    * A change made to the internal structure of software to make it easier to understand and cheaper to modify without changing its observable behavior 
        * 리팩토링은 기능을 수정해서는 안된다. 본래 구현 내용이 통과한 것과 동일하게 테스트를 통과해야 한다.
    * Refactoring is for an economic purpose, not for moral reasons
        * 기능 개발의 재사용성 향상 및 가독성 향상을 통한 생산성 향상, 이익 및 시장 평판의 향상.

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
    * 일정 계획 근거: 12월 9일에 이르게 개발 완료되면 테스트할 생각이었음. 
    * 현황 확인: 현재 테스트 불가하니 튜토리얼 작업 마무리되면 진행 예정. 
* P159 Debugging (2) Tutorial UI Revision 0.3시간 작업 확인 - 편예빈님 작업 현황 확인 필요
    * 일정 변동 필요성 확인: 따로 없음. 
    * 작업 현황 확인: 이후에 추가로 로그 작성해 1.75시간 더 작업함. 
        * 기능 구현은 완료했으나 협의가 필요한 부분이 있어 금번 미팅 이후 마무리 가능. 
* P154 Debugging (2-1) Tutorial UI Revision - Interaction Sight Error 0.25시간 작업 확인  - 페어 현황 확인 필요
    * 프로그래밍 백로그 상 자동으로 디버깅 완료되었다는 설명 확인
    * 우선 기존 PR 테스트, 머지 과정에서 해당 오류를 인식하고 플레이 테스트 진행하진 않았지만, 튜토리얼 맵 내 테스트 과정에서는 해당 오류 발생하지 않았음. 
        * 메인맵 대상 플레이 테스트도 본 아젠다 세팅 과정에서 추가 진행해본 결과, 해당 오류 발생하지 않음을 메인맵 1층 노트북 상호작용에서 확인. 
        * 따라서 자동 완료 처리 진행 예정.

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 9일 16시 20분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* 별도 논의 필요 내용 없음

<br/>

## 기타 논의 필요 사항
* (편에빈님) 메인 맵 미션 문구 관련 사이즈 문의 - 튜토리얼과 일치시키기 위한 확인 협의 작업
    * Rive 파일 자체는 그대로 사용함. Rive 아트보드 사이즈 그대로 활용됨. 
    * 미션의 경우 예빈님이 아트보드 자체를 수정(글씨 크기 정도도 수정)해서 통일성 이슈 확인됨
    * 통일성이 크게 저해되는 정도는 아니라 예빈님이 튜토리얼에 구현한 그대로 유지. 

<br/>

## 미팅 사진
![image](https://github.com/user-attachments/assets/5fe2e4e5-bc1f-40a1-9b60-11232a016978)

<br/>


-------------------------

<br/>

# 12/12 (Thu) Meeting
### 12/11 (Wed) Refactoring Week 13
* When to Refactor?
    * Rule of Three: 3번 이상 반복되는 경우 재사용이 가능하게 변경
    * Preparatory refactoring: 신규 개발 전 기존 코드 사용성 개선용 리팩토링
    * Comprehension refactoring: 타인의 코드를 이해하기 위한 리팩토링(위험)
    * Litter-pickup refactoring: 비효율성 개선용 리팩토링. 기능 개발과 동시 진행 시 위험.
* When Not to Refactor
    * Even though it is complicated, you are using it like an external API (black box)
        * 남의 코드는 깊게 이해할 생각이 아니면 웬만하면 바꾸지 않는 것이 좋다
    * When it is easier to rewrite rather than refactor
        * 뜯어서 재조립하기보다 처음부터 쓰는 게 더 빠를 때
* Refactoring and Software Architecture (SKIP)
* Refactoring and Testing (SKIP)
* Code Smells: 코드에서 보이는 좋지 않은 징조
    * Duplicated Code: 재사용 가능하도록 반복 부분을 하나의 함수로
    * Long Function: 하나에 기능 구현체를 다 때려 넣은 함수 (재사용성 및 가독성 낮음)
    * Global Data: public static 변수는 외부에서 접근 가능. 수정용 함수 외에 접근 허용해 버그 발생 가능.
    * Mutable Data: private한 변수를 설정해도 외부에서 변경/접근 가능하게 허용해 위험. 외부 수정 불가하게 Wrapper로 싸서 return시켜야.
    * Shotgun Surgery: 하나를 수정하니 그 관련된 여러 개를 다 고쳐야 하는 상황. 
    * Feature Envy: 한 클래스의 범위를 넘어서는 접근 범위를 가지게 되는 경우. (적정 선이 주관적, 모호함)
    * Data Clumps: argument가 항상 set로 같이 다니고 많다면, 묶어서 class를 만들어 단순화하자.
    * Primitive Obsession: 과도하게 primitive class 사용에만 집중하고 있지는 않은지, 새로운 클래스를 만들어 사용성을 개선해볼 수는 없는지.
    * Large Class: 한 클래스에 다 때려넣지 말고 쪼개자 (유지보수 용이, 단순함 유지)

* Refactoring Approaches
    * Basic Methods: 기본 방법
        * Basic methods involve making small, incremental changes to code that make it clearer and more efficient
            * Extract method: 복잡한 부분을 따로 떼어내 분리해 새로운 메서드로. 재사용성, 가독성 높이기.
            * Inline method: 너무 간단한, 의미 없는 메서드가 많을 경우 지우고 하나로 통합하기.
            * Extract variable: 복잡하고 긴 서술을 하나의 새로운 변수로 할당해 재사용성, 가독성 높이기. 
            * Inline variable: 지나치게 간단한 경우 굳이 변수를 따로 선언할 필요 없이 하나로 통합하기.
            * Split phase: 큰 하나의 기능을 분리해 각각을 함수화하고 이를 부르는 식으로 재구성.
    * Encapsulation (OOP 관련)
        * Encapsulation enhances abstraction by hiding the internal state and shields direct access from external accesses
            * Encapsulate variable: 외부 접근 가능성에 대한 명확한 정의 및 접근 방법(함수) 정의.
            * Encapsulate collection: (상동) unmodifiableList Wrapper 등을 활용 가능.
            * Replace primitive with object: 상태 등을 String과 같은 primitive 대신 맞춤 클래스 만들어 추상화.
            * Replace parameter with query: 예시를 보면, discount 요율이 고정되느냐에 따라 필요성 달라짐에 유의.
            * Extract class: Credentials와 같이 속성이 달라 보이는 신규 class를 따로 추가 정의
            * Combine functions into class: 같은 구현 내용들이 있으면 독립적인 여러 함수들로 분리되어 있을 필요 업싱, 한 클래스로 통합. 
    * Moving Features
        * Moving features focuses on moving non-aligned features around to maintain a clean separation of concerns
            * Move method: 클래스에 맞게 메서드를 할당. 맥락 상 메서드의 위치에 대한 고민 필요.
            * Move field: 클래스에 맞게 Field를 할당. 맥락 상 Field의 위치에 대한 고민 필요.
            * Split loop: 한 Loop에서 동시에 계산하면 혼동이 되니 (효율이 저하되더라도) 가독성 위해 분리하자.
            * Replace loop with pipeline: 불필요한 Loop 대신 stream 등을 활용해 한 줄로 깔끔하게 표현.
    * Organizing Data
        * Organizing data makes data more coherent and easier to manage, improving maintainability
            * Introduce parameter object: 자주 묶여 다니는 경우 하나의 클래스로 묶어 인스턴스로 넘기기
            * Split variable: 생략된 내용을 따로 변수를 할당해 수식의 의미를 표현해 가독성을 높인다.
            * Replace derived variable with query: 변동 가능한 변수가 잘못 고정 선언되지 않도록, 항상 올바르게 업데이트된 값을 가져올 수 있게, 변수가 아닌 쿼리 형태로 변경.
            * Change reference to value: 변동 가능성 없는 변수라면 final로 선언을 해두기
    * Simplifying Conditional Logic: 브랜치 관련 리팩토링
        * Simplifying conditional logic makes conditions simple and explicit
            * Decompose conditional: 복잡한 조건문 및 서술을 모두 다 함수로 정의해 이름만으로 이해가 되도록.
            * Consolidate conditional expression: 불필요하게 분리된 조건 확인을 한번에 합쳐 표현하기.
            * Replace nested conditional with guard clauses: 조건 미해당시 아무것도 하지 않는 경우, 안되는 조건을 먼저 체크해 바로 리턴시키로, 나머지를 들여쓰기 없이 정리하기.
            * Replace conditional with polymorphism: 상위 클래스 선언 및 하위클래스별 정의를 통한 분리 구현 (OOP)
    * Dealing with Inheritances
        * Inheritance promotes code reuse but may lead to a hierarchy that's hard to understand
        * The following methods clarify inheritance structures
            * Pull up field/method: 하위 클래스가 공동으로 가진 건 상위 클래스로 옮기기.
            * Push down field/method: 하위 클래스 개별 속성에 해당하는 경우 상위 클래스에서 하위로 내리기.
            * Extract superclass: 구현 중에 두 클래스가 묶일 수 있어 보이면 슈퍼클래스를 만들어 통합.
            * Collapse hierarchy: 지저분하게 남은 껍데기 과감하게 지우기.

<br/>

## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|편예빈|P159 | Debugging (2) Tutorial UI Revision |12.07|12.13| 6 | 높음 | 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키). 

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|PP|-|P156 | Refactoring (1) Robot Contoller Script |12.12.|12.12.| 3 | 낮음 | 로봇컨트롤러 스크립트가 자세별로 나뉘어진 부분을 하나로 통합. 원래 상속받은 개체에 집어넣는 형태로 동작 구현 겹치는 부분 넣어 수정.
|PP|-|P160 | Debugging (3) Map mission select & Restart |12.12.|12.12.| 3 | 높음 | 맵 선택 화면에서 특정 미션을 클릭하거나, 혹은 특정 미션 수행 중 게임 오버가 되었을 때, 전체 게임의 초기 지점이 아닌 해당 미션의 초기 시작점에서 재시작하며, 인게임 미션 UI도 해당 미션부터 재시작하는 것으로 조정한다.
|PP|-|P168 | Export (1) Research and Test |12.11.|12.11.| 2 | 높음 | 어떤 형태로 Export해서 데모를 제공할 지 미리 리서치하여 Export 가이드라인 및 형식 등을 정의합니다. 또한, 미리 현재의 게임 상태를 기준으로 Export를 시험 삼아 진행합니다.
|PP|-|P178 | Unit testing on Map initialization |12.16.|12.16.| 2 | 낮음 | 특정 지점 시작/재시작 시 드론 위치 의 설정이 정확하게 되는지 확인

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 12일 21시까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* [PR 48번 Fix. P159 tutorial UI Revision](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/48)
    * 페어2 테스트 완료
    * 현재 파악된 추가 버그 관련 수정 계획
        * 버그: 튜토리얼맵 내 내레이션 빨리 스킵 시 문이 열리지 않는 문제
            * 튜토리얼 맵 첫번째 문은 해소됨을 확인 (박세현 님)
            * 로봇 처치 전 문 열림 버그 새로이 발생 (박세현 님)
        * 관련 계획: 버그 해소 완료
    * 오하준님 금일 중 리뷰 작성 예정이었으나 21시까지 리뷰 미작성해 PM 테스트, 머지 대기 중
        * 오하준님 내비게이션 리뷰 상세 작성 일정: 오늘 내로 바로 보강 예정
    * PR 48 & 49 머지 순서 조율
        * PR48번 우선 진행.

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 12일 21시까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* [PR 49번 Fix. Fix: P156, P160, P178 - Refactoring, Map mission select, restart and Unit Test](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49)
    * 내비게이션 상세 리뷰 진행 일정: 내일 오후 정도로 예상 (밤/저녁으로는 늦춰질 가능성 있음)
* P168 관련 Export 리서치 결론 exe 산출에 대한 맥 환경 관련 논의
    * 버그 잡는 공수 + web 상에서 돌리기엔 게임이 무겁다는 이슈
    * 세현님 맥북에서도 exe 파일 실행해보았는지? X
    * 맥에서 와인보틀러로 exe 파일 구동만 추가 확인 필요
        * 일요일 중에 시도 예정
* P178 유닛 테스팅 관련 계획일정보다 우선 진행한 이유
    * P160 연관 태스크라 미리 먼저 진행
* 테스팅 관련 일정 조정 - 16일 할당 태스크 과다
    * Final Export(P169) + 실제 플레이 테스트 관련 4개 (P93, 96, 98, 99) 일정을 17일로 옮기기
    * P169의 경우 시작일, 종료일 모두 17일로 변경
    * P93, 96, 98, 99는 종료일만 17일 변경
<br/>

## 기타 논의 필요 사항
* 12월 11일 테스팅 관련 백로그 추가
    * 추가 배경
        * [지난 스프린트 3 리뷰 미팅 때 12/11까지 테스팅 관련 아이템 아이디에이션 진행하기로 계획](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Sprint-Review-Meeting#%EC%83%88%EB%A1%9C%EC%9D%B4-%EA%B3%A0%EB%A0%A4%ED%95%A0-%EB%82%B4%EC%9A%A9)
        * [지난 스프린트 4 킥오프 때 관련 일정 재확인 및 확정 진행](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-4%EB%B6%80%ED%84%B0-%EC%B6%94%EA%B0%80%EB%90%98%EB%8A%94-%EB%82%B4%EC%9A%A9)
    * 페어 1
        * 태스크 백로그 제목: Unit testing on tutorial UI space key trigger
            * 백로그 예상 소요 시간: 3시간 (여유있게)
            * 백로그 예상 착수일: 13일
            * 백로그 예상 종료일: 14일
            * 백로그 설명: 튜토리얼 맵에서 스페이스 키를 눌렀을 때 제대로 다음 나레이션으로 진행되는지 확인한다 (narrationInt 가 올라가는지 확인)
            * 백로그 우선순위: 낮음
    * 페어 2
        * Unit testing on Map initialization
            * 예상 소요 시간: 2시간
            * 예상 착수/종료일: 16일
            * 백로그 설명: 특정 지점 시작/재시작 시 드론 위치 의 설정이 정확하게 되는지 확인
            * 백로그 우선순위: 낮음
        * Integrated testing on Exiting
            * 예상 소요 시간: 3시간
            * 예상 착수/종료일: 16일
            * 백로그 설명: 메인 맵의 종료 후 메인 메뉴로 돌아가서 다시 게임을 실행하는 상황을 가정, 음악과 UI가 정상적으로 출력되는지 확인
            * 백로그 우선순위: 낮음
* 브랜치 관련 머지 이슈 재발생
    * 박세현님 슬랙: ["진행 중인 작업이 RiveAnimationManager를 필요로 하는 관계로 branch를 main이 아닌 fix/tutorial-ui-2 branch에서 복사하여 사용하도록 하겠습니다."](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1733989378776209?thread_ts=1733917423.347569&cid=C07R3BZ8GUU)
    * 머지 관련 제안: 앞으로 머지 진행 중에는 기록 보존을 위해 브랜치 삭제 하지 않는 방향으로 진행. 
* Tutorial Mission 3를 선택하면 문이 열리지 않는 현상
    * 박세현님 슬랙: ["P160 진행하면서 발견한 사항입니다. Tutorial Mission 3를 선택하면 문이 열리지 않는 현상이 발생합니다. 이는 어제 comment한 사항과 동일한 현상인데, 수정이 필요해 보입니다."](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1733994051727729)
        * 해결: DataTransfer.skiptoTutorial3일 때 setNarrationInt를 강제로 14가 아닌 15에서 시작하게 하여 해당 문제 해결

<br/>

## 미팅 사진
![image](https://github.com/user-attachments/assets/538c238e-f2eb-4727-a3b4-d2d5ebf1482f)
![image](https://github.com/user-attachments/assets/cf6c8dd3-8d24-47ef-b0f2-61233ce5bbe3)

<br/>


-------------------------

<br/>

# 12/14 (Sat) Meeting
## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|편예빈|P92 | UI Test (1) Screen UI |12.13|12.14| 1 |낮음| 게임 화면 (초기, 메뉴, 게임 오버, 스테이지/맵 클리어 등) UI에 대한 테스트를 진행합니다.
|개인|오하준|P95 | Mission Test (1) Tutorial |12.09.|12.16.| 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.
|개인|편예빈|P177 | Unit testing on tutorial UI space key trigger |12.13|12.14| 3 | 낮음 | 튜토리얼 맵에서 스페이스 키를 눌렀을 때 제대로 다음 나레이션으로 진행되는지 확인한다 (narrationInt 가 올라가는지 확인)

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|PP|-|P162 | Debugging (5) Map Clear Handling |12.13.|12.13.|1 | 높음 | 튜토리얼 맵, 메인 맵의 미션이 모두 완료되면 맵 클리어 UI 를 정상적으로 디스플레이, 작동합니다.
|PP|-|P163 | Debugging (6) Main Map UI Deletion during Interaction |12.13.|12.13.| 3 | 낮음 | 메인 맵 노트북 상호작용 미션 시, F키를 통한 상호작용 진행 중 상태일 때, F키 안내 UI를 비롯한 전체 UI가 사라지지 않음 해결.
|PP|-|P164 | Debugging (7) Main Map Escape Condition |12.13.|12.13.|1 | 중간 | 탈출 루트에 대해 명확히 Rive 문구를 수정해, 플레이어가 게임의 의도대로 탈출 경로 이동하도록 변경.

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 14일 21시 30분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* P92, 95 테스트 일정의 경우 페어2 개발 미완에 따른 연기로 지연된 것으로 파악
* P177 금일 종료 계획이나 아직 1시간 작업만 진행해 작업 중인 것으로 확인
    * 작업 완료 계획 확인: 오늘 밤 안에 종료 예정
    * 오하준님 리뷰 예정: 내일 중 진행 예정

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 14일 21시 30분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* P162, 163, 164 관련 작업 계획이나 로그 작성 확인 불가 및 작업 내용 확인 불가
    * 어제 작업할 계획이었으나, 2명 모두 과제가 있어서 개발 작업을 하지 못함. 
    * 내일 작업 착수 계획임. 
    * 본래 금요일 작업 예정, 일요일 작업 미진행 예정이었으나, 일정 변동에 따라 금요일 작업 내용을 일요일에 진행하기로 결정
        * 따라서 일시적 작업 계획 지연일 뿐, 전체 완료 일정에 영향 없음. 

<br/>

## 기타 논의 필요 사항
* MAC .app export 후 정상 구동 테스트 (내일 중 진행)
    * 업로드한 .app 압축 .tar 파일: [구글 드라이브 Export 폴더 내 업로드](https://drive.google.com/file/d/1S6wc4bT56eeYoKkMwygjS19f2o5H62Bh/view?usp=drive_link)
    * 참고 가이드 1: https://discussions.unity.com/t/mac-unity-build-from-a-pc-not-opening-on-mac/803627/48
    * 참고 가이드 2: https://issuetracker.unity3d.com/issues/macos-builds-now-contain-a-quarantine-attribute?page=1#comments
* 다음 미팅 일정: 
    * 기존 계획: 12/16 월요일 스프린트 리뷰 미팅 (밤10시)
    * 추가 스크럼 미팅 필요성 및 스프린트 리뷰 미팅 연기 필요성 확인
    * 잠정 계획
        * 12.16 월요일에는 기존 리뷰 미팅 대신 스크럼 미팅을 밤 10시에 진행. 
        * (발표 후 리뷰 진행 허용): 12/19 목요일 밤 10시 (예빈님 개인 일정 확인에 따라 시간 변동 있음)
        * (발표 후 리뷰 진행 불허): 12/18 수요일 오후 4시

<br/>

## 미팅 사진
![image](https://github.com/user-attachments/assets/30c160d8-83e3-436c-a7ab-9b440eb8a6dd)
![image](https://github.com/user-attachments/assets/1d12fca4-991c-44a9-868d-0d73cdb2dca3)

<br/>

-------------------------

<br/>

# 12/16 (Mon) Meeting
## 참고용 페어별 백로그
### Pair 1 (오하준, 편예빈) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|편예빈|P92 | UI Test (1) Screen UI |12.13|12.14| 1 |낮음| 게임 화면 (초기, 메뉴, 게임 오버, 스테이지/맵 클리어 등) UI에 대한 테스트를 진행합니다.
|개인|오하준|P95 | Mission Test (1) Tutorial |12.09.|12.16.| 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.

<br/>

### Pair 2 (박세현, 이민재) 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|박세현|P93 | UI Test (2) Ingame UI |12.16.|12.17.| 1 |높음| 인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행합니다.
|개인|박세현|P96 | Mission Test (2) Map2 Mission 1,2 |12.16.|12.17.| 1 |낮음| 맵2 미션 1,2 수행 플레이 테스트를 진행합니다.
|개인|이민재|P98 | Mission Test (3) Map2 Mission 3 |12.16.|12.17.| 1 |중간| 맵2 미션 3 수행 플레이 테스트를 진행합니다.
|개인|이민재|P99 | Mission Test (4) Map2 Mission 4 |12.16.|12.17.| 1 |높음| 맵2 미션 4 수행 플레이 테스트를 진행합니다.
|PP|-|P169 | Export (2) Export and Build |12.17.|12.17.| 2 | 높음 | 최종적으로 제출할 게임 산출물을 Export하여 제작합니다.

<br/>

## Pair 1 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 16일 21시 30분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* Export 완료되었으므로 구글 드라이브 exe 기준 테스팅 진행 필요

<br/>

## Pair 2 작업 내용 공유
> 미팅 사전 확인을 통해 본 문서에 추가한 사전 일정 계획 및 16일 21시 30분까지의 작업로그 확인 완료. 하기 불릿 포인트로 확인 필요 사항 작성함. <br/>
* P162 ~ 166 PR 확인 완료
    * 문 열리지 않음 이슈 페어1 테스트에서 확인
        *  [SMI Number 가 이상하게 작동하는 것이 원인으로 파악](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1734337304615009) 및 해소 완료
    * P179 Integrated Testing도 한 PR로 추가함에 따라 Testing 관련 코멘트 추가 필요
        * 세현님이 내일 중으로 작업 예정
* Export 업로드 확인 완료 - 테스팅 진행 필요
    * 윈도우 보유자: 윈도우 내 실행 및 확인을 통한 테스팅 아이템 진행 및 슬랙 공유 & 프로그래밍 로그 작성
    * 맥북 보유자: exe 실행 환경 갖추고 테스트 진행
* 적NPC 소리 안들리는 이슈: 민재님이 개인 작업으로 금일 밤 중에 진행
    * 백로그 신설 (P182 Debugging (8) NPC Robot Death Sound in Main Map 소요 시간 1, 우선순위 높음)

<br/>

## 기타 논의 필요 사항
* 스프린트 리뷰 미팅 일정: 
    * (발표 후 리뷰 진행 허용): 12/19 목요일 밤 11시

* 발표 내용 준비 (1) 개발 과정 중 가장 어려웠던 점

|팀원|개발 과정 중 가장 어려웠던 점|
|:-:|:-------------------------|
|박세현| 남의 코드 보기 - 페어 내에서 리뷰하거나, 다른 페어 작업 코드 보는 것을 포함해서, 남의 코드를 보는 데에서 문제가 시작됐다고 생각함. 본인이 짜지 않은 코드를 보는 순간 내용 뿐만 아니라 코드 작성 의도를 곡해할 여지가 주석 등에도 불구하고 생기기 때문에, 거기서부터 개발이 꼬여나가다가, 어느 순간 코드가 많이 길어지면서 타인의 코드를 잘못 이해한 부분이 여러 영향을 줄 때가 있었음. 결국에는 스크럼 회의 및 잦은 소통, 공유를 통해 상호 간 의도 파악을 빈번히 하는 것의 중요성을 깨달음. 
|오하준| 랩 시간에 배우지 않은 Unity 관련 기능 도입 과정에서 짧은 스프린트 기간 안에 배우고 적용까지 마무리하는 게 쉽지 않았다.  
|이민재| 원래 존재한다는 사실도 몰랐던 개념을 써야 하는 것이 힘들었다 - Unity에서 어떤 물체를 이동하는 구현을 예로 들자면, 이는 Unity만의 구현 방식이지, 머릿속에 내가 생각하는 방식과 Unity의 방식이 다르면 무용 지물이듯, Unity의 틀에 사고 방식을 맞추는 게 힘들었다. 
|정현준| 프로젝트 관리 관점에서 구성원들에게 적정량의 태스크 배분이 제일 어려웠음. 각자 상황도 다르고, 실행 속도도 차이가 있고, 형평성도 고려해야 하고, 완성도도 고려해야 해서, 복합적으로 의사결정을 하는 게 어려웠다. 
|편예빈| 깃헙, Unity, 디자인 패턴, 테스팅 등 다 모르는 상태에서 시작해서, 새로운 것에 적응하는 데에 시간이 걸리는 편인데 맨땅에 헤딩한다는 느낌이 들었다. 또한, 협력을 통한 팀프로젝트 개발이 처음이라 컨벤션에 맞춰 협업하는 게 낯설었다. 

<br/>

* 발표 내용 준비 (2) 다시 게임을 개발한다면 무엇을 더 잘할 수 있을지

|팀원|다시 게임을 개발한다면 무엇을 더 잘할 수 있을지|
|:-:|:------------------------------------------|
|박세현| 환경 상에서 무엇이 가능하고 무엇이 불가한지를 익히게 되어, 범용적으로 사용 가능한 코드 구현을 더 잘 할 수 있을 것. + 순차적 구현 과정에서 디자인 패턴을 끼워 맞추는 게 아니라, 초기 설계부터 디자인 패턴 등을 고려해 게임 완성 후의 측면에서 코드의 역할을 고려해 구현해 코드를 더 깔끔하게, 버그 적게 구현할 수 있으리라 생각.
|오하준| 어떤 게임이 나올지 예상이 되지 않았던 프로젝트 초기와 달리 지금은 결과를 직접 테스트해보며 게임에서 무엇이 더 중요할지(효과음의 중요성, 사소한 로직의 낮은 중요도) 더 잘 이해해서, 다시 한다면 우선순위 선정을 더 잘 할 수 있을 것. 
|이민재| 내가 생각한 것을 바로 Unity로 구현할 수 있게 됨(하나하나 찾으며 생각을 수정할 필요가 줄었음) - 기능 구현을 더 Unity에 맞춰 잘 할 수 있을 것. 
|정현준| 조금 더 일정 배분이나 소요 시간 측정 관련 팀 내 협업을 더 체계화하고 분담해서 더 현실과 예측의 괴리를 줄일 수 있지 않을까 생각. 
|편예빈| (1) Unity에서 무엇이 가능하고 무엇이 하기 어려운지 더 잘 알게 되어 더 Unity에 적합한 아이디어를 생각할 수 있었을 것 같고, 소요 시간도 더 잘 측정할 수 있었을 것 같음. (2) 협력 시에 더 꼼꼼히 체크하고 더 소통을 잘 할 수 있을 것이라 생각. 

<br/>

* 발표 내용 준비 (3) 기타 하고싶은 말 / 소감

|팀원|기타 하고싶은 말 / 소감|
|:-:|:---------------------|
|박세현| 처음에는 게임을 진짜 완성해낼 수 있으리라 생각치 않았고 막막했는데, 다 같이 열심히 해서 게임다운 게임을 만들어낸 것 같아 뿌듯하다. 
|오하준| Unity 경험 및 코드 협업 경험이 적었음에도, 두달 동안 서로 소통해가며 괜찮은 결과물을 만들어낸 것 같아 좋았음. 다들 고생하셨습니다~
|이민재| 처음에 막막했던 게 하나 둘씩 해결 방법을 찾아가는 과정이 쌓여서, 완성된 모습을 보니 뿌듯하다. 
|정현준| 상용 소프트웨어 개발 관리만 하다가 게임 개발 관리를 처음 해봤는데, 스프린트가 내내 디버깅의 지옥이었던 것 같아서, 개발해주신 분들에게 감사드립니다.~
|편예빈| 프로젝트를 하며 뿌듯했던 부분도 있고, 죄송한 부분도 많고, 배운 것도 많아, 얻어 가는 게 많은 경험이었던 것 같다. 

<br/>

## 미팅 사진
![image](https://github.com/user-attachments/assets/6a3322ab-9565-4dc2-8024-877bc791d216)
![image](https://github.com/user-attachments/assets/852fa232-d9e4-4035-a14f-6eeacba15100)

<br/>