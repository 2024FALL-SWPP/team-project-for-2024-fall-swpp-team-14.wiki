> 본 미팅은 10.24.(목) 오후 10시에 비대면 Google Meet으로 진행됩니다. 

# Meeting Agenda
## Pair Programming 지정
이번 스프린트는 기존에 미리 페어를 나누어두었으므로, 별도 논의 없이 아래와 같이 진행합니다. 
1. 페어 1: 오하준, 편예빈
2. 페어 2: 박세현, 이민재

<br/>

## 유의사항 안내
### Scene 중점 작업 페어 지정
본 스프린트는 양 페어 모두 부득이하게 모두 Unity Scene 작업을 진행해야 합니다. 
따라서, 하나의 페어만 Scene에 직접 작업하도록 선정하기 어려울 것으로 보입니다. 
이에, 우선 이번 스프린트에는 양 페어 모두 Scene 작업을 허용하되, 
두 페어가 Scene 위에서 작업하는 것이 겹치지 않도록, 
작업일을 상호 공유하여 한 페어가 작업할 때, 다른 페어가 작업하는 일을 방지합니다. <br/>

또한, **마지막에 두 페어의 Scene 작업을 하나의 프로젝트로 합치는 일**이 필요합니다. 더 오래 Scene 작업을 해야 하는 페어2가 해당 작업을 맡아 진행해주시길 부탁드립니다. 페어 1은 튜토리얼 맵 작업일 이후에는 작업 내용을 만들어 Script 등에는 반영하되 프로젝트의 Scene에 반영하는 일은 페어 2에게 전달하여 부탁하도록 합니다. 

<br/>

### 페어 프로그래밍 진행에 대한 유의사항 안내
1. 페어 프로그래밍 진행 시 대면 진행이라면 두분이 함께 나온 사진을 찍어 구글 드라이브에 올려주세요. 
2. 페어 프로그래밍 진행 시 비대면 진행이더라도 두분이 함께 얼굴 카메라를 키고 나온 스크린샷을 찍어 구글 드라이브에 올려주세요. 
3. 페어 프로그래밍 진행 시 [본 로그 테이블에](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-1%5D-Pair-Programming-Log) 작업 로그를 남겨주세요. 

<br/>

### 스크럼 회의 일정 안내
|회의|일자|요일|시간|방식|비고|
|:-:|:--:|:--:|:--:|:--:|:--|
Scrum Meeting (1) | 10/26/2024 | 토 | 오후 10시 |  | 
Scrum Meeting (2) | 10/28/2024 | 월 | 수업 종료 후 |  | 
Scrum Meeting (3) | 10/31/2024 | 목 | 오후 10시 | 편예빈 님 불참 예정으로 오하준님 f/u 필요 | 
Scrum Meeting (4) | 11/2/2024 | 토 | 오후 10시 |  | 
Sprint 1 Review Agenda Setting | 11/4/2024 | 월 | 수업 종료 후 |  | 

<br/>

## Reviewing Schedule
![image](https://github.com/user-attachments/assets/64056f56-93a2-4db2-883e-9fe04988f765)

<br/>

## Reviewing Backlog
###  점검 포인트
1. 백로그의 정의 중 불명확한 것이 있다면 추가로 논의합니다.
1. 어떤 백로그가 전체 테스트 대상인지 논의하여 선정합니다.
1. 추가해야할 만한 태스크가 있다면 논의합니다.

<br/>

### Pair 1 (오하준, 편예빈)
> 전체 구성원 검토 대상 백로그: <br/>
> 수정된 백로그: <br/>

|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P32|Tutorial Mission Planning| 1.5 |중간| 튜토리얼 미션 구성 행위를 명확히 정의합니다.
P33|Tutorial Map Setting| 2 |중간| 튜토리얼 용 공장 배경 맵을 제작합니다. 레이저 장애물과 상호작용 가능 물체는 제외하고 제작합니다.
P34|Drone Movement Implementation| 2 |높음| 드론의 3차원 '이동'을 구현합니다. + (변경) 이동에 맞게 자연스럽게 드론이 기울어지는 것도 반영합니다. 
P35|Drone Animation Implementation| 2 |낮음| 드론의 이동 동작에 맞는 애니메이션을 구현합니다.
P36|Drone Firing Attack Implementation | 1 |중간| 드론이 화면의 정중앙을 향해 발사체를 발사하는 동작을 구현합니다. 잔여 탄알 수의 개념, 장전의 개념도 함께 구현합니다. 발사 시 그에 맞는 음성 효과도 추가합니다. (구체적으로는, 드론 자체의 동작보다는 발사체가 스폰되어 빠르게 조준점을 향해 날아가는 기능을 구현합니다. 발사체는 레이저로 정의합니다. 따라서 레이저 장애물을 구현하는 페어에서 해당 작업을 높은 우선순위로 이르게 작업합니다.)
P37|Reflect Laser Obstacle and Interactable Object in Tutorial Map | 1 |낮음| 다른 페어에서 완성한 레이저 장애물과 상호작용 가능 물체를 튜토리얼 맵에 옮겨와 적절히 배치합니다. 

<br/>

### Pair 2 (박세현, 이민재)
> 전체 구성원 검토 대상 백로그: <br/>
> 수정된 백로그: <br/>

|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
P38|Main Map Setting (2) Build Laser Obstacle| 1 |높음| 레이저 장애물 오브젝트를 만듭니다. 
P39|Main Map Mission Planning| 2.5 |중간| 메인 맵 미션 구성 행위를 명확히 정의합니다.
P40|Main Map Setting (1) Construct Building| 3 |중간| 건축 모듈을 기반으로 미션 행위를 온전히 수행 가능한 건물을 제작합니다.
P41|Main Map Setting (3) Build Interactable Object| 0.25 |높음| 상호작용 가능 물체를 불러오거나 만듭니다. 
P42|Main Map Setting (4) Build Enemy NPC | 2 |높음| 적 NPC 오브젝트를 불러오거나 만듭니다. 동작에 맞는 애니메이션도 포함되도록 합니다.
P43|Main Map Setting (5) Place Objects in Map | 2 |낮음| 맵에 상기 레이저 장애물, 상호작용 가능 물체, 적 NPC를 배치합니다.

<br/>

# Meeting Log
## Meeting Screenshot
(TBU)