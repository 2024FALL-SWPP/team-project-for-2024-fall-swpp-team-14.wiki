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
|개인|Driver|오하준|P158|12/04/2024|12/05/2024|3|집|-|-|Mac 환경 내에서 현재 구현물 확인 불가 이슈. 스프린트3 페어2 브랜치 구현물을 페어1에서 받아서 실행하려고 할 때, MapV2 오픈 시 무한 로딩 이슈가 발생함을 확인. 스크럼 미팅 진행 중 확인해본 결과 현재 PC 플랫폼 차이 및 Rive 관련 이슈 의심 중.-> 현재 RiveAnimationManager.cs 코드를 분석해본 결과 카메라에 command buffer를 다는 부분 코드에서 윈도우에선 괜찮은데 맥에선 응답없음 현상이 발생하는 것을 확인함. graphics api(metal)관련 문제라면 해결이 쉽지 않아 보임|
|개인|Driver|편예빈|P165|12/05/2024|12/05/2024|0.75|300동 스터디실4|6e890fc|-|초기화면 에러 디버깅 완료. 아직 다른 작업에 영향을 주었는지 체크 필요.|
|개인|Driver|오하준|P158|12/06/2024|12/06/2024|1|집|-|-|Mac 환경 내에서 현재 구현물 확인 불가 이슈 관련해 그래픽스 api 관련 문제라면 현재 맥에서 사용중인 것으로 보이는 Metal 말고 다른 걸 사용할 수 있는지 확인, 아니면 다른 방법으로 해결할 수 있을지 찾아봤지만 현재 실패했고 추가로 시도한다면 시간이 더 많이 들 것 같다고 판단해 중단함
|개인|Driver|편예빈|P165|12/07/2024|12/07/2024|0.25|아펜즈 서초교대역점|-|-|초기화면 디버깅 완료|
|개인|Driver|오하준|P176|12/08/2024|12/09/2024|2.5|집|4ddd134|-|드론의 상호작용 대상이 화면 가운데에 와야 함을 테스트하기 위해, 노트북 물체를 이동시켜 상호작용 가능 메시지 뜨는 걸로 Integrated 테스트
|개인|Driver|오하준|P161|12/08/2024|12/09/2024|0.75|집|6f4400d|-|튜토리얼 미션 수행 과정에서 마지막 미션인 컴퓨터 상호작용(2번째 상호작용)이 작동하지 않아 마지막 미션 클리어 및 맵 클리어가 되지 않는 오류 해결. 변경하지 않은 다른 부분에는 이상이 없는지 테스트함.
|개인|Driver|오하준|P167|12/08/2024|12/09/2024|0.5|집|19e7595|-|게임 시작화면, 맵 선택 화면용 BGM을 추가하기. 이를 통해 기존에 아무런 소리가 나지 않으니 굉장히 심심하게 느껴지는 부분을 보완해 게임성을 높임. (예빈님이 이전에 찾아둔 BGM 에셋 활용 참고)
|PP|-|오하준, 편예빈|P154|12/09/2024|12/09/2024|0.25|카페드림 300동|-|[링크](https://drive.google.com/file/d/1oGwuqq5BEjEWIs_rEoW47q8VXzCIjzAr/view?usp=drive_link)|상호작용 후 시선 아래 이동에 대한 시선 변동 수정하려고 했으나 머지 과정 중에 자동으로 고쳐진 것을 확인함
|PP|-|오하준, 편예빈|P157|12/09/2024|12/09/2024|1|카페드림 300동|-|[링크](https://drive.google.com/file/d/1oGwuqq5BEjEWIs_rEoW47q8VXzCIjzAr/view?usp=drive_link)|Interaction Manager를 당초 설계 Singleton 패턴 적용했다가 수정되며 코드가 혼잡해져 정리를 진행
|개인|Driver|편예빈|P159|12/09/2024|12/09/2024|0.3|집|-|-|Rive 파일 수정: Alert bar, next narration trigger|
|개인|Driver|편예빈|P159|12/09/2024|12/09/2024|1.75|300동 카페드림|3a7c10e|-|튜토리얼 UI next narration trigger, robot 수정, GUI 에러 수정|
|개인|Driver|편예빈|P159|12/11/2024|12/11/2024|2|302동|5dbce16|-|튜토리얼 UI 나레이션 잘못 진행되는 것 수정|
|PP|-|박세현, 이민재|P168|12/11/2024|12/11/2024|2|스타벅스 서울대입구역8번출구점|-|[링크](https://drive.google.com/file/d/1l8Ey1DHooRapIkOU9oW4hxihBYxUZpc1/view?usp=sharing)|게임 산출물의 Export 방법 등에 대한 조사 및 테스트 / Target System에서 실행 가능하도록 .exe 파일 생성 및 작동 확인|
|PP|-|박세현, 이민재|P160|12/12/2024|12/12/2024|2|스타벅스 관악 서울대입구R점|-|[링크](https://drive.google.com/file/d/1v9E4qVbSaFZe5hG1fXcFCSHa_1RlPDWT/view?usp=sharing)|맵 선택 화면에서 특정 미션을 클릭하거나, 혹은 특정 미션 수행 중 게임 오버가 되었을 때, 전체 게임의 초기 지점이 아닌 해당 미션의 초기 시작점에서 재시작하며, 인게임 미션 UI도 해당 미션부터 재시작하는 것으로 조정|
|PP|-|박세현, 이민재|P178|12/12/2024|12/12/2024|0.75|스타벅스 관악 서울대입구R점|d8b3319|[링크](https://drive.google.com/file/d/1W8QkPD7BItvgKNpQsov-Ryx-NLutn6cl/view?usp=sharing)|특정 지점 시작/재시작 시 드론 위치 의 설정이 정확하게 되는지 확인|
|PP|-|박세현, 이민재|P156|12/12/2024|12/12/2024|1|일커피 서울대입구점|cf32e5f|[링크](https://drive.google.com/file/d/1jmOYLYChFm4dC9C8sYmZhpCQGhELCd7T/view?usp=sharing)|에너미 컨트롤러의 자세별 코드 중 동일한 부분(Setter/Getter, AlertOne/Two/Three 등)을 상위 클래스로 통합.|
|개인|Driver|편예빈|P177|12/14/2024|12/15/2024|3.5|집|2db39f8|-|Tutorial Spacebar Unit Test 완료|
|PP|-|박세현, 이민재|P162|12/15/2024|12/15/2024|0.5|커피어반|-|[링크](https://drive.google.com/file/d/1wwABGEwG8E1AsG4VD0yBZynN-jus0Lw2/view?usp=sharing)|튜토리얼/메인 맵 클리어시 맵 클리어 UI 표시|
|PP|-|박세현, 이민재|P164|12/15/2024|12/15/2024|0.5|커피어반|0bb0fe1|[링크](https://drive.google.com/file/d/1JYDj2vgQHg9bllk486n3QGyHMWqNQ3nd/view?usp=sharing)|메인맵 Mission 3에서 탈출 루트에 대해 명확히 Rive 문구를 수정|
|PP|-|박세현, 이민재|P163|12/15/2024|12/15/2024|0.5|커피어반|-|[링크](https://drive.google.com/file/d/1Y8zOTO0qP66S8VUa6poJF0b1FIubV1MN/view?usp=sharing)|메인 맵 노트북 상호작용 미션 시 화면을 가리는 UI 비활성화|
|PP|-|박세현, 이민재|P166|12/15/2024|12/15/2024|1|커피어반|173ef6d|[링크](https://drive.google.com/file/d/1AT1EIrHfDp4mfo2M72LnBOOXvAjACJw0/view?usp=sharing)|메인맵 마지막 탈출 미션 수행 시 BGM 변경|
|PP|-|박세현, 이민재|P179|12/16/2024|12/16/2024|1|스타벅스 서울대입구역점|-|[링크](https://drive.google.com/file/d/1SX0SZ9Gn1zUqbFyiKO_QYI2FFIFg9_uj/view?usp=sharing)|메인 맵의 종료 후 메인 메뉴로 돌아가서 다시 게임을 실행하는 상황을 가정, 음악과 UI가 정상적으로 출력되는지 확인하는 코드 작성|
|PP|-|박세현, 이민재|P169|12/16/2024|12/16/2024|0.5|스타벅스 서울대입구역점|-|[링크](https://drive.google.com/file/d/1JDabEOc2G0yDr3LPxscdfEo2wPrzuODd/view?usp=sharing)|[최종적으로 제출할 게임 산출물을 Export하여 제작합니다.](https://drive.google.com/drive/folders/1WHFE8fqpf-nQipR6b9ocflIHahMYhMnx?usp=sharing)|
|PP|-|박세현, 이민재|P169|12/16/2024|12/16/2024|0.75|스타벅스 서울대입구역점|7609ed4|[링크](https://drive.google.com/file/d/1JDabEOc2G0yDr3LPxscdfEo2wPrzuODd/view?usp=sharing)|Tutorial Map의 3번째 문이 안 열리는 버그 해결|
|개인|Driver|이민재|P182|12/16/2024|12/16/2024|0.75|기숙사|2f0bc79|-|Enemy Death Sound 재생되지 않는 버그 해결|
|개인|Driver|오하준|P95|12/17/2024|12/17/2024|2|집|58ee893|-|튜토리얼 미션 수행 플레이 테스트 진행|
|개인|Driver|박세현|P93|12/17/2024|12/17/2024|1.5|집|0074904|-|인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행|
|개인|Driver|박세현|P96|12/17/2024|12/17/2024|1.5|집|16ec4f7|-|맵2 미션 1,2 수행 플레이 테스트를 진행|
|개인|Driver|이민재|P98|12/18/2024|12/18/2024|1.0|기숙사|48ec05a|-|맵2 미션 3 수행 플레이 테스트를 진행|
|개인|Driver|이민재|P99|12/18/2024|12/18/2024|0.75|기숙사|940a82a|-|맵2 미션 4 수행 플레이 테스트를 진행|
|개인|Driver|편예빈|P92|12/18/2024|12/18/2024|1|302동 3층|a3a9ddf|-|UI Test(1) Screen UI 테스트 진행|




