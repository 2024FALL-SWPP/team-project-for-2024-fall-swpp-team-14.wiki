> 12.04. 오후 6시 비대면으로 진행되었습니다. 

# 이번 스프린트의 작업 내용 회고
## 이번 스프린트에서 작업한 백로그
![image](https://github.com/user-attachments/assets/bb803b22-8197-4b66-b278-6abed5073b9d)
![image](https://github.com/user-attachments/assets/f14db6e4-2e49-421b-a329-3b6a576b02d3)
2024.12.04. 15:00 [스케줄 관리 스프레드시트 캡처 내용](https://docs.google.com/spreadsheets/d/1gqXlHN1e2AbBgPFLfBjoNnpK1d-hxinXr4fRwoZFYCg/edit?gid=1533464390#gid=1533464390&range=A93)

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

## 상기 사항을 기반으로 개선할 방향 및 규칙
* 개선 사항 입력

<br/>

---------------------------------

<br/>

# 프로덕트 백로그 우선순위 조정기록
## 스프린트 킥오프 당시 백로그
### Pair 1 (편예빈, 오하준)
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P74 | UI Implementation (1) Game Initial Screen | 3.5 |중간| 게임 초기 화면을 구현합니다. 게임 구동 시 우선 초기 화면으로 진입합니다. 초기 화면의 안내에 따라 아무 키나 누르면 메뉴 화면으로 이동합니다. 
P75 | UI Implementation (2) Game Menu Screen | 2.5 |중간| 메뉴 화면에서 맵과 그 하위 미션을 선택합니다. 맵을 선택하는 화면은, 게임 내에 각 맵의 위치를 표기하는 지도를 기반으로 해당 위치를 클릭하는 방식으로 맵 선택이 작동합니다. 해당 맵 및 미션을 선택하면, 해당 맵, 해당 미션의 시작점에 초기 상태로 진입하여 인게임 화면을 전환됩니다. 클리어 완료 미션은 클리어하지 않은 미션과 구분되게 시각화되도록 합니다. 
P76 | UI Implementation (4) Game Over Screen | 1.5 |낮음| 플레이어 드론 개체의 잔여 HP가 0 이하로 감소할 경우 인게임 카메라는 유지하되, 인게임 UI는 사라지고 게임이 종료됨을 안내하는 UI가 제공됩니다. 게임 종료 UI에는 미션 다시 도전하기 버튼, 메뉴 화면으로 돌아가기 버튼을 제공합니다. 미션 다시 도전하기 버튼 클릭 시 현재 수행하던 미션을 초기 상태에서 (인게임 UI가 다시 표시되며) 재시작하게 합니다. 메뉴 화면으로 돌아가기 선택 시 맵에서 벗어나 메뉴 화면으로 이동합니다. 
P78 | UI Implementation (6) Map Clear Screen | 1.5 |낮음| 플레이어가 현재 수행하던 미션을 성공했을 경우, 그 미션이 해당 맵의 최종 미션일 때, 인게임 카메라는 유지하되, 인게임 UI는 사라지고 맵 클리어를 안내하는 UI가 제공됩니다. 맵 클리어 UI에는 메뉴 화면으로 돌아가기 버튼을 제공합니다. 메뉴 화면으로 돌아가기 선택 시 맵에서 벗어나 메뉴 화면으로 이동합니다. 
P83 | UI Implementation (7) Tutorial Mission UI | 8 |높음| 튜토리얼 맵 선택 시, 해당 맵의 최종 미션이 아니라면, 스테이지 클리어 화면을 활용하지 않고, 스테이지를 클리어(미션을 성공)할 때마다, 인게임 UI가 가리지 않는 적정 위치(화면 중앙 상단)에 현재 미션을 클리어했음을 안내하며, 다음 미션을 수행하도록 독려하는 텍스트 문구 형태와, 미션 성공 효과음을 제공하는 형태의 간소화된 UI를 제공합니다. (인게임 UI 좌측 상단 미션 부분은 적절히 업데이트가 병행되어야 합니다.) + 이미지 등을 활용해 사용자 편의성을 높입니다. 
P131 | NPC Firing Sound | 1 | 낮음 | 적NPC가 발사체를 발사할 때에 효과음을 추가합니다. 드론의 발사 소리와 조금 다르게 톤이 다른 발사 소리로 구현합니다.
P132 | Debugging (1) Interaction Wrong Input Handling | 1.5 | 중간 | [PR16에서 확인된, 상호작용 진행 시 비밀번호를 잘못 입력한 경우, 이를 초기화하지 못하는 버그를 해결합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2482122031) 4자리 이상의 입력이 들어오면, 더이상 입력을 받지 않도록 수정합니다. 또한, 비밀번호 입력 안내 문구를 추가하고, backspace를 통한 삭제 및 ESC를 통한 상호작용 화면 탈출 관련 안내를 제공합니다. 
P136 | Debugging (2) Laser Dot Damage Implementation | 1 | 중간 | [PR16에서 확인된, 레이저 장애물을 드론이 접촉할 때, 소량의 지속 데미지(도트 데미지)가 드론에 가해지도록 수정합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2482213943)
P137 | Drone HP Deduction Sound | 1 | 낮음 | 드론의 HP가 감소할 때, 효과음을 발생시킵니다. 효과음은 금속이 부딪치는 소리 위주로 찾아 적용합니다. (작업자의 재량에 맡겨 후보를 슬랙에 공유해주세요.)
P138 | Drone Death Implementation | 1.5 | 낮음 | 플레이어 드론 개체의 잔여 HP가 0 이하로 감소할 경우 드론에 적절한 효과음, 파티클 효과, 애니메이션(중력 켜기) 등을 부여하여 드론이 파괴되었음을 시각화합니다. (드론을 사라지도록 하지는 않습니다.)

<br/>

### Pair 2 (박세현, 이민재)
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P73 | Enemy Implementation (4) Stage 3 Evacuation | 3 |높음| 메인 맵의 서버실 내 서버와의 상호작용 행위 이후 일정 시간 경과 시 메인 맵 전체의 모든 적NPC가 플레이어 드론 개체를 향해 계속 이동하도록 합니다. 또한, 적 NPC의 이동이 강제되기 시작되는 시점에, 시각적, 청각적(사이렌 효과음) 효과를 통해 사용자가 현재 탈출해야 하는 급박한 상황에 놓였음을 인지시킵니다. 
P77 | UI Implementation (5) Stage Clear Screen | 1.5 |낮음| 플레이어가 현재 수행하던 미션을 성공했을 경우, 그 미션이 해당 맵의 최종 미션이 아닐 때, 인게임 카메라는 유지하되, 스테이지 클리어를 안내하는 UI가 제공됩니다. 해당 UI는, P79에서 구현한 미션 옆에 체크박스에 해당 미션이 완수되었을 때 체크 표시가 추가되고, 해당 미션에서 다음 미션으로 전환되는 시각 효과를 구현합니다. 
P79 | UI Implementation (3.1) In-game screen mission | 2 |높음| 인게임 화면의 좌측 상단에 현재 수행하고 있는 미션을 글 형태로 디스플레이합니다. 
P80 | UI Implementation (3.2) In-game screen alert stage | 1.5 |높음| 인게임 화면의 우측 상단에 경보 단계를 표기합니다. 현재 들어와 있는 맵의 전체 적 NPC를 대상으로 경보 단계의 최댓값을 표기합니다. 
P81 | UI Implementation (3.3) In-game screen HP | 1.5 |높음| 인게임 화면의 우측 상단에 HP를 표기합니다. 플레이어 드론 개체의 최대 HP, 현재 HP 등의 정보를 제공합니다. 체력바의 형태를 사용합니다.
P82 | UI Implementation (3.4) In-game screen left ammo | 1.5 |높음| 인게임 화면의 우측 하단에 잔여 탄알 수를 표기합니다. 플레이어 드론 개체의 잔여 탄알 수, 최대 탄알 수를 표기합니다. 플레이어의 발사체 발사 공격 메커니즘 및 장전 메커니즘과 연동된 정보입니다.
P121 | Tutorial Map Update (NPC implementation application) | 1.5 | 중간 | 튜토리얼 맵에 적 NPC 구현 내용을 반영합니다. 이를 바탕으로 튜토리얼 맵의 오브젝트 배치를 조정합니다.
P130 | NPC Firing Direction Change Animation | 3 | 낮음 | 적 NPC가 플레이어를 공격할 때, 플레이어의 고도가 적NPC보다 매우 높거나 낮을 경우, 적NPC의 발사체 각도는 변화하지만, 적 NPC의 팔 각도는 변하지 않아 생기는 부자연스러움 이슈가 없도록, 플레이어 드론과 적NPC 사이의 각도가 일정 정도로 높거나 낮을 때에 적NPC의 발사체 발사 자세의 팔 각도가 변화하도록 애니메이션 및 NPC 개체 내 발사체 발사 위치를 조정합니다. [구체적인 구현 내용은 P128번 리서치 노트를 참고합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-P128-Research-Note)
P133 | Main Map Fix (Adding objects to fix bug in PR11 + Object Collider Passthrough Bug in PR16) | 2.5 | 중간 | [메인 맵의 1층 광장에서, 드론이 적재물들 뒤로 돌아서 적 개체들의 시야를 피해 가지 못하고 딱맞게 끼여서 앞으로 잘 나가지 못하는 문제](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/11#issuecomment-2478109702)를 해결하기 위한 [맵 내 객체 조정을 진행합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-4), [1층 레이저 방에서 노트북 방으로 가는 문(서버 object들로 막혀 있는 것)의 collider가 문의 위쪽 부분에는 적용되어 있지 않아 벽을 뚫고 드론이 이동하는 문제](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2482243008)를 해결하기 위한 수정 작업을 진행합니다. 또한, 메인맵 벽면 모서리 콜라이더 미적용 이슈를 해결합니다.
P134 | Interacting Server Indication in Main Map | 0.5 | 낮음 | 메인 맵 내 2층 서버실에 상호작용 대상 서버(가장 안쪽)이 상호작용 가능 대상임을 알 수 있게 하도록, 벽면에 화살표를 붙이는 등의 표식을 추가하는 형태로 구현합니다. 

<br/>

## 스프린트 진행 중 백로그 조정 사항
### 신규 태스크 신설
* P147 Integrated testing on HP Ingame UI 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 2 / 낮음
    * 태스크 내용: 드론 매니저 HP를 외부 스크립트에서 감소시키면서 Rive 매니저 내 UI 표시 값이 동일한지 검증하는 테스트
    * 태스크 추가 시점: [00월 00일 스크럼 미팅](링크) 때 ~
    * 태스크 추가 사유: ~
* P148 Unit testing on NPC firing and Drone HP deduction 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 1.5 / 낮음
    * 태스크 내용: Fake Drone, Fake Laser 를 만들어서 둘이 collide/trigger 됐을 때 소리가 나는지 확인, EnemyLaserController 를 모방한 코드를 만들어서 NPC Firing sound 가 나는지 확인
    * 태스크 추가 시점: [00월 00일 스크럼 미팅](링크) 때 ~
    * 태스크 추가 사유: ~
* P149 Integrated testing on Tutorial mission map clear UI 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 1 / 낮음
    * 태스크 내용: RiveAnimationManager.cs 상의 isTutorialMapMissionCleared 인풋에 따른 DroneController.cs의 droneGameState = DroneGameState.MapClear 상태 변화 확인 및 맵클리어 UI 디스플레이 함수 정상 작동 확인
    * 태스크 추가 시점: [00월 00일 스크럼 미팅](링크) 때 ~
    * 태스크 추가 사유: ~

<br/>

### 우선순위 조정
* P백로그넘버 우선순위 OO -> OO
    * 우선순위 조정 시점: [스프린트 킥오프 미팅 (2024.OO.OO.)](링크 입력)
    * 우선순위 조정 사유: ~

<br/>

### 소요 시간 조정
* P76 UI Implementation (4) Game Over Screen 소요 시간 1.5 -> 1
    * 소요 시간 조정 시점: [스프린트 킥오프 미팅 (2024.OO.OO.)](링크 입력)
    * 소요 시간 조정 사유: ~
* P78 UI Implementation (6) Map Clear Screen 소요 시간 1.5 -> 1
    * 소요 시간 조정 시점: [스프린트 킥오프 미팅 (2024.OO.OO.)](링크 입력)
    * 소요 시간 조정 사유: ~
* P83 UI Implementation (7) Tutorial Mission UI 소요 시간 3.5 -> 8
    * 소요 시간 조정 시점: [스프린트 킥오프 미팅 (2024.OO.OO.)](링크 입력)
    * 소요 시간 조정 사유: ~

<br/>

### 기타 조정
* P145 PR template and Linter Reflection 개인 작업에서 페어 프로그래밍으로 조정
    * [스프린트 킥오프 시점에 개인 백로그로 별도 구성함](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Kickoff-Meeting#%EA%B0%9C%EC%9D%B8-%EB%B0%B1%EB%A1%9C%EA%B7%B8)
    * 
<br/>

## 스프린트 회고 시점의 조정된 백로그
### Pair 1 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|PP|-|P74 | UI Implementation (1) Game Initial Screen |11.22.|11.25.| 3.5 |중간| 게임 초기 화면을 구현합니다. 게임 구동 시 우선 초기 화면으로 진입합니다. 초기 화면의 안내에 따라 아무 키나 누르면 메뉴 화면으로 이동합니다. 
|개인|편예빈|P75 | UI Implementation (2) Game Menu Screen |11.22|11.23 ~ 11.24 새벽| 2.5 |중간| 메뉴 화면에서 맵과 그 하위 미션을 선택합니다. 맵을 선택하는 화면은, 게임 내에 각 맵의 위치를 표기하는 지도를 기반으로 해당 위치를 클릭하는 방식으로 맵 선택이 작동합니다. 해당 맵 및 미션을 선택하면, 해당 맵, 해당 미션의 시작점에 초기 상태로 진입하여 인게임 화면을 전환됩니다. 클리어 완료 미션은 클리어하지 않은 미션과 구분되게 시각화되도록 합니다. 
|개인|오하준|P76 | UI Implementation (4) Game Over Screen |11.20|11.28| 1 |낮음| 플레이어 드론 개체의 잔여 HP가 0 이하로 감소할 경우 인게임 카메라는 유지하되, 인게임 UI는 사라지고 게임이 종료됨을 안내하는 UI가 제공됩니다. 게임 종료 UI에는 미션 다시 도전하기 버튼, 메뉴 화면으로 돌아가기 버튼을 제공합니다. 미션 다시 도전하기 버튼 클릭 시 현재 수행하던 미션을 초기 상태에서 (인게임 UI가 다시 표시되며) 재시작하게 합니다. 메뉴 화면으로 돌아가기 선택 시 맵에서 벗어나 메뉴 화면으로 이동합니다. 
|개인|오하준|P78 | UI Implementation (6) Map Clear Screen |11.20|11.28| 1 |낮음| 플레이어가 현재 수행하던 미션을 성공했을 경우, 그 미션이 해당 맵의 최종 미션일 때, 인게임 카메라는 유지하되, 인게임 UI는 사라지고 맵 클리어를 안내하는 UI가 제공됩니다. 맵 클리어 UI에는 메뉴 화면으로 돌아가기 버튼을 제공합니다. 메뉴 화면으로 돌아가기 선택 시 맵에서 벗어나 메뉴 화면으로 이동합니다. 
|개인|편예빈|P83 | UI Implementation (7) Tutorial Mission UI |11.25|11.27| 8 |높음| 튜토리얼 맵 선택 시, 해당 맵의 최종 미션이 아니라면, 스테이지 클리어 화면을 활용하지 않고, 스테이지를 클리어(미션을 성공)할 때마다, 인게임 UI가 가리지 않는 적정 위치(화면 중앙 상단)에 현재 미션을 클리어했음을 안내하며, 다음 미션을 수행하도록 독려하는 텍스트 문구 형태와, 미션 성공 효과음을 제공하는 형태의 간소화된 UI를 제공합니다. (인게임 UI 좌측 상단 미션 부분은 적절히 업데이트가 병행되어야 합니다.) + 이미지 등을 활용해 사용자 편의성을 높입니다. 
|개인|편예빈|P131 | NPC Firing Sound |11.28|11.28| 1 | 낮음 | 적NPC가 발사체를 발사할 때에 효과음을 추가합니다. 드론의 발사 소리와 조금 다르게 톤이 다른 발사 소리로 구현합니다.
|개인|오하준|P132 | Debugging (1) Interaction Wrong Input Handling |11.21|11.21| 1.5 | 중간 | [PR16에서 확인된, 상호작용 진행 시 비밀번호를 잘못 입력한 경우, 이를 초기화하지 못하는 버그를 해결합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2482122031) 4자리 이상의 입력이 들어오면, 더이상 입력을 받지 않도록 수정합니다. 또한, 비밀번호 입력 안내 문구를 추가하고, backspace를 통한 삭제 및 ESC를 통한 상호작용 화면 탈출 관련 안내를 제공합니다. 
|개인|오하준|P136 | Debugging (2) Laser Dot Damage Implementation |11.21|11.21| 1 | 중간 | [PR16에서 확인된, 레이저 장애물을 드론이 접촉할 때, 소량의 지속 데미지(도트 데미지)가 드론에 가해지도록 수정합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2482213943)
|개인|편예빈|P137 | Drone HP Deduction Sound |11.28|11.28| 1 | 낮음 | 드론의 HP가 감소할 때, 효과음을 발생시킵니다. 효과음은 금속이 부딪치는 소리 위주로 찾아 적용합니다. (작업자의 재량에 맡겨 후보를 슬랙에 공유해주세요.)
|개인|오하준|P138 | Drone Death Implementation |11.21|11.21| 1.5 | 낮음 | 플레이어 드론 개체의 잔여 HP가 0 이하로 감소할 경우 드론에 적절한 효과음, 파티클 효과, 애니메이션(중력 켜기) 등을 부여하여 드론이 파괴되었음을 시각화합니다. (드론을 사라지도록 하지는 않습니다.)
|개인|오하준|P146 | Debugging (3) Canvas Rendering Position Fix |11.27|11.27| 0.75 | 높음 | 캔버스 렌더링 위치를 드론 카메라 앞으로 (최대한 가까이) 조정하여 [Rive와 In-game UI와의 충돌 이슈를 해소합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-2)
|공통|페어1|P144 | Rive.app study |11.20|11.28| 2 | 높음 | UI 구현을 위한 솔루션 Rive.app을 개발팀 각자 스터디합니다.
|PP|-|P145 | PR template and Linter Reflection |11.20.|11.20.| 0.5 | 높음 | PR 템플릿 및 린터 추가.
|PP|-|P148 | Unit testing on NPC firing and Drone HP deduction |11.29.|11.29. | 1.5 | 낮음 | Fake Drone, Fake Laser 를 만들어서 둘이 collide/trigger 됐을 때 소리가 나는지 확인, EnemyLaserController 를 모방한 코드를 만들어서 NPC Firing sound 가 나는지 확인
|PP|-|P149 | Integrated testing on Tutorial mission map clear UI |12.1.| 12.2.| 1 | 낮음 | RiveAnimationManager.cs 상의 isTutorialMapMissionCleared 인풋에 따른  DroneController.cs의 droneGameState = DroneGameState.MapClear 상태 변화 확인 및 맵클리어 UI 디스플레이 함수 정상 작동 확인

<br/>

### Pair 2 백로그
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|PP|-|P73 | Enemy Implementation (4) Stage 3 Evacuation |11.21|11.21| 3 |높음| 메인 맵의 서버실 내 서버와의 상호작용 행위 이후 일정 시간 경과 시 메인 맵 전체의 모든 적NPC가 플레이어 드론 개체를 향해 계속 이동하도록 합니다. 또한, 적 NPC의 이동이 강제되기 시작되는 시점에, 시각적, 청각적(사이렌 효과음) 효과를 통해 사용자가 현재 탈출해야 하는 급박한 상황에 놓였음을 인지시킵니다. 
|PP|-|P77 | UI Implementation (5) Stage Clear Screen |11.24|11.24| 1.5 |낮음| 플레이어가 현재 수행하던 미션을 성공했을 경우, 그 미션이 해당 맵의 최종 미션이 아닐 때, 인게임 카메라는 유지하되, 스테이지 클리어를 안내하는 UI가 제공됩니다. 해당 UI는, P79에서 구현한 미션 옆에 체크박스에 해당 미션이 완수되었을 때 체크 표시가 추가되고, 해당 미션에서 다음 미션으로 전환되는 시각 효과를 구현합니다. 
|PP|-|P79 | UI Implementation (3.1) In-game screen mission |11.24|11.24| 2 |높음| 인게임 화면의 좌측 상단에 현재 수행하고 있는 미션을 글 형태로 디스플레이합니다. 
|PP|-|P80 | UI Implementation (3.2) In-game screen alert stage |11.24|11.24| 1.5 |높음| 인게임 화면의 우측 상단에 경보 단계를 표기합니다. 현재 들어와 있는 맵의 전체 적 NPC를 대상으로 경보 단계의 최댓값을 표기합니다. 
|PP|-|P81 | UI Implementation (3.3) In-game screen HP |11.26|11.26| 1.5 |높음| 인게임 화면의 우측 상단에 HP를 표기합니다. 플레이어 드론 개체의 최대 HP, 현재 HP 등의 정보를 제공합니다. 체력바의 형태를 사용합니다.
|PP|-|P82 | UI Implementation (3.4) In-game screen left ammo |11.26|11.26| 1.5 |높음| 인게임 화면의 우측 하단에 잔여 탄알 수를 표기합니다. 플레이어 드론 개체의 잔여 탄알 수, 최대 탄알 수를 표기합니다. 플레이어의 발사체 발사 공격 메커니즘 및 장전 메커니즘과 연동된 정보입니다.
|PP|-|P121 | Tutorial Map Update (NPC implementation application) |11.26|11.26| 1.5 | 중간 | 튜토리얼 맵에 적 NPC 구현 내용을 반영합니다. 이를 바탕으로 튜토리얼 맵의 오브젝트 배치를 조정합니다.
|PP|-|P130 | NPC Firing Direction Change Animation |11.26|11.27| 3 | 낮음 | 적 NPC가 플레이어를 공격할 때, 플레이어의 고도가 적NPC보다 매우 높거나 낮을 경우, 적NPC의 발사체 각도는 변화하지만, 적 NPC의 팔 각도는 변하지 않아 생기는 부자연스러움 이슈가 없도록, 플레이어 드론과 적NPC 사이의 각도가 일정 정도로 높거나 낮을 때에 적NPC의 발사체 발사 자세의 팔 각도가 변화하도록 애니메이션 및 NPC 개체 내 발사체 발사 위치를 조정합니다. [구체적인 구현 내용은 P128번 리서치 노트를 참고합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-P128-Research-Note)
|PP|-|P133 | Main Map Fix (Adding objects to fix bug in PR11 + Object Collider Passthrough Bug in PR16) |11.21|11.21| 2.5 | 중간 | [메인 맵의 1층 광장에서, 드론이 적재물들 뒤로 돌아서 적 개체들의 시야를 피해 가지 못하고 딱맞게 끼여서 앞으로 잘 나가지 못하는 문제](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/11#issuecomment-2478109702)를 해결하기 위한 [맵 내 객체 조정을 진행합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-4), [1층 레이저 방에서 노트북 방으로 가는 문(서버 object들로 막혀 있는 것)의 collider가 문의 위쪽 부분에는 적용되어 있지 않아 벽을 뚫고 드론이 이동하는 문제](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2482243008)를 해결하기 위한 수정 작업을 진행합니다. 또한, 메인맵 벽면 모서리 콜라이더 미적용 이슈를 해결합니다.
|PP|-|P134 | Interacting Server Indication in Main Map |11.21|11.21| 0.5 | 낮음 | 메인 맵 내 2층 서버실에 상호작용 대상 서버(가장 안쪽)이 상호작용 가능 대상임을 알 수 있게 하도록, 벽면에 화살표를 붙이는 등의 표식을 추가하는 형태로 구현합니다.
|공통|페어2|P144 | Rive.app study |11.22|11.23| 2 | 높음 | UI 구현을 위한 솔루션 Rive.app을 개발팀 각자 스터디합니다.
|PP|-|P147 | Integrated testing on HP Ingame UI |11.29.|11.29.| 2 | 낮음 | 드론 매니저 HP를 외부 스크립트에서 감소시키면서 Rive 매니저 내 UI 표시 값이 동일한지 검증하는 테스트

<br/>

---------------------------------

<br/>


# 스프린트 4 킥오프 미팅 전 숙지 사항
## 스프린트 4부터 추가되는 내용
* 리팩토링

<br/>

---------------------------------

<br/>

# 다음 스프린트 백로그에 대한 조정 논의
## 리뷰 미팅 전 다음 스프린트 백로그 진행 계획
### 페어 1 백로그
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P92 | UI Test (1) Screen UI | 1 |낮음| 게임 화면 (초기, 메뉴, 게임 오버, 스테이지/맵 클리어 등) UI에 대한 테스트를 진행합니다.
P94 | Debug in UI (1) | 2 |중간| UI 테스트에서 확인된 버그들을 고칩니다.
P95 | Mission Test (1) Tutorial | 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.
P97 | Debug in Mission (1-1) | 2 |중간| 튜토리얼 및 맵2 미션 전반부 수행 플레이 테스트에서 확인된 버그들을 고칩니다.
P98 | Mission Test (3) Map2 Mission 2 | 1 |중간| 맵2 미션 3 수행 플레이 테스트를 진행합니다.
P100 | Debug in Mission (2-1) | 2 |높음| 맵2 후반부 수행 플레이 테스트에서 확인된 버그들을 고칩니다.

### 페어 2 백로그
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P93 | UI Test (2) Ingame UI | 1 |높음| 인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행합니다.
P152 | Debug in UI (2) | 2 |중간| UI 테스트에서 확인된 버그들을 고칩니다.
P96 | Mission Test (2) Map2 Mission 1 | 1 |낮음| 맵2 미션 1 수행 플레이 테스트를 진행합니다.
P153 | Debug in Mission (1-2) | 2 |중간| 튜토리얼 및 맵2 미션 전반부 수행 플레이 테스트에서 확인된 버그들을 고칩니다.
P99 | Mission Test (4) Map2 Mission 3 | 1 |높음| 맵2 미션 4 수행 플레이 테스트를 진행합니다.
P154 | Debug in Mission (2-2) | 2 |높음| 맵2 후반부 수행 플레이 테스트에서 확인된 버그들을 고칩니다.

<br/>

## 새로이 고려할 내용
* 정리

<br/>

### 추가된 태스크에 대한 명세
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P | ~ | 1 | 중간 | ~


<br/>

## 변경된 다음 스프린트 백로그 진행 계획
### 페어 1 백로그
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|


<br/>

### 페어 2 백로그
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|

<br/>

---------------------------------

<br/>

# 미팅 기록

<br/>
