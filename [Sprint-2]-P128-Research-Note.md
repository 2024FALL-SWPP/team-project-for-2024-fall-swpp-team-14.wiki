# Reserch Topic
## 해당 백로그
|분류|Driver|코드|백로그|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:-----|:-----:|:-----:|:---|
| PP | - | P128 | Enemy Implementation Research - Firing height animation | 1.5 |낮음| 적 NPC가 드론이 너무 높거나 낮은 위치에 있을 경우, 발사체는 해당 드론을 향해 발사되지만, 적 NPC의 포즈 및 애니메이션은 고정되어, 어색하게 발사체가 발사되는 상황을 해결할 수 있는 방안에 대해 리서치를 진행한다.

<br/>

## 관련 PR 상황
> [해당 PR로 이동하기](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/10)
![image](https://github.com/user-attachments/assets/9ae164f7-0399-4135-84d3-725a5b8622e4)

<br/>

## 필요 리서치 내용
* 상기 문제를 해결할 구현 방법
* 상기 태스크의 소요 시간 예측

<br/>

-----------------------

<br/>

# 리서치 내용
## 구현 방법
* 팔이 상하 방향으로 향한 Animation Asset 찾기<br/>
에셋 포즈 중 팔이 위 방향으로 향한 Animation은 있으나, 팔이 아래 방향으로 향한 Animation을 찾기 힘든 상황임.<br/>
적절한 자세를 가진 Animation Asset을 찾을 수 있다면 가장 빠른 해결책이 될 것으로 예상됨.<br/>

* Unity 코드 내에서 LateUpdate로 각도를 매 프레임마다 지정해주는 방법<br/>
객체의 Spine 내에 LateUpdate를 사용한 코드를 넣으면 팔의 각도를 지정할 수 있으나, 왼팔과 머리가 같이 축을 중심으로 회전함.<br/>
각도가 위/아래 방향으로 30도 이상 회전하면 머리가 몸을 뚫는 등 기존의 발사체 각도로 인한 문제보다 더욱 어색함.<br/>

* Blender로 FBX Animation 파일 수정하기<br/>
Pose mode에서 아래 두 개의 객체를 선택하여 수정하면 됨.<br/><br/>
적 NPC의 팔 각도 지정 : Pose>root>pelvis>spine_01>spine_02>spine_03>clavicle_l<br/>
총 자체의 위치 지정 : Pose>root>ik_hand_root>ik_hand_gun<br/><br/>
적 NPC의 손과 총이 Armature 상에서 서로 link되지 않았지만, 두 Armature 객체를 동시 선택한 다음 rotation을 하면 팔 전체가 잘 회전하는 것을 확인함.<br/>
이를 이용해 Keyframe을 만들고 FBX 형식으로 Export하여 사용하면 될 것이라 생각함.<br/>

## 소요 시간 예측
Blender를 사용해 팔의 각도를 수정하여 사용하는 경우 2시간 정도로 예상됨.