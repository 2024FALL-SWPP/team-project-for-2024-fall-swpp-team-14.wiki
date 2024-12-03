# Programming Log Table
> 개인 작업의 Navigator는 별도의 로그를 작성하지 않고 슬랙 등을 통해 검토 작업 사실을 공유합니다. 이를 통해 Driver의 Actual 작업 시간의 25%를 부여 받습니다. <br/>
> 개인 작업의 경우 별도의 PP Photo를 업로드하지 않습니다. 

### Example
|PP 여부|역할| 작업자|백로그 번호|시작일|종료일|소요 시간|장소|Commit ID|PP Photo Link|태스크 내용|
|:-----:|:-:|:---------|:--------:|:----:|:---:|:------:|:--:|:-------------:|:-----------:|:--------|
PP|Pair|김OO, 이OO|P00|10/24/2024|10/24/2024|1|302-311-1|dcf6314|[링크](http://구글드라이브이미지링크입력해주세요.com)|수행 태스크 내용 서술
PP|Pair|김OO, 이OO|P01|10/24/2024|10/24/2024|2|Online|5a9db19|[링크](http://구글드라이브이미지링크입력해주세요.com)|구분되는 백로그는 서로 다른 줄로 기록합니다.
개인|Driver|김OO|P02|10/24/2024|10/24/2024|2|Online|5a9db19| - |구분되는 백로그는 서로 다른 줄로 기록합니다.

### Log Table
|PP 여부|역할| 작업자|백로그 번호|시작일|종료일|소요 시간|장소|Commit ID|PP Photo Link|태스크 내용|
|:-----:|:-:|:---------|:--------:|:----:|:---:|:------:|:--:|:-------------:|:-----------:|:--------|
개인|Driver|편예빈|P145|11/20/2024|11/20/2024|0.25|집|137c545|-|github PR template 만들기
개인|Driver|오하준|P144|11/20/2024|11/20/2024|0.5|집|-|-|Rive 공부, 기본적인 기능을 추가하고 나중에 Rive를 이용해 애니메이션을 만드는 방식으로 작업할 수 있음을 확인함
개인|Driver|오하준|P76|11/20/2024|11/21/2024|3|집|85e8599|-|게임 종료 UI 추가(여러 Scene들을 이동하는 구조를 고민하다가 GameManger를 싱글톤으로 만들고 맵 전환하는 기능을 넣으려고 했는데 버튼이 예상대로 작동하지 않아 많이 헤맸음, DontDestroyOnLoad로 유지할때 EventSystem을 들고가거나 해야한다는 것을 확인, 게임 종료 및 맵 클리어 UI는 드론에 달기로 결정)
개인|Driver|오하준|P78|11/20/2024|11/21/2024|0.5|집|85e8599|-|맵 클리어 UI 추가
개인|Driver|오하준|P138|11/21/2024|11/21/2024|1.5|관정도서관|85e8599|-|드론의 HP가 0이하로 감소할 경우 효과음, 파티클, 애니메이션 추가
개인|Driver|오하준|P136|11/21/2024|11/21/2024|0.5|관정도서관|a57c015|-|레이저 장애물이 드론에 도트데미지를 가하도록 수정
개인|Driver|오하준|P132|11/21/2024|11/21/2024|0.5|관정도서관|bc66f5e|-|노트북에서 4자리까지 입력 가능하도록 하고 상호작용 안내 문구를 추가함
PP|Pair|박세현, 이민재|P134|11/21/2024|11/21/2024|0.5|할리스 서울대입구역점|f7ee3c3|[링크](https://drive.google.com/file/d/1MT9_I_MctCcUcRFSpEAXDijT_196jrbb/view?usp=sharing)|2층 서버실에 상호작용 대상 서버를 알 수 있도록 화살표 부착
PP|Pair|박세현, 이민재|P133|11/21/2024|11/21/2024|1.5|할리스 서울대입구역점|-|[링크](https://drive.google.com/file/d/1yG18OLBoySiML2eq32DGkU0BhDFXO6uv/view?usp=sharing)|Main Map Fix(적재물 위치 수정, Collider 수정 작업)
PP|Pair|박세현, 이민재|P73|11/21/2024|11/21/2024|1.5|할리스 서울대입구역점|e2c0870|[링크](https://drive.google.com/file/d/1_nIe13P_GG7LeF7IgFOKyJwePPJX27Np/view?usp=sharing)|서버와의 상호작용 이후 발생하는 Enemy Stage 3 구현
개인|Driver|오하준|P144|11/21/2024|11/21/2024|1.5|관정도서관|-|-|Rive 공부, 예시를 따라하면서 간단하게 테스트용으로 해보려고 했으나 쉽지 않았음.
PP|Pair|오하준, 편예빈|P74|11/22/2024|11/22/2024|0.75|줌|-|[링크](https://drive.google.com/file/d/1oSmCt4ud5zfdfJHiEBViJdWpjTpEPA2B/view?usp=sharing)|임시 초기 화면 구현
개인|Driver|편예빈|P145|11/23/2024|11/23/2024|0.25|집|4166a53|-|linter 추가하기
개인|Driver|편예빈|P144|11/22/2024|11/22/2024|0.5|집|-|-|Rive 스터디. 튜토리얼 영상 시청하며 기본적인 툴 사용법을 배우고 사용할만한 템플릿이 있을지 찾아보았다.
개인|Driver|편예빈|P144|11/24/2024|11/24/2024|0.5|집|-|-|Rive 스터디. 영상을 시청하고 직접 애니메이션과 State Machine을 작동해보면서 스터디해보았다.
개인|Driver|편예빈|P75|11/24/2024|11/24/2024|4.8|집|-|-|Rive에서 메뉴 화면 구현 완료, Unity로 import 하는 것은 작업중.
개인|Driver|박세현|P144|11/24/2024|11/24/2024|1.5|집|-|-|Rive 스터디. (101 영상 시청 및 애니메이션/state machine 예시 따라하기, Unity import 방법 탐색 등)
개인|Driver|이민재|P144|11/24/2024|11/24/2024|1.5|집|-|-|Rive 스터디. 메인 페이지의 Learn Rive 영상 시청 후 개인 space 만들어 예시 따라해 봄.
PP|Pair|박세현, 이민재|P130|11/24/2024|11/24/2024|1|라치몬트|-|[링크](https://drive.google.com/file/d/1sRTcghzr3DPHn4Opw422MPTl_rhKaHF0/view?usp=sharing)|적 NPC 발사 방향 조정(작업 중, 팔 각도는 조정되나 Import 시 자세가 틀어짐.)
PP|Pair|박세현, 이민재|P79|11/24/2024|11/24/2024|1|라치몬트|89134e3|[링크](https://drive.google.com/file/d/1_pDxf7Oy9k3guRCeIa_pnqfTBAhc1CXm/view?usp=sharing)|인게임 화면의 좌측 상단에 현재 수행하고 있는 미션을 글 형태로 디스플레이.(작업 중, .riv 파일 생성 완료)
PP|Pair|박세현, 이민재|P77|11/24/2024|11/24/2024|1|라치몬트|89134e3|[링크](https://drive.google.com/file/d/1tkmAVxIevpw6DaQmGfKRYLt7WKJjm_Ns/view?usp=share_link)|수행하던 미션을 성공했을 경우, 클리어를 안내하는 UI 제공.(작업 중, .riv 파일 생성 완료)
PP|Pair|박세현, 이민재|P80|11/24/2024|11/24/2024|1|라치몬트|89134e3|[링크](https://drive.google.com/file/d/1ZpbE2DhuEZb_khM7hdUtpTYRRlzo9eqA/view?usp=sharing)|인게임 화면의 우측 상단에 경보 단계를 표기.(작업 중, .riv 파일 생성 완료)
개인|Driver|편예빈|P75|11/24/2024|11/24/2024|0.75|집|-|-|Unity에 Rive import 계속 시도 (작업중)
PP|Pair|오하준, 편예빈|P74|11/25/2024|11/25/2024|2.3|300동 카페드림|49d6971|[링크](https://drive.google.com/file/d/1MNplj6SngvpYl7xPlh8pzZglDMX9xN3o/view?usp=sharing)|초기 화면 구현 완료
개인|Driver|오하준|P144|11/22/2024|11/25/2024|0.5|집|-|-|Rive 공부
개인|Driver|오하준|P76|11/24/2024|11/25/2024|2|집, 300동 카페드림|-|-|Rive를 게임 종료 UI에 적용할 수 있는지 확인
PP|Pair|박세현, 이민재|P79|11/25/2024|11/26/2024|2.5|302-311-1|-|[링크](https://drive.google.com/file/d/1g398IrVgH0nxL8E-Davq7JmwaSK9ZuMk/view?usp=sharing)|인게임 화면의 좌측 상단에 현재 수행하고 있는 미션을 글 형태로 디스플레이.(작업중, 여러 .riv 파일을 동시에 올리는 데 성공하였으나 미션 Trigger의 조건을 아직 설정하지 못함.)
PP|Pair|박세현, 이민재|P77|11/25/2024|11/26/2024|0.5|302-311-1|-|[링크](https://drive.google.com/file/d/1XFF6bISCTW7kTC1QQ3OoYhJ-N7edNCJx/view?usp=sharing)|수행하던 미션을 성공했을 경우, 클리어를 안내하는 UI 제공.(작업중)
PP|Pair|박세현, 이민재|P81|11/25/2024|11/26/2024|1|302-311-1|-|[링크](https://drive.google.com/file/d/1Q3e4IyZCzXNtBvI4QeDK7YDdmr3vUTAV/view?usp=sharing)|현재/최대 체력을 알려주는 체력바 형식의 UI 제공.(작업중, .riv 파일 생성 완료)
PP|Pair|박세현, 이민재|P82|11/25/2024|11/26/2024|1.5|302-311-1|-|[링크](https://drive.google.com/file/d/1Q3e4IyZCzXNtBvI4QeDK7YDdmr3vUTAV/view?usp=sharing)|잔여 탄알 수를 표기해주는 UI 제공.(작업중, .riv 파일 생성 완료)
PP|Pair|박세현, 이민재|P77,P79~82|11/26/2024|11/26/2024|2.5|구글미팅|434ee9e|[링크](https://drive.google.com/file/d/1R8sSdUfV1vNWTbpo7Q-dWZPvvvtc-pab/view?usp=sharing)|현재까지 구현된 모든 Rive 객체 여러 개 동시에 import 완료
개인|Driver|편예빈|P75|11/26/2024|11/27/2024|3.25|300동 402호, 집|505834e|-|메뉴에서 특정 미션 클릭시 이동 구현
개인|Driver|편예빈|P131|11/27/2024|11/27/2024|1| 집|-|-|NPC 레이저 효과음 검색 후 후보군을 추려 편집해서 슬랙에 올림. (작업중)
개인|Driver|편예빈|P137|11/27/2024|11/27/2024|0.4| 집|-|-|드론 체력 감소 효과음 검색 후 후보군을 추려 편집해서 슬랙에 올림. (작업중)
개인|Driver|오하준|P146|11/26/2024|11/27/2024|0.75|12동 라운지, 300동 카페드림|517b2a0|-|캔버스 렌더링 위치 수정
개인|Driver|오하준|P78|11/26/2024|11/27/2024|2.5|12동 라운지, 300동 카페드림|6c6ad07|-|맵 클리어 UI 발전시킴(SF느낌의 버튼 배경 이미지를 무료로 다운로드 받을 수 있는 곳을 찾다가 잘 안보여서 직접 제작함)
개인|Driver|오하준|P76|11/26/2024|11/27/2024|0.5|12동 라운지, 300동 카페드림|6c6ad07|-|게임 오버 UI 발전시킴(맵 클리어 UI와 게임 중 버튼이 보이는 것에서 비슷하다고 생각해 같은 이미지를 이용해 제작함)
PP|Pair|박세현, 이민재|P80~82,P121|11/27/2024|11/27/2024|2.5|27동|e9bf579|[링크](https://drive.google.com/file/d/1g398IrVgH0nxL8E-Davq7JmwaSK9ZuMk/view?usp=sharing)|Tutorial Map 수정, HP/Ammo/Alert 단계에 맞춰 UI 보이도록 설정
PP|Pair|박세현, 이민재|P77,P79|11/27/2024|11/27/2024|2|서울대입구역 커피빈|e67c470|[링크](https://drive.google.com/file/d/1XFF6bISCTW7kTC1QQ3OoYhJ-N7edNCJx/view?usp=sharing)|현재 미션 상황에 맞게 미션이 등장하고 사라지도록 UI 설정
PP|Pair|박세현, 이민재|P130|11/27/2024|11/27/2024|0.25|서울대입구역 커피빈|-|[링크](https://drive.google.com/file/d/1Q3e4IyZCzXNtBvI4QeDK7YDdmr3vUTAV/view?usp=share_link)| 총을 위로/아래로 든 애니메이션 생성 완료 / 자세별 조건 지정 필요(작업 중)
개인|Driver|오하준|P78|11/27/2024|11/27/2024|0.75|집|1f130ca|-|맵 클리어 UI 버그 수정([관련 링크](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/24#issuecomment-2503269450))
PP|Pair|박세현, 이민재|P130|11/28/2024|11/28/2024|2.5|구글 미팅|7cf2870|[링크](https://drive.google.com/file/d/18nvL7B6SNRvDEaMFmS4UrDQiUaJ9I-uE/view?usp=sharing)| 총을 플레이어와의 상대 위치에 맞줘 위로/아래로 들고 사격하도록 변경.
개인|Driver|편예빈|P131|11/27/2024|11/27/2024|0.85|집|34a8e74|-|NPC 레이저 효과음 완료 (테스팅 구현x)
개인|Driver|편예빈|P137|11/27/2024|11/27/2024|0.25|집|34a8e74|-|드론 체력 감소 효과음 완료 (테스팅 구현x)
개인|Driver|편예빈|P83|11/29/2024|11/29/2024|1|집|-|-|튜토리얼 맵 UI 시나리오 짜고 필요한 변수들과 유니티와 어떻게 상호작용할 것인지 브레인스토밍
PP|-|오하준, 편예빈|P148|11/29/2024|11/29/2024|1.5|온라인 Zoom|-|[링크](https://drive.google.com/file/d/1LUbH1P4vZiGqNXoOmxckbV3GJBaEX8d9/view?usp=drive_link)|유닛 테스트 회의 및 구현 확인
개인|Driver|편예빈|P83|11/29/2024|11/30/2024|5.3|집|-|-|튜토리얼 맵 UI Rive 애니메이션 제작 완료 및 유니티에 업로드 (작업중)
PP|Pair|박세현, 이민재|P147|11/29/2024|11/29/2024|2|37동|b164634|[링크](https://drive.google.com/file/d/1tqBK1-ctGrId3qD9p_Y3vbVM8uWMTE6_/view?usp=sharing)|HP UI 관련 Integrated Test 코드 작성 및 실행
개인|Driver|오하준|P78|11/30/2024|12/1/2024|0.4|집|-|-|맵 클리어 불러오는 부분 작성 ([슬랙 링크](https://2024fallswppimo.slack.com/archives/C07R3BZ8GUU/p1732979024323669))
개인|Driver|오하준|P145|12/1/2024|12/1/2024|0.25|집|d33a7e8|-|린터가 C#만 확인하도록 변경
개인|Driver|편예빈|P83|11/30/2024|12/01/2024|10|스플24스터디카페 한티역|d7237ac|-|튜토리얼 맵 UI, Rive 애니메이션 완료
개인|Driver|오하준|P145|12/1/2024|12/1/2024|0.25|집|29cc1e6|-|린터 오류 수정 및 테스트
PP|-|오하준, 편예빈|P148|12/1/2024|12/2/2024|1|온라인 Zoom|34f665e|[링크](https://drive.google.com/file/d/1x25IerbQJkOG35lcpzKw8E-RUjGXa0YY/view?usp=drive_link)|드론 데미지 효과음, NPC Shooting 관련 Unit Test 작성 및 테스트 완료
PP|-|오하준, 편예빈|P149|12/1/2024|11/2/2024|2|온라인 Zoom|704fc1b|[링크](https://drive.google.com/file/d/1x25IerbQJkOG35lcpzKw8E-RUjGXa0YY/view?usp=drive_link)|맵 클리어 UI 관련 Integrated Test 작성 및 테스트 완료
PP|Pair|박세현, 이민재|-|12/3/2024|12/3/2024|3.25|서울대입구역 커피빈|55eb691|[링크](https://drive.google.com/file/d/13n2Y_p98DpSyPBXWSzrmKaMvawmX-y8b/view?usp=sharing)|main branch와 ui-implementation-3 branch의 merge 중 conflict 해결