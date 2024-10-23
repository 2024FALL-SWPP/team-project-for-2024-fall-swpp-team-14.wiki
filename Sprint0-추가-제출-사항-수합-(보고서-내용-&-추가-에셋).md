# 타겟 환경 및 기대 사양
> **교수님 답변** <br/>
> 이번 제안서에서는, 데스크탑/모바일 인지 적고, <br/>
> 데모 때 사용할 팀원의 노트북/패드의 사양을 기본적으로 적으면 될것 같습니다. <br/>
> (적어도 그 머신에서는 원활하게 동작하게 만들겠다는 가정). <br/>
> 추후에 관련 내용을 수업할 기회가 생기면 그때 다시 업데이트 할 수 있을것 같네요.<br/>

PC 환경을 타겟하여 게임을 개발합니다. 구체적으로 데모는, 팀원 중 한명의 노트북인 갤럭시 북3 Pro Core™ i5 / 256 GB NVMe SSD 위에서 진행됩니다. 해당 노트북의 스펙은 대략적으로 다음과 같습니다. <br/>

* 프로세서: Intel® Core™ i5-1340P Processor(1.9 GHz up to 4.6 GHz 12 MB L3 Cache) 
* 메모리: 16 GB LPDDR5 Memory (On Board 16GB) 
* 그래픽: Intel® Iris® Xe Graphics

<br/>

# 테스팅
> **교수님 답변** <br/>
> 테스트 관련해서는 우리가 아직 배우지 않았기 때문에 추후에 테스트를 배우면 다시 제대로 업데이트 하게될 부분입니다. <br/>
> 이번 제안서에서는, 코드 자체, 게임 플레이 일부, 혹은 유저 스토리(유스 케이스)에 나온 기능을 어떠한 방식으로 테스트하는게 좋을지 조원들끼리 brainstoming 해 보시고 어떤 의견들이 나왔는지 내용을 적는거로 대체해도 무방하겠습니다 (테스팅관련해서 구체적인 아이디어가 이미 있는 팀은 그 내용을 적어도 됩니다.) <br/>

개발한 코드와 게임 내 에셋의 디자인 및 기능에 대한 테스트는 우선 페어 프로그래밍의 파트너가 먼저 진행할 예정입니다. 각각의 개발 내용에 대해 기본적으로 유저 스토리에서 수행해야 한다고 정해둔 기능이 잘 작동하는지, 오류가 발생하지는 않는지 확인합니다. 계획되지 않았지만 페어 프로그래밍 도중 개발이 필요한 것으로 판단된 부분은 해당 부분의 유저 스토리가 없으므로 페어 프로그래밍의 파트너가 만들어 개발된 부분과 함께 코멘트로 남겨, 다른 팀원들도 확인하도록 할 예정입니다. <br/>
다음으로, main branch에 merge를 수행하기 전 PM이 두 번째로 기능 구현이 잘 되었는지 점검한 후 승인하는 과정을 통해 해당 기능에 대한 테스트를 마무리합니다. 다른 기능 개발에도 영향을 미칠 정도로 게임 전체에 큰 영향을 미치는 기능의 경우는 개발한 페어뿐만 아니라 다른 페어도 PM과 함께 해당 기능을 점검하여 전체 개발에 차질이 없도록 하려 합니다. <br/>
기본 계획이 완료된 이후 추가 기능 확장과 병행하여 게임 자체를 테스트하는 디버깅을 진행할 예정입니다. 이를 통해 개발 도중 진행한 기능별 테스트에서 발견하지 못한 오류를 찾고, 수정하도록 할 예정입니다. <br/>

<br/>

-------------

<br/>

# 에셋 수합
## 사운드 에셋 수합

* **배경음악**: 슈팅게임에서는 다른 소리에 집중해야하기 때문에 배경음악이 거의 없다고 들었습니다. 그래서 노래보다는 음향 효과 느낌이 드는 배경 음악을 골라봤습니다. <br/>
> * [BG1_Hyperspace Drift.wav.zip](https://github.com/user-attachments/files/17474180/BG1_Hyperspace.Drift.wav.zip)
> * [BG2_Warp Nebula Drones.wav.zip](https://github.com/user-attachments/files/17474184/BG2_Warp.Nebula.Drones.wav.zip)
> * [BG3_Quantum Cascade.wav.zip](https://github.com/user-attachments/files/17474189/BG3_Quantum.Cascade.wav.zip)

그 외의 사운드: [Sounds.zip](https://github.com/user-attachments/files/17474196/Sounds.zip) <br/>
* **Menu 배경음악** (menu1.mp3, menu2_chillDrum.mp3) : 게임을 들어가기 전 맵을 고르고 설정을 하는 메뉴에서 틀을 음악입니다. 유저들을 흥분하게 할 만한 음악 하나와 조금 더 비트 위주인 음악 하나를 골라봤습니다. <br/>
* **UI** (파일명: menu_UI.mp3) : 메뉴에서 창을 닫고 열 때, 또는 게임 안에서 창을 닫고 열 때 사용할 수 있는 심플한 효과음입니다.
* **Laser** (laser1.mp3, laser2_blunt.mp3,) : 너무 아이들용 게임 같지는 않되, 잠입 액션 게임인 만큼 너무 요란하지도 않은 것 같은 레이져 효과음을 찾아보려고 했습니다. laser1 은 짧은 효과음이고 laser2 는 조금 더 길고 뭉툭한 효과음입니다.
* **Explosion** (explosion1.mp3, explosion2.mp3) : 폭발물을 넣을지는 확실하진 않지만 가장 무난해보이는 효과음으로 찾아봤습니다. 하나는 작은 폭발음, 두번째는 조금 더 큰 폭발음입니다. 
* **Reward** (reward1.wav, reward2.mp3, reward3.mp3) : 중간중간에 미션을 성공하거나 무엇을 획득하거나 등등 reward 가 생기는 상황이 발생했을 때 넣을 수 있을만한 효과음으로 찾아보았습니다. 슈팅게임에서 보통 이런 효과음이 사용되는지 잘 모르겠어서 일단은 찾아놓기만 해봤습니다.

@ 편예빈 님이 작성 부탁드립니다.

<br/>

## 파티클 에셋 수합

* [Unity Particle Pack](https://assetstore.unity.com/packages/vfx/particles/particle-pack-127325) : Unity에서 만든, 화염, 폭발 등의 효과와 기타 SF적인 효과들도 표현할 수 있는 particle pack입니다. 피격/공격 시 필요한 폭발 효과가 포함된 particle pack이라 선정하였습니다. <br/>
* [War FX](https://assetstore.unity.com/packages/vfx/particles/war-fx-5669) : 총구 화염과 총탄 효과 및 전쟁/전투에서 보여지는 시각적 효과들을 표현할 수 있는 particle입니다. 플레이어 및 적 개체가 공격할 때 필요한 시각적 효과가 포함된 particle 이라 선정하였습니다. <br/>
* [HP Particles](https://assetstore.unity.com/packages/tools/particles-effects/hp-particles-21856) : HP 값의 변화를 표시해 줄 수 있는 particle입니다. 피격 시 혹은 회복 시 HP 변화를 이렇게 보여 주어도 좋을 것 같다는 생각에 선정하였습니다. <br/>
* [Hit Impact Effects](https://assetstore.unity.com/packages/vfx/particles/hit-impact-effects-free-218385) : 피격 시의 다양한 효과를 나타낼 수 있는 particle입니다. 피격의 종류별 혹은 피격의 대상별로 다른 다양한 효과를 줄 수 있어 선정하였습니다. <br/>

@ 이민재 님이 작성 부탁드립니다.

<br/>

-------------

<br/>

# 코드 포맷 & 스타일 가이드
@ 오하준님이 작성합니다. 별도의 문서로 관리될 예정이므로 본 문서에는 제출할 필요 없습니다.

<br/>
