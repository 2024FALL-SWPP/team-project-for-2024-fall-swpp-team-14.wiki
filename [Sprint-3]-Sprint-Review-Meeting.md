> 12.04. 오후 6시 비대면으로 진행되었습니다. 

# 이번 스프린트의 작업 내용 회고
## 이번 스프린트에서 작업한 백로그
![image](https://github.com/user-attachments/assets/092f1430-d2d6-45d7-b344-eb810175551b)
![image](https://github.com/user-attachments/assets/657e2183-d08e-4cb3-a7e9-104ad7fe1f42)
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
* P146 Debugging (3) Canvas Rendering Position Fix 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 0.75 / 높
    * 태스크 내용: 캔버스 렌더링 위치를 드론 카메라 앞으로 (최대한 가까이) 조정하여 [Rive와 In-game UI와의 충돌 이슈를 해소합니다.](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-2)
    * 태스크 추가 시점: [11월 25일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-2) 
    * 태스크 추가 사유: 스크럼 미팅 때 테스트 과정에서 등장한 Rive와 인게임 UI의 충돌 버그를 해결하기 위해 팀 내 논의를 통해 해결 방안을 제안해 백로그를 부여하고 디버깅을 진행함.
* P147 Integrated testing on HP Ingame UI 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 2 / 낮음
    * 태스크 내용: 드론 매니저 HP를 외부 스크립트에서 감소시키면서 Rive 매니저 내 UI 표시 값이 동일한지 검증하는 테스트
    * 태스크 추가 시점: [11월 28일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-3)
    * 태스크 추가 사유: 테스팅 관련 수업이 스프린트 후반부에 11월 27일 일회적으로 진행됨에 따라, 스프린트 전체 내용에 일관되게 테스트 내용을 적용하기 어렵다고 판단, 최소 각 페어가 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 진행해볼 수 있도록 테스팅을 반영하기로 결정. 단, 이전 작업 시간 예측치는 구체적으로 테스팅 내용을 배우기 전에 설정되어, 테스팅 관련 시간이 충분히 포함되었지 않다고 판단, 별도의 테스팅 관련 백로그를 신설하여, 테스팅에 대해 학습하고 직접 프로젝트에 실천하고자 함. 
* P148 Unit testing on NPC firing and Drone HP deduction 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 1.5 / 낮음
    * 태스크 내용: Fake Drone, Fake Laser 를 만들어서 둘이 collide/trigger 됐을 때 소리가 나는지 확인, EnemyLaserController 를 모방한 코드를 만들어서 NPC Firing sound 가 나는지 확인
    * 태스크 추가 시점: [11월 28일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-3)
    * 태스크 추가 사유: 테스팅 관련 수업이 스프린트 후반부에 11월 27일 일회적으로 진행됨에 따라, 스프린트 전체 내용에 일관되게 테스트 내용을 적용하기 어렵다고 판단, 최소 각 페어가 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 진행해볼 수 있도록 테스팅을 반영하기로 결정. 단, 이전 작업 시간 예측치는 구체적으로 테스팅 내용을 배우기 전에 설정되어, 테스팅 관련 시간이 충분히 포함되었지 않다고 판단, 별도의 테스팅 관련 백로그를 신설하여, 테스팅에 대해 학습하고 직접 프로젝트에 실천하고자 함. 
* P149 Integrated testing on Tutorial mission map clear UI 신규 태스크 신설
    * 태스크 소요 시간 / 우선 순위: 1 / 낮음
    * 태스크 내용: RiveAnimationManager.cs 상의 isTutorialMapMissionCleared 인풋에 따른 DroneController.cs의 droneGameState = DroneGameState.MapClear 상태 변화 확인 및 맵클리어 UI 디스플레이 함수 정상 작동 확인
    * 태스크 추가 시점: [11월 28일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-3)
    * 태스크 추가 사유: 테스팅 관련 수업이 스프린트 후반부에 11월 27일 일회적으로 진행됨에 따라, 스프린트 전체 내용에 일관되게 테스트 내용을 적용하기 어렵다고 판단, 최소 각 페어가 1회 이상의 유닛 테스트, 1회 이상의 Integrated 테스트를 진행해볼 수 있도록 테스팅을 반영하기로 결정. 단, 이전 작업 시간 예측치는 구체적으로 테스팅 내용을 배우기 전에 설정되어, 테스팅 관련 시간이 충분히 포함되었지 않다고 판단, 별도의 테스팅 관련 백로그를 신설하여, 테스팅에 대해 학습하고 직접 프로젝트에 실천하고자 함. 

<br/>

### 우선순위 조정
* 금번 스프린트 내에 기존부터 있던 백로그의 중도 우선순위 변경은 진행되지 않음. 

<br/>

### 소요 시간 조정
* P76 UI Implementation (4) Game Over Screen 소요 시간 1.5 -> 1
    * 소요 시간 조정 시점: [스크럼 미팅 (2024.11.25.)](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-2)
    * 소요 시간 조정 사유: 오하준님은 개인 요청으로 Rive 사용 어려움으로 인해 이후 UI 작업(맵 클리어 스크린, 게임 오버 스크린)에 대해 Rive 사용하지 않되 무료AI 툴 등을 사용 고려해 버튼 등 구현하도록 하여 명세 변경하여 작업하기로 결정.그에 따라 기존 Rive 사용에 따른 오하준님 UI작업 소요시간 예측치 증가분(30분 추가)를 다시 원복하여 예상치 조정을 진행. 
* P78 UI Implementation (6) Map Clear Screen 소요 시간 1.5 -> 1
    * 소요 시간 조정 시점: [스크럼 미팅 (2024.11.25.)](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-2)
    * 소요 시간 조정 사유: 오하준님은 개인 요청으로 Rive 사용 어려움으로 인해 이후 UI 작업(맵 클리어 스크린, 게임 오버 스크린)에 대해 Rive 사용하지 않되 무료AI 툴 등을 사용 고려해 버튼 등 구현하도록 하여 명세 변경하여 작업하기로 결정.그에 따라 기존 Rive 사용에 따른 오하준님 UI작업 소요시간 예측치 증가분(30분 추가)를 다시 원복하여 예상치 조정을 진행. 
* P83 UI Implementation (7) Tutorial Mission UI 소요 시간 3.5 -> 8
    * 소요 시간 조정 시점: [스크럼 미팅 (2024.11.28.)](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#pair-1%EC%98%A4%ED%95%98%EC%A4%80-%ED%8E%B8%EC%98%88%EB%B9%88-%EC%9E%91%EC%97%85-%EB%82%B4%EC%9A%A9-%EA%B3%B5%EC%9C%A0-3)
    * 소요 시간 조정 사유: 해당 태스크와 유사한 태스크인 P75번 진행 과정에서 편예빈님이 기존 예측치 2.5시간을 대폭 상회하는 8.8시간을 소요해 작업을 진행. 이에 해당 P75 태스크 관련 시간 초과 사유를 묻고, 시간 예측치 조정 필요 여부를 논의한 결과, 아직 작업하지 않은 잔여 태스크 백로그 P83의 시간을 대폭 증가시킴. 예빈님의 예상 작업 시간 7시간을 예측치로 받아 1시간 여유를 두고 8시간으로 예측치를 조정. 

<br/>

### 기타 조정
* P145 PR template and Linter Reflection 개인 작업에서 페어 프로그래밍으로 조정
    * [스프린트 킥오프 시점에 개인 백로그로 별도 구성함](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Kickoff-Meeting#%EA%B0%9C%EC%9D%B8-%EB%B0%B1%EB%A1%9C%EA%B7%B8)
    * 그러나 [11월 28일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-3) 진행 과정에서, Linter 관련 추가 수정이 필요하다는 논의가 진행되었고, 기존 담당자인 편예빈님의 작업 로드가 많은 관계로, 동일 페어의 오하준님이 추가 태스크를 수행하기로 변경하여, 개인 태스크에서 페어 태스크로 백로그 분류를 변경해 두 페어 구성원 모두 작업에 참여하고 동일한 시간을 인정받는 것으로 변경함. 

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
* 리팩토링 관련 내용 추가 필요
* 프로젝트 마무리 작업 및 export 관련 내용 추가 필요
* 기존 디자인패턴/테스팅도 지속 반영해야 하므로 추가 태스크 할당 필요한지 논의 진행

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
> 하기 내용이 많아 기존 스프린트 계획 상의 백로그를 전면 개편해야 할지 논의 진행 필요.
* 리팩토링 관련 내용 추가 필요
* 프로젝트 마무리 작업 및 export 관련 내용 추가 필요
* 기존 디자인패턴/테스팅도 지속 반영해야 하므로 추가 태스크 할당 필요한지 논의 진행
* 추가 필수 아이템
    * Export 관련 백로그
        * 내용: 게임의 최종 산출물 형태를 정의하고, Export를 완료합니다.
        * 건의 시점: [12/02 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-5)
* 디버깅 아이템
    * Mac 환경 내에서 현재 구현물 확인 불가 이슈
        * 내용: 스프린트3 페어2 브랜치 구현물을 페어1에서 받아서 실행하려고 할 때, MapV2 오픈 시 무한 로딩 이슈가 발생함을 확인. 스크럼 미팅 진행 중 확인해본 결과 현재 PC 플랫폼 차이 및 Rive 관련 이슈 의심 중. 
        * 건의 시점: [11/30 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-4)
    * 튜토리얼 UI 수정 백로그
        * 내용
            * 튜토리얼 UI 내 Alert Bar 미구현 이슈
            * 안내문구 Next 이동 방안 개선 (클릭이 아닌 스페이스키 혹은 행동 자동 인식)
            * 상호작용 후 시선 아래 이동에 대한 시선 변동 수정
        * 건의 시점 (1): [12/02 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-5)
        * 건의 시점 (2): [PR37번 노트](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issue-2708341329)
    * 메인 맵, 튜토리얼 맵 미션 재시작 시 위치 & 미션 UI 정상 조정
        * 내용: 맵 선택 화면에서 특정 미션을 클릭하거나, 혹은 특정 미션 수행 중 게임 오버가 되었을 때, 전체 게임의 초기 지점이 아닌 해당 미션의 초기 시작점에서 재시작하며, 인게임 미션 UI도 해당 미션부터 재시작하는 것으로 조정한다.
        * 건의 시점: [12/02 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-5)
        * 건의 시점 (2): [PR28번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2506886919)
        * 건의 시점 (3): [PR26번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)
    * 튜토리얼 맵 마지막 상호작용 미션 미작동
        * 내용: 튜토리얼 미션 수행 과정에서 마지막 미션인 컴퓨터 상호작용(2번째 상호작용)이 작동하지 않아 마지막 미션 클리어 및 맵 클리어가 되지 않습니다. 
        * 건의 시점: [PR26번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)
    * 메인맵 탈출 미션 완료 후 맵 클리어 미작동
        * 내용: 메인 맵 마지막 미션인 탈출 미션 클리어 후 맵 클리어 UI가 나타나지 않아 수정 필요.
        * 건의 시점: [PR26번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)
    * 메인맵 노트북 상호작용 시 상호작용 키 안내 UI 사라지지 않아 글자 겹침 해소
        * 내용: 메인 맵 노트북 상호작용 미션 시, F키를 통한 상호작용 진행 중 상태일 때, F키 안내 UI가 사라지지 않아 불편함. 
        * 건의 시점: [PR26번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)
    * 메인맵 탈출 미션 정의 수정 적용
        * 내용: 메인 맵 마지막 미션인 탈출 미션이 사용자에게 인식되는 것보다 그 명세가 지나치게 좁습니다. 현재는 메인맵 건물 상단 구멍을 통해 탈출해야만 탈출 인식이 되는데, 메인 맵 주요 건물로부터 일정 거리 이상 벗어나기만 하면 탈출 완료 판정을 해주도록 수정 필요. 미션 설명이 불친절해 게임 완료 요건 완화 필요. 
        * 건의 시점: [PR26번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)
    * 메인맵 탈출 미션 수행 시 빨간색 깜빡임 지속 진행
        * 내용: 마지막 탈출 미션 시작 및 경보 3단계 지정 시 카메라 화면이 가득차게 빨간색 깜빡임이 게임 종료까지 지속되어야 하는데, 일회만 작동하고 종료됨. 탈출 미션 성공, 경보단계 3단계 아래로 변동될 때까지는 계속 지속되어야 함. 
        * 건의 시점: [PR26번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)
    * 초기 화면 타이핑 애니메이션 작동 오류 수정
        * 내용: 게임 초기 시작화면에서 다른 기능 구현 내용과의 충돌로 기존 타이핑 애니메이션이 작동하지 않아 다시 작동되도록 수정 필요. 
        * 건의 시점: [PR28번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2509028844)
    * 로봇 죽음 시 벽 통과 해결 (해당 이슈는 공수 대비 효용 낮아 우선순위 낮아 스프린트4 대상 미포함 예정.)
        * 내용: 적 NPC 로봇이 죽을 때에 그 시체가 애니메이션을 통해 눕는 과정에서 벽을 통과하는 문제를 해결합니다. 
        * 건의 시점: [PR16번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issue-2664357687)
* 개선 제안 아이템
    * 탈출 미션(경보 3단계)에서 BGM 긴박하게 변경하기
        * 내용: 메인맵 마지막 탈출 미션 수행 시 긴박함을 높이기 위해 청각적 효과를 제공합니다. 이를 위해, 탈출 미션 시작(서버실 상호작용 완료) 시 BGM이 긴박한 배경음악으로 변경됩니다. 해당 음악은 탈출 미션 성공(맵 클리어) 시 종료되며 원래 BGM을 다시 재생시킵니다. 
        * 건의 시점: [PR19번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/19#issuecomment-2500996259)
    * 초기 화면 & 맵/미션 선택 화면에서 BGM 추가
        * 내용: 게임 시작화면, 맵 선택 화면용 BGM을 추가하기. 이를 통해 기존에 아무런 소리가 나지 않으니 굉장히 심심하게 느껴지는 부분을 보완해 게임성을 높임.
        * 건의 시점: [PR28번 테스트 과정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2509028844)
    * 사용자 친화성 향상을 위한 자막 제공 백로그
        * 내용: 플레이어가 시나리오대로 행동을 하기 위해 자막, 혹은 시간 여건이 될 경우 TTS 활용 음성을 통해 안내를 제공하여, 플레이 과정에서 사용자가 시나리오를 쉽게 이해할 수 있도록 합니다. (튜토리얼 맵은 이미 자막 안내 문구가 있으므로 메인 맵에만 추가하면 될 것으로 추정)
        * 건의 시점: [스프린트3 킥오프 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Kickoff-Meeting#%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-4-%EC%B6%94%EA%B0%80-%EC%A0%9C%EC%95%88-%EC%95%84%EC%9D%B4%ED%85%9C)
    * BGM 변경 고려 아이템
        * 내용: 현재의 BGM을 고칠 필요가 있다고 느낄 경우 새로운 BGM 탐색 및 수정
        * 건의 시점: [11/14 스프린트2 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-3)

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
