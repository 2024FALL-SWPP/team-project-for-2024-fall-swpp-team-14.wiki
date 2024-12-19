> 12.19. 오후 11시 비대면으로 진행되었습니다. 

# 이번 스프린트의 작업 내용 회고
## 이번 스프린트에서 작업한 백로그
![image](https://github.com/user-attachments/assets/a9988cf2-f45c-4105-a7e5-34324301c2c9)
![image](https://github.com/user-attachments/assets/ccb5f9ee-e72c-4292-874c-5be6a0d487f1)
2024.12.19. 09:00 [스케줄 관리 스프레드시트 캡처 내용](https://docs.google.com/spreadsheets/d/1gqXlHN1e2AbBgPFLfBjoNnpK1d-hxinXr4fRwoZFYCg/edit?gid=1533464390#gid=1533464390&range=A136)

<br/>

## 이번 스프린트를 진행하며 잘 된 부분
| 팀원명 | 의견 | 
|:------:|:----|
박세현| 
이민재| 
오하준| 
정현준| 
편예빈| 

<br/>


## 이번 스프린트를 진행하며 잘 안된 부분
| 팀원명 | 의견 | 
|:------:|:----|
박세현| 
이민재| 
오하준| 
정현준| 
편예빈| 

<br/>

## 상기 사항을 기반으로 다음에 다시 개발한다면 어떤 것들을 개선할 수 있을까
* 

<br/>

---------------------------------

<br/>

# 프로덕트 백로그 우선순위 조정기록
## 스프린트 킥오프 당시 백로그
### Pair 1 (편예빈, 오하준)
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P92 | UI Test (1) Screen UI | 1 |낮음| 게임 화면 (초기, 메뉴, 게임 오버, 스테이지/맵 클리어 등) UI에 대한 테스트를 진행합니다.
P95 | Mission Test (1) Tutorial | 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.
P157 | Refactoring (2) Interaction Manager | 1 | 낮음 | Interaction Manager를 당초 설계 Singleton 패턴 적용했다가 수정되며 코드가 혼잡해져 정리를 진행
P158 | Debugging (1) Mac Environment Error | 4 | 높음 | Mac 환경 내에서 현재 구현물 확인 불가 이슈. 스프린트3 페어2 브랜치 구현물을 페어1에서 받아서 실행하려고 할 때, MapV2 오픈 시 무한 로딩 이슈가 발생함을 확인. 스크럼 미팅 진행 중 확인해본 결과 현재 PC 플랫폼 차이 및 Rive 관련 이슈 의심 중. 소요 시간 초과 시 미해결로 간주하고 안정적으로 스프린트 운영하기 위해 백로그 할당 조정
P159 | Debugging (2) Tutorial UI Revision | 8 | 높음 | 튜토리얼 UI 내 Alert Bar 미구현 이슈 - Rive 파일이 아닌, 일반 이미지 파일로 Alert Bar를 불러와서 UI에 붙이고, 말로써만 경보 단계 서술을 튜토리얼 UI에서 제공하는 형태로 대체 제공. 내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키). 상호작용 후 시선 아래 이동에 대한 시선 변동 수정.
P161 | Debugging (4) Tutorial Last Interaction Error | 2.5 | 높음 | 튜토리얼 미션 수행 과정에서 마지막 미션인 컴퓨터 상호작용(2번째 상호작용)이 작동하지 않아 마지막 미션 클리어 및 맵 클리어가 되지 않는 오류 해결.
P165 | Debugging (8) Initial Screen Typing Animation |2 | 낮음 | 게임 초기 시작화면에서 다른 기능 구현 내용과의 충돌로 기존 타이핑 애니메이션이 작동하지 않아 다시 작동되도록 수정 필요.
P167 | Initial Screen & Map Select Screen BGM |1.5 | 낮음 | 게임 시작화면, 맵 선택 화면용 BGM을 추가하기. 이를 통해 기존에 아무런 소리가 나지 않으니 굉장히 심심하게 느껴지는 부분을 보완해 게임성을 높임. (예빈님이 이전에 찾아둔 BGM 에셋 활용 참고)

<br/>

### Pair 2 (박세현, 이민재)
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P93 | UI Test (2) Ingame UI | 1 |높음| 인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행합니다.
P96 | Mission Test (2) Map2 Mission 1,2 | 1 |낮음| 맵2 미션 1,2 수행 플레이 테스트를 진행합니다.
P98 | Mission Test (3) Map2 Mission 3 | 1 |중간| 맵2 미션 3 수행 플레이 테스트를 진행합니다.
P99 | Mission Test (4) Map2 Mission 4 | 1 |높음| 맵2 미션 4 수행 플레이 테스트를 진행합니다.
P156 | Refactoring (1) Robot Contoller Script | 3 | 낮음 | 로봇컨트롤러 스크립트가 자세별로 나뉘어진 부분을 하나로 통합. 원래 상속받은 개체에 집어넣는 형태로 동작 구현 겹치는 부분 넣어 수정.
P160 | Debugging (3) Map mission select & Restart | 3 | 높음 | 맵 선택 화면에서 특정 미션을 클릭하거나, 혹은 특정 미션 수행 중 게임 오버가 되었을 때, 전체 게임의 초기 지점이 아닌 해당 미션의 초기 시작점에서 재시작하며, 인게임 미션 UI도 해당 미션부터 재시작하는 것으로 조정한다.
P162 | Debugging (5) Map Clear Handling |1 | 높음 | 튜토리얼 맵, 메인 맵의 미션이 모두 완료되면 맵 클리어 UI 를 정상적으로 디스플레이, 작동합니다.
P163 | Debugging (6) Main Map UI Deletion during Interaction | 3 | 낮음 | 메인 맵 노트북 상호작용 미션 시, F키를 통한 상호작용 진행 중 상태일 때, F키 안내 UI를 비롯한 전체 UI가 사라지지 않음 해결.
P164 | Debugging (7) Main Map Escape Condition |1 | 중간 | 탈출 루트에 대해 명확히 Rive 문구를 수정해, 플레이어가 게임의 의도대로 탈출 경로 이동하도록 변경.
P166 | Escape BGM Implementation |2 | 낮음 | 메인맵 마지막 탈출 미션 수행 시 긴박함을 높이기 위해 청각적 효과를 제공합니다. 이를 위해, 탈출 미션 시작(서버실 상호작용 완료) 시 BGM이 긴박한 배경음악으로 변경됩니다. 해당 음악은 탈출 미션 성공(맵 클리어) 시 종료되며 원래 BGM을 다시 재생시킵니다.
P168 | Export (1) Research and Test | 2 | 높음 | 어떤 형태로 Export해서 데모를 제공할 지 미리 리서치하여 Export 가이드라인 및 형식 등을 정의합니다. 또한, 미리 현재의 게임 상태를 기준으로 Export를 시험 삼아 진행합니다.
P169 | Export (2) Export and Build | 2 | 높음 | 최종적으로 제출할 게임 산출물을 Export하여 제작합니다. 

<br/>

## 스프린트 진행 중 백로그 조정 사항
### 신규 태스크 신설
* P154 Debugging (2-1) Tutorial UI Revision - Interaction Sight Error 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 2 / 높음
    * 태스크 내용: 상호작용 후 시선 아래 이동에 대한 시선 변동 수정.
    * 태스크 추가 시점: [12월 5일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#pair-1-%EC%9E%91%EC%97%85-%EB%82%B4%EC%9A%A9-%EA%B3%B5%EC%9C%A0)
    * 태스크 추가 사유: [예빈님과 페어로 할 작업 논의하던 중에 P159의 다른 작업은 예빈님 작업하셨던 거라 혼자하실 수 있을 것 같은데 그 중에서 상호작용 후 시선 아래 이동에 대한 시선 변동 수정 작업은 현재 원인 파악부터 해야 하고 같이 하는게 효율이 좋은 작업일 것 같다는 생각이 들어 이 작업만 페어로 하는 건 어떨까 하는 의견이 나왔음.](https://2024fallswppimo.slack.com/archives/C07JFNUNN4B/p1733321134548099) 해당 페어 논의 기반으로 기존 P159의 명세를 축소해 예빈님 개인 작업으로 두고, 페어 작업이 필요한 명세만 분리해 P154 신설.
* P176 Integrated testing on Interaction 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 2 / 낮음
    * 태스크 내용: 드론의 상호작용 대상이 화면 가운데에 와야 함을 테스트하기 위해, 노트북 물체를 이동시켜 상호작용 가능 메시지 뜨는 걸로 Integrated 테스트
    * 태스크 추가 시점: 
        * [스프린트4 킥오프 시점](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#%EC%9C%A0%EC%9D%98%EC%82%AC%ED%95%AD-%EC%95%88%EB%82%B4)에 12월 11일까지, 각 페어가 테스팅 태스크의 내용을 기획하여 제출하기로 함.
        * 해당 태스크 기획은 [12월 07일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-1) 때, 기한보다 앞서 먼저 태스크 내용을 기획해 제출하여 이르게 신설함. 
    * 태스크 추가 사유: 스프린트 상 각 페어별 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 필수적으로 수행하도록 태스크 할당. 
* P177 Unit testing on tutorial UI space key trigger 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 3 / 낮음
    * 태스크 내용: 튜토리얼 맵에서 스페이스 키를 눌렀을 때 제대로 다음 나레이션으로 진행되는지 확인한다 (narrationInt 가 올라가는지 확인)
    * 태스크 추가 시점: 
        * [스프린트4 킥오프 시점](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#%EC%9C%A0%EC%9D%98%EC%82%AC%ED%95%AD-%EC%95%88%EB%82%B4)에 12월 11일까지, 각 페어가 테스팅 태스크의 내용을 기획하여 제출하기로 함.
        * 해당 태스크 기획은 [12월 11일 슬랙](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1733904112401179)을 통해 수합되어 반영됨.
    * 태스크 추가 사유: 스프린트 상 각 페어별 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 필수적으로 수행하도록 태스크 할당. 
* P178 Unit testing on Map initialization 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 2 / 낮음
    * 태스크 내용: 특정 지점 시작/재시작 시 드론 위치 의 설정이 정확하게 되는지 확인
    * 태스크 추가 시점: 
        * [스프린트4 킥오프 시점](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#%EC%9C%A0%EC%9D%98%EC%82%AC%ED%95%AD-%EC%95%88%EB%82%B4)에 12월 11일까지, 각 페어가 테스팅 태스크의 내용을 기획하여 제출하기로 함.
        * 해당 태스크 기획은 [12월 11일 슬랙](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1733904112401179)을 통해 수합되어 반영됨.
    * 태스크 추가 사유: 스프린트 상 각 페어별 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 필수적으로 수행하도록 태스크 할당. 
* P179 Integrated testing on Exiting 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 3 / 낮음
    * 태스크 내용: 메인 맵의 종료 후 메인 메뉴로 돌아가서 다시 게임을 실행하는 상황을 가정, 음악과 UI가 정상적으로 출력되는지 확인
    * 태스크 추가 시점: 
        * [스프린트4 킥오프 시점](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#%EC%9C%A0%EC%9D%98%EC%82%AC%ED%95%AD-%EC%95%88%EB%82%B4)에 12월 11일까지, 각 페어가 테스팅 태스크의 내용을 기획하여 제출하기로 함.
        * 해당 태스크 기획은 [12월 11일 슬랙](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1733904112401179)을 통해 수합되어 반영됨.
    * 태스크 추가 사유: 스프린트 상 각 페어별 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 필수적으로 수행하도록 태스크 할당. 
* P182 Debugging (8) NPC Robot Death Sound in Main Map 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 1 / 높음
    * 태스크 내용: [최종 플레이 테스트 중에 확인된 버그](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#issuecomment-2545520742)인, 맵2(메인맵)에서 적NPC 죽음 효과음 미재생 버그를 해소합니다.
    * 태스크 추가 시점: [12월 16일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#pair-2-%EC%9E%91%EC%97%85-%EB%82%B4%EC%9A%A9-%EA%B3%B5%EC%9C%A0-5)
    * 태스크 추가 사유: [Feat/Fix: P162, P163, P164, P166 - UI Fixes, Audio now changes in main map mission 3 #51 PR의 PM의 최종 엔드-투-엔드 플레이 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51)에서 오류가 발견되어, 이에 대해 급하게 새로이 대응하기 위한 백로그 신설해 태스크 할당. 

<br/>

### 우선순위 조정
* 금번 스프린트 내에 기존부터 있던 백로그의 중도 우선순위 변경은 진행되지 않음. 

<br/>

### 소요 시간 조정
* P159 Debugging (2) Tutorial UI Revision 소요 시간 8 -> 6
    * 소요 시간 조정 시점: [12월 5일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#pair-1-%EC%9E%91%EC%97%85-%EB%82%B4%EC%9A%A9-%EA%B3%B5%EC%9C%A0)
    * 소요 시간 조정 사유: [예빈님과 페어로 할 작업 논의하던 중에 P159의 다른 작업은 예빈님 작업하셨던 거라 혼자하실 수 있을 것 같은데 그 중에서 상호작용 후 시선 아래 이동에 대한 시선 변동 수정 작업은 현재 원인 파악부터 해야 하고 같이 하는게 효율이 좋은 작업일 것 같다는 생각이 들어 이 작업만 페어로 하는 건 어떨까 하는 의견이 나왔음.](https://2024fallswppimo.slack.com/archives/C07JFNUNN4B/p1733321134548099) 해당 페어 논의 기반으로 기존 P159의 명세를 축소해 예빈님 개인 작업으로 두고, 페어 작업이 필요한 명세만 분리해 P154 신설.

<br/>

## 스프린트 회고 시점의 조정된 백로그
### Pair 1 백로그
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

### Pair 2 백로그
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

---------------------------------

<br/>

# 미팅 기록


<br/>
