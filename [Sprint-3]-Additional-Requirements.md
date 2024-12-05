# 디자인 패턴 (스프린트 2~)
## 디자인 패턴 관련 지식 공유 (스프린트2에 공유 진행)
> 디자인 패턴 관련 내용은 아래와 같이 PM이 수업 내용을 정리하여 팀원에게 공유하여, 팀원이 개발 과정에서 해당 내용을 충분히 숙지할 수 있도록 하였습니다.

<br/>

### 디자인 패턴 공유 일정 및 관련 증빙 (스프린트2)
* 1차 공유: [11월 7일 킥오프 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Kickoff-Meeting#%EB%94%94%EC%9E%90%EC%9D%B8-%ED%8C%A8%ED%84%B4)
* 2차 공유: [11월 11일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#%EB%94%94%EC%9E%90%EC%9D%B8-%ED%8C%A8%ED%84%B4-%EA%B4%80%EB%A0%A8-%EC%88%98%EC%97%85-%EB%82%B4%EC%9A%A9-%EC%B6%94%EA%B0%80-%EC%A0%84%EB%8B%AC-by-pm)
* 3차 공유: [11월 14일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#1113-%EC%88%98%EC%97%85-%EB%82%B4%EC%9A%A9)

<br/>

### 디자인 패턴 공유 내용 종합 (스프린트2)
* Design Patterns
    * 의미) Code-level에서 어떻게 Architecture를 디자인해 재사용성을 높이고, 버그를 줄일 수 있는가
        * 코딩하다보면 나오는 반복적인 문제들(재사용성, 버그, 보안 이슈 등)과 해결방안에 대한 Set
    * **OOP를 위한 SOLID 디자인 원칙**
        * **Single responsibility principle | 단일 책임의 원리**
            * 하나의 class는 가능하면 하나의 기능만을 담당하도록 한다. (이상적 관점)
            * class의 이름과 내용을 보면 쉽게 그 기능을 알 수 있게 해야 한다.
            * 같은 선상에 있는 것을 다루는 게 아니라면 나눠서 class를 사용하자.
        * **Open-closed principle**
            * 어떠한 오브젝트, 인스턴스에 대해서 확장은 쉽게 만들고, 외부에서의 수정은 막아야 한다.
            * 하나의 Class로 정의하기보다 하나의 Interface에 대한 여러 개의 하위 class로 정의해 확장성을 가질 수 있다. 이럴 경우 새로운 class에 대한 정의만 하면 Client쪽의 코드는 수정할 필요가 없어진다.
        * **Liskov substitution principle**
            * T 클라스의 인스턴스 x가 특정 성질을 가지면, T를 상속한 S 클라스의 인스턴스 y도 성질을 만족해야 한다.
            * 어떤 클래스를 상속하여 새로운 클래스를 만들 떄 부모 클래스의 기능을 Override하더라도 그 기능의 본질을 바꿔서는 안된다. 따라서 자식 클라스를 부모 클라스로 대체하더라도 여전히 코드는 작동해야 한다.
            * 상위 클래스에는 소속 클래스 모두가 구현할 수 있는 것만 남기고, 일부만 사용 가능한 것들은 그를 묶을 수 있는 새로운 하위 범주로 묶어서 정의 체계를 구성한다.
        * **Interface segregation principle | 인터페이스 분리 원칙**
            * 클라이언트는 사용자 않는 불필요한 인터페이스를 가지고 있어서는 안된다. 
        * **Dependency inversion principle | 의존 역전 원리**
            * 클래스를 직접 가져와 쓰기보다 인터페이스를 선언하고, 인터페이스를 가지고 기능을 수행하라.
            * 클라이언트/하이레벨 코드는 클래스 자체보다 인터페이스 선언을 하고 기능을 수행하라.
            * 하이레벨 코드에서 인터페이스를 접근하면, 동일 기능을 재사용할 수 있고, 코드 수정 시 하이레벨까지 같이 수정할 필요가 없어진다. 하이레벨 코드의 의존성을 위로 올려 없애주는 원리이다. 
    * **Gangs of Four (GoF) 디자인 패턴**
        * **Creational Patterns**: 클래스/인스턴스를 새롭게 계속 new하고 만들 때 그 효율을 위한 패턴
            * **Factory patterns**: 클래스/오브젝트를 확장성 있게 찍어내는 방식
                * 인터페이스를 통해 구체적인 구현체에 접근해서 찍어내는 방식
                * 매번 새로운 클래스를 추가할 때마다 클라이언트 코드를 수정하지 않아도 되도록
                * 복사/붙여넣기가 아닌, 조건 분기가 많은 인스턴스 생성 부분을 하나의 별도의 클라스로 생성.
                * **Abstract Factory**
                    * 자동차에서 특정 spec을 만족하는 여러 제품 중에 아무 타이어나 부착할 수 있듯, Factory가 여러개 있는 경우 적용 가능. (creating families of related or dependent objects without specifying their concrete classes)
                    * 클라이언트는 인터페이스만 가지고 코딩을 할 수 있도록 하나로 abstraction. 
            * **Builder**: 별도의 Builder를 생성해 편하게 오브젝트를 생성
                * 클래스 생성자의 인자가 많이 들어가는 경우
                * 생성자를 분화하여 필요한 인자만 받을 수 있도록
                * 생성자 인자의 입력 순서와 상관없이 찍어내고 싶을 때
                * (우회 방안) 인자를 dictionary로 만들기
            * **Prototype**: 기존에 만들어진 인스턴스를 복제하여 다른 것을 만들고 싶을 때
                * 클래스 자체가 복제 기능을 제공하도록 코딩해야 한다는 주장
                * 클라이언트가 직접 field를 옮겨오는 귀찮음 + 인스턴스의 private field 접근 불가 문제
                * 프로토타입(정확히는 CarPrototype)이라는 인터페이스가 클론 메서드를 가지고, 새로운 클라스는 프로토타입 인터페이스 기반으로 만들어짐. 
            * **Singleton**: 유일성 보장
                * 특정한 클래스에서 인스턴스를 만들 때, 인스턴스 하나가 코드 전체/프로젝트 전체에서 unique(유일)하기를 바라는 경우 그 유일성을 보장하는 방법
                * Unity SoundManager, AssetManager 등과 관련됨. 
                * 생성자가 private으로 설정되어 외부에서의 생성자 호출 방지. 
                * 생성자 대신 getInstance()를 가져오게 해서 유일하게 존재하도록 보장.
                * 멀티 스레드 환경에서 문제 발생하므로 유의
                    * synchronized 등으로 조건을 Double-check하거나 / volatile 키워드 사용하는 방법 등으로 해결
        * Structural patterns
            * Adapter
                * 클라이언트 코드 내의 인터페이스와 같은 기능을 제공하는 다른 요소가 존재할 때, 그 둘 사이를 연결하는 Adapter를 마련해 클라이언트 코드의 수정을 최소화
            * Facade(파사드)
                * 복잡한 것들을 둘러싸, 실제 사용자가 필요한 하나의 통합된 하이-레벨 인터페이스로 제공한다. 예를 들어, 구성 요소가 매우 많을 때, 각 기능별로 만든 class들을 모두 개별적으로 불러서 처리하지 않고, 많은 기능들을 하나로 통합하는 Class를 생성해, 사용자는 그 통합 class만 부르도록 한다.
                * 단일 책임의 원리에 따라, class가 많이 생기게 되는 게 필연적이므로, client의 오버헤드를 줄여 보완하기 위해 파사드를 활용해 통합된 인터페이스를 제공.
            * Decorator
                * 하나의 인스턴스를 다른 인스턴스로 반복적으로 감싼다. Wrap an instance with another instance iteratively.
                * 필요 상황) 개별적으로 다양한 경우의 수를 모두 subclass로 naive하게 만들면, 무언가 새로운 것을 추가할 때마다 subclass를 하나 만들어야 하고, 사용자가 기존에 없는 것을 요구하면 계속 새로운 class를 추가해야 함. 각 옵션을 boolean으로 다 갖도록 하면 문제가 조금 완화되지만, 여전히 한계가 존재(옵션의 개수가 1개가 아니라 bool로 표현 어려울 수도. 그렇다고 list로 확장하는 것은 부적합.). 여전히 새로운 옵션 종류 추가되면 주된 클라스를 수정해야 함.
                * What if... 옵션 중 일부를 제거하고자 한다면? (버프, 디버프 등)
                    * 해당 경우(ex. 게임 내 아이템 적용 구현)에는 적합하지 않은 것으로 보임.
            * Proxy (대리인, Agent, 대체)
                * 원하는 기능을 대신해줄 수 있는 대체재를 정의하고, 그에 무언가를 더해 추가 기능을 제공해주고자 할 때 혹은 Access를 관리하고자 할 때 등
                * ex. 작업 중이라는 사실을 알려주고자 이미지 로딩 작업 외에 추가적으로 Progress Bar 제공) 
            * Composite (복합체)
                * Tree 구현과 유사하게, Leaf가 우리가 다루는 실제 구성 요소이고, 가 Leaf들이 모여 특정 요소를 이루고, 그것들이 계층적으로 모여 하나를 이루는 형태. 
                * 각 결합체 및 개별 구성 요소를 모두 동일한 양식(인터페이스)으로 코딩하는 방식. Compose one or more objects with the same interface.
                * Character Skeleton을 이런 형태로 구성할 수 있음. 
        * Behavioral patterns (행동 패턴): 클래스와 인스턴스의 행동을 다룸
            * Visitor
                * visitor는 클래스가 어떤 기능을 할지 미리 정의하지 않고, 나중에 무엇을 할 지, 어떤 기능이 추가될 지를 확정하지 않고 동적으로 사용하기 위함.
                * 기능 추가 시 해당 클래스를 상속받는 서로 다른 visitor들로, 원하는 기능 추가 수만큼, 만들어 간단히 추가할 수 있음.
            * Iterator
                * sequential한 것을 순서대로 접근할 때에 사용. 
                * 클라이언트 입장에서는 다양한 순서 기반 자료구조들을 동일한 인터페이스로 편하게 사용. 
            * Observer
                * 일대다 의존성이 존재하는 인스턴스 간에서 한 인스턴스의 상태 변화를 업데이트할 때에 사용. 
                * 상태 변화가 적거나, 혹은 많더라도 모두 트래킹이 필요하면 사용하기에 적합한 기법. 
                    * <->상태 변화가 많고, 트래킹 불필요하면, 주기적으로 값을 불러오는 게 나음.
            * Strategy
                * 같은 기능을 하는 여러 개의 알고리즘이 있다면, 필요에 따라 바꿔 쓸 때 깨끗하게 코딩하는 방법
                * 새로운 알고리즘을 추가할 때마다, 전략을 넣어둔 Context를 매번 고치지 않도록, 하나의 전략 인터페이스를  구현하고 개별 전략은 이를 상속 받도록 구현하면, 사용자 입장에서 전략을 set하고 perform하도록 수정.
                * 기능 확장 시 또 인터페이스를 상속하는 새로운 개별 전략을 구현하면 됨.
<br/>

## 디자인 패턴 관련 실제 코드 반영 내용 (스프린트3)
> 금번 스프린트에 진행된, PR 17, 19, 21, 24, 28, 37, 38, 26에서 정리된 디자인 패턴 관련 내용을 정리합니다. 해당 태스크를 담당한 개인 혹은 페어가 개발을 진행한 후, 작업자가 속한 페어의 내비게이터가 디자인 패턴이 반영된 부분에 대해 요약 서술하여, PR 리뷰 코멘트를 다는 형태로 작업되었습니다.

### [PR17] Feat: 드론의 죽음 관련 기능 구현, 디버깅
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/17#issuecomment-2491851027

이 PR에서는 기존에 있던 클래스나 프리팹을 수정하는 작업이 대부분이었기에 디자인 패턴을 많이 활용하지는 못했지만, 아래와 같은 패턴을 사용했다. <br/>

State Pattern: 드론의 현재 상태를 여러개의 boolean 으로 관리하기보다 하나의 변수 droneGameState 로 계속 상태관리를 효율적으로 했다. 코딩할 때 사용하기 더 편리하기도 하고, 나중에 상태 변수를 더 추가하기에도 편리하기에 이 디자인 패턴을 사용했다. <br/>

<br/>

### [PR19] Feat: Enemy Implementation Stage 3, Main Map Fix, Interacting Server Indicator
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/19#issuecomment-2500951152

EnemyGenerator.cs: 추후 비활성화된 경비병의 개수나 위치가 변동되어도 사용 가능하도록 enemyList라는 List에 경비병을 관리하여 재사용성을 고려했다.<br/>

MainMapManager.cs: GameObject의 내용이 변할 때를 대비하여 public으로 지정하고 Prefab에서 연결해두는 방식이 아닌 FindWithTag, Find 함수를 사용해 해당 GameObject를 불러오는 방식을 사용하였다.<br/>

PatrolEnemyController.cs/StandingEnemyController.cs/WorkingEnemyController.cs: alertState가 3이 되는 조건을 main map의 server가 상호작용을 완료하였을 때로 지정하고, state가 3일 때 항상 플레이어를 향해 이동하고 일정 거리 이내에서 사격하는 코드를 추가하였다. 이를 AlertThree() 함수로 Wrapping하여 AlertZero(), AlertOne(), AlertTwo() method와의 Convention을 맞추고, 재사용하기 쉽도록 각 코드에서 작성해 두었다.<br/>

<br/>

### [PR28] Feat: P75, P131, P137
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2506878517

(P131, P137) 소리를 발생시키는 부분은 각 오브젝트에서 담당하게 하여 오류가 발생할 가능성을 줄이고, 관리하기 쉽도록 하였다.<br/>

(P75) Assets/Rive/RiveScreen.cs에서 Rive의 StateMachine 변수를 가져와 이 값에 따라 미션으로 이동하게 함으로써 스크립트의 복잡성을 줄였다.<br/>

<br/>

### [PR37] Feat: P83 Tutorial UI Implementation
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issuecomment-2509630311

DataTransfer.skiptoTutorial2에서 static 변수를 이용해 다른 스크립트에서 이 값을 읽고 쓸 수 있도록 했다. <br/>

Assets/Rive/RiveScreenTutorial.cs에서는 Rive 에셋을 이용해 게임 화면에 보이는 UI에 집중하였다. <br/>

Assets/Scripts/TutorialUIManager.cs에서는 튜토리얼 미션의 진행에 필요한 작업들을 진행하는데 집중하였다.(Single responsibility principle) <br/>

<br/>

### [PR26] Feat: P77, P79, P80, P81, P82, P121, P130 - UI 구현 및 튜토리얼 맵 업데이트, 적 개체의 상하 조준 구현
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2508865222

> 이번 PR에 포함된 코드들은 기존 코드의 연장선상으로 작업한 내용이 많아 Sprint 3에 추가된 testing 외에는 디자인 패턴에 대한 코멘트가 별로 없지만, RiveAnimationManager.cs 코드는 이번 스프린트에서 모두 구현한 코드이기에, 해당 코드에 대한 디자인 패턴 적용 내용을 코멘트(코드 분리를 통해 Single responsibility principle를 지킨 점 등)하였습니다.

RiveAnimationManager.cs : Main map의 모든 rive 객체들을 관리하는 코드. Rive 파일들을 화면에 표시하는 데 필요한 모든 class들을 배열을 사용해 관리한다. 각 class마다 길이가 rive 객체들의 총 개수인 배열이 있고, 배열의 각 element는 class instance이다. m_file, m_artboard, m_stateMachine 등의 배열 참조.
Awake 함수에서 Rive 파일들을 화면에 표시하는 데 필요한 객체들을 instantiate 한 후 DrawRive 함수를 사용하여 각 Rive 객체마다 화면의 지정된 위치에 표시한다. 이후 Update 함수 내에서 플레이어 drone 혹은 현재 scene의 상태에 대한 정보를 가져와 해당 상태에 필요한 Rive 객체를 생성하거나, Rive 객체 내의 animation을 실행하거나, Rive 객체의 상태(StateMachine 내부의 값)를 조정해 준다. 해당 코드 작성 시 Rive 객체들을 화면에 표시하는 기능들은 모두 DrawRive() 함수에서, import 시 객체의 축 방향을 맞춰 주는 것과 관련된 구문들은 모두 flipY() 함수에서 진행하는 등의 코드 분리를 통해 Single responsibility principle를 지켰다. <br/>

<br/>

-----------------------

<br/>

# 테스트 (스프린트 3~)
## 테스팅 관련 지식 공유 (스프린트3에 공유 진행)
> 디자인 패턴 관련 내용은 아래와 같이 PM이 수업 내용을 정리하여 팀원에게 공유하여, 팀원이 개발 과정에서 해당 내용을 충분히 숙지할 수 있도록 하였습니다.

<br/>

### 디자인 패턴 공유 일정 및 관련 증빙 (스프린트3)
* [11월 28일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#1127-wed-testing-week-7)

<br/>

### 디자인 패턴 공유 내용 종합 (스프린트3)
#### 11/27 (Wed) Testing Week 7
* Types of testing: 테스팅을 바라보는 관점별 분류
    * Purpose: 테스팅의 목적
        * Functional testing
            * 기능을 똑바로 수행하는가, 인풋에 대한 올바른 아웃풋이 나오는가
        * Performance testing
            * 기능 수행에 대한 시간/메모리 소요
        * Usability testing
            * 사용자(소프트웨어 실사용자 혹은 모듈을 사용하는 내부 협업자)가 사용하기 쉬운가
        * Acceptance testing
            * 유저스토리는 사용자의 사용 시나리오이자 스펙. 해당 스펙을 만족하는지. 
        * Compatibility testing
            * 다양한 플랫폼/하드웨어에서 같은 기능으로 올바르게/ 적정 퍼포먼스로 동작하는 지를 확인
    * Scope: 테스팅의 범위
        * Unit testing
            * 코드 작성 기준 function 혹은 class 등 최소한의 단위에 대한 테스트
        * Integrated testing
            * 유닛을 모여 큰 기능을 만들면, function/class 간 데이터 상호 교환, 인터페이스, 모듈에 대해 테스트
        * End-to-end testing
            * 전체 SW의 input/output 테스트를 진행
            * 어떤 시스템의 입력과 출력에 대한 끝에서 끝까지의 테스트
    * Environments: 테스팅 환경
        * Local tests
            * 통신/인터넷을 사용하지 않고 로컬에서 임의로 테스트
        * Instrumented tests
            * 통신/인터넷 사용, 혹은 타겟 하드웨어 상에서 테스트
    * Prior Knowledge: 코드의 내용을 아는가 모르는가
        * White box testing
            * 코드를 알고 있으므로 구현 코드 일부만 잡아서 동작 여부 확인 (Unit 테스트)
            * 다양한 상용 도구가 존재 (언어마다 툴이 다양함) + 개발 툴, IDE 등에도 플러그인으로 있음.
        * Black box testing
            * 구현에 상관없이 input에 대한 올바른 출력이 나오는지 확인
            * 개발을 하지 않은 다른 팀/페어에서 퀄리티 체크를 하는 과정에서 하는 테스트
    * Subject: 테스트의 주체
        * Manual test
            * 실제 사람이 수행하는 테스트. 게임 개발 시 코드 단위 검증보다 실제 게임에서 일어나는 이벤트를 자동화하기 어려워 플레이해가며 테스트를 많이 하는데 이것도 매뉴얼 테스트의 일종.
        * Automated test
            * 테스트 케이스 페어를 미리 준비하거나, 랜덤 넘버로 입력하는 등의 형태로 자동화
            * 웹 프로그래밍 시 브라우저에서 랜덤하게 점을 찍어가며 정상 작동하는지 테스트하기도
            * 테스트 주체가 사람이 아닌 컴퓨터
            * 게임의 경우 내부 코드 차원에서는 자동화 테스트를 많이 하고, 실제 플레이는 전문 매뉴얼 테스터가 수행
            * return value가 없더라도 그 function이 실제로 잘 불리는지, 몇번 불렸는지를 테스트 가능
            * LLM 활용해 자동으로 버그 찾기 & 디버깅은 최신 리서치 토픽. 
* Test Strategies: 테스트 방법
    * Fault injection
        * 잘못된 입력을 임의로 만들어 넣어주는 경우 (프로그램이 죽는지, 예외 처리를 잘 하는지 체크)
    * Fuzz testing
        * Fuzz란 입력 값을 랜덤하게 넣는 것. 주어진 입력의 domain 내 혹은 바깥에서 가상으로 랜덤 생성 후 테스트. 
    * Mutation testing
        * 만들어둔 코드를 임의로 변경해서 상수 값 혹은 코드 순서 등을 변경해 주어진 테스트 케이스를 돌리는 형태의 테스트. 코드를 잘 구현했다면 코드 변형에 따른 오류가 나야 하는데, 코드 변형해도 오류가 없다면 변형 부분에 잘못된 부분이 있을 것이라고 리포트하는 방법론. 
        * 필요 없는 코드를 작성하지는 않았는지를 검증하게 됨. 
        * 코드가 잘못되었거나, 테스트케이스가 충분하지 않거나를 알 수 있음.
* Testing for our project
    * Unit testing
        * 하나의 함수, 클래스, 메서드에 대한 기능 테스트
            * 복잡도가 낮을 것이므로, 테스트는 빠르게 수행됨. 
        * 다 커버하지는 못하고 랜덤하게 만들더라도, Edge 케이스를 잘 고려하는 것이 중요
            * 에러, 엣지 케이스, 입력의 Edge에 대해 케이스를 많이 만들어 동작을 확인
        * 특정한 함수나 클래스만 테스트하게 되면, 그 기능이 독립적이지 않을 경우 (특정한 다른 모듈에서 만든 기능이 날라와서 입력이 되는 경우 혹은 펑션 내 특정 줄이 다른 모듈을 콜해 제대로 리턴하면 활용하는 경우) 테스트 결과가 지금 테스트하려는 코드뿐만 아니라 다른 모듈에도 의존적이므로 유의.
            * 이 경우, Solitary test 형태로 그런 의존되는 모듈의 경우 가상으로 처리하여 연결을 끊고 독립 테스트 진행하는 경우도 있음
    * Test doubles
        * 테스트 더블에 대한 이해
            * Stunt Double(위험 액션을 대행하는 스턴트맨), Digital Double(현실에 존재하는 것에 대한 디지털 복제본)과 같이, 특정한 모듈을 모사할 수 있는, 내가 컨트롤 가능한 범위 내에서 모사할 수 있는 가짜 모듈을 의미. (모듈을 모사하는 모듈)
            * 실제 모듈은 복잡하게 얽혀 있을 수 있지만, 의존성을 모두 끊고 내가 제어할 수 있는 모사본을 만들어 예측 가능한 형태로 고정하고, 실제 테스트하고 싶은 모듈만 독립적으로 테스트하는 방법론
        * Test Double Types
            * Dummy
                * 아무것도 하지 않는 더미 (return value가 없어도 되는 경우에 활용 가능)
            * Fake
                *  특정한 기능을 하는 모듈에 대한 의존성을 끊기 위해, 그 모듈 대신 동일 기능을 하되 구현을 다르게 한 것으로 대체하는 것. 모든 기능을 다 logically 동일하게 구현했으나 다른 구현을 사용하는 경우.
                * 파일 시스템 혹은 네트워크의 경우에 많이 활용. 
                * 예시) 진짜 모듈을 사용해 테스트하면 의존성으로 오래 걸릴 것이므로, 가짜 모듈을 만들어 기능 구현은 100% 하되 디스크에 write하지는 않고 메모리 내에서 이뤄지도록 연산을 구현해 대체하는 형태.
            * Stub
                * return true/false와 같이 특정 로직에 의해서, 혹은 우리가 강제로 constant를 심어 원하는 값을 return하도록 강제하는 경우
                * 실제 인스턴스/모듈의 진짜 복제본을 만들기보다, 프로덕트의 껍데기 MockUp과 같이, 필요한 모듈의 Mock을 인스턴스로 만들고, 실제와 동일한 인스턴스가 아닌 샘플 리턴값만 리턴하는 Mock을 활용할 수 있음. Mock을 활용하는 방법론은 테스트용 리턴 값을 조작하기 더욱 편리하게 만듦. 
            * Spy
                * Stub와 동일한데, 대신 내부적으로 원래 해야 하는 기능에 대해, Stub와 같은 조직 외에 내부 tracking 및 로그를 남기고 있으면 spy. 
                * 원하는 기능 구현 외에 확인용 로그를 남기는 등 추가 구현이 붙은 경우를 지칭. (예: 특정 함수가 불린 횟수를 로그로 체크하여 테스트 케이스를 통해 검증)
            * Mock
                * 앞의 기능을 모두 포함하는 일반 목적의 객체
                * Mock을 이용해 앞의 내용을 모두 구현 가능. 
                * Mock을 이용하면 내가 원하는 리턴 값을 조정 가능 - 훨씬 넓은 범위.

<br/>

#### 11/27 (Wed) Testing Week 8
* Integrated testing
    * 유닛 테스트를 통과한, 유닛들을 조합했을 때에 잘 작동하는 지 테스트 (상호 간 연결 및 조합에 대한 확인)
    * 유닛 테스트에 비해 더 넓은 범위를 조금 더 많은 시간을 사용해서 테스트. 
        * 수업 자료에 나온 디바이스 관련 비교는 항상 참이지는 않음에 유의. 
    * Integrated 테스트에 대한 관점 (두 관점 모두 필요)
        * 수평적 관점
            * 유저 관점에서 수평적으로 기능을 나열 - 각 단계가 다음 단계로 잘 넘어가는가 - 인터페이스를 묶어서 테스트
            * 각 요소를 Mocking하여 수평적 요소를 순차적으로 진행하며 다음 것으로 잘 연결되는지 인터페이스 검증
        * 수직적 관점
            * 개발자 관점에서 각 기능은 각각을 구현하는 요소가 다르다 (UI, 데이터베이스 등) - 수직적으로 해당 기능을 구현하는 데에 필요한 요소 혹은 해당 기능에 대한 하위 기능 (검증 Verification, Transaction 등)이 구성되어 있어 그 순서 상에서의 인터페이스를 테스트
            * 각 기능, 소프트웨어 스택에 대해 순차적으로 다음이 잘 불리는지 확인하는 개발자 관점에서의 수직적인 인터페이스 검증
    * Integration Strategy: 어떤 순서로 테스트해야 하는가 - 상황에 맞게
        * Big-bang Integration: 한번에 다 넣고 테스트 (부적합)
        * Bottom-Up: 작은 기능부터(Unit 수가 적은 것부터) 점점 더 붙여가며 테스트
            * 코드의 문제가 세부 각 기능에 있을 경우, Bottom-Up이 더 빨리 발견
        * Top-down: 상위 레벨 복잡한 기능을 내부 요소별 Mocking으로 테스트하고, 그 세부 기능을 더 풀어서 Mocking 후 테스트하는 형태로 점점 내려가며 테스트
            * 코드의 문제가 하이-레벨에서 생길 확률이 높을 경우, Top-down이 더 빨리 발견
        * Sandwich: Mid-level 수준에서 테스트하다 위/아래로 하나씩 확장해나가는 절충안
    * Sprint에서 테스팅 관련 내용은 엄밀한 유닛/인티그레이션 테스트를 하라는 것은 아니지만 툴, Wrapper 등을 경험해보자는 것이 목적이라 과한 스트레스를 받을 필요는 없으나 모듈에 대해 테스트 케이스 만들고, 셋업 만들어 통과하는 형태로 제출해야 함. 
        * 실제 테스트 케이스는 스프린트4의 리팩토링 과정에서 코드를 잘못 쓰면 테스트 케이스 fail날 수 있으므로 스프린트3의 테스트 케이스를 유용하게 활용할 수 있을 것. 

<br/>

## 테스팅 관련 실제 코드 반영 내용 (스프린트3)
> 금번 스프린트에 진행된, 테스팅 관련 내용을 정리합니다. 

<br/>

### 모든 PR에 대한 End-to-End 플레이 테스트 실시 원칙
모든 PR은 반드시 팀원이 해당 기능 관련 게임 플레이 테스트를 직접 수행하고, 테스트 결과를 공유하여, 해당 내용을 바탕으로 Merge 여부가 결정되도록 팀 내 원칙을 확인하여 진행하고 있습니다. 해당 원칙은, [팀내 코드 협업 규칙의 PR 관련 코멘트 협의 내용](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/Team-Coding-Principle-and-Styling-Guide#pr--branch)에도 포함되어 있습니다.

<br/>

#### 전체 구성원 테스트 필요 대상 백로그 지정
스프린트 킥오프 미팅 때, 어떠한 백로그는 반드시 모든 팀원들의 플레이 테스트를 거쳐 기능의 안정성을 확보한 뒤 main에 merge해야 하는지를 논의합니다. 
* 스프린트1 킥오프 미팅 [백로그 리뷰](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-1%5D-Kickoff-Meeting#reviewing-backlog)
* 스프린트2 킥오프 미팅 [백로그 리뷰](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Kickoff-Meeting#reviewing-backlog)
* 스프린트3 킥오프 미팅 [백로그 리뷰](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Kickoff-Meeting#reviewing-backlog)

<br/>

#### 작업 유형별 End-to-End 플레이 테스트 진행 양상
* 전체 구성원 테스트 필요 대상 백로그
    * 페어 프로그래밍 태스크인 경우
        * 페어가 공동 개발 및 테스트를 마쳐 PR을 업로드
        * 페어 중 navigator가 리뷰 코멘트 작성
        * 다른 페어의 2명이 먼저 테스트 및 검토 내용 코멘트
        * 상기 과정 모두 완료 후 PM 테스트 및 머지
    * 페어 프로그래밍 태스크가 아닌 경우
        * 담당자(Driver)가 개발 및 테스트를 마쳐 PR을 업로드
        * 같은 페어에 속한 navigator가 리뷰 코멘트 작성 및 테스트 진행
        * 다른 페어의 2명이 먼저 테스트 및 검토 내용 코멘트
        * 상기 과정 모두 완료 후 PM 테스트 및 머지
* 전체 구성원 테스트 불필요 백로그
    * 페어 프로그래밍 태스크인 경우
        * 페어가 공동 개발 및 테스트를 마쳐 PR을 업로드
        * 페어 중 navigator가 리뷰 코멘트 작성
        * 상기 과정 모두 완료 후 PM 테스트 및 머지
    * 페어 프로그래밍 태스크가 아닌 경우
        * 담당자(Driver)가 개발 및 테스트를 마쳐 PR을 업로드
        * 같은 페어에 속한 navigator가 리뷰 코멘트 작성 및 테스트 진행
        * 상기 과정 모두 완료 후 PM 테스트 및 머지
<br/>

#### 스프린트 3 PR 기록에서의 직접 플레이 테스트 관련 코멘트 기록 증빙
* Feat: 드론의 죽음 관련 기능 구현, 디버깅 #17
    * Navigator 리뷰 및 테스트 확인 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/17#issuecomment-2491851027
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/17#issuecomment-2492821111
* Feat: Enemy Implementation Stage 3, Main Map Fix, Interacting Server Indicator #19
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/19#pullrequestreview-2459060299
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (1): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/19#pullrequestreview-2459887949
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/19#pullrequestreview-2460839656
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/19#issuecomment-2500996259
* Feat: P74 초기화면 구현 완료 #21
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/21#issuecomment-2497059662
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/21#issuecomment-2502602823
* Feat: 드론 캔버스 조정 및 게임 종료, 맵 클리어 UI 구현 #24
    * Navigator 리뷰 및 테스트 확인 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/24#pullrequestreview-2464123934
    * Navigator 리뷰 및 테스트 확인 코멘트(2차): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/24#pullrequestreview-2464699812
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/24#pullrequestreview-2464793922
* Feat: P75, P131, P137 #28
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2506878517
    * Navigator 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2506886919
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2509028844
    * PM 테스트 코멘트(2차): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/28#issuecomment-2509049714
* Feat: P83 Tutorial UI Implementation #37
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issuecomment-2509630311
    * Navigator 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issuecomment-2509630764
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (1): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issuecomment-2509546112
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issuecomment-2509595800
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/37#issuecomment-2509638762
* Feat: P77, P79, P80, P81, P82, P121, P130 - UI 구현 및 튜토리얼 맵 업데이트, 적 개체의 상하 조준 구현 #26
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2508865222
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902

<br/>

### 페어 당 1회 이상의 Unit Test 직접 실천 (스프린트3)
#### P148 - 드론 데미지 효과음, NPC Shooting 관련 Unit Test
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/38#issuecomment-2510627395

**Unit test**를 진행하였다. 어떤 시나리오에서 특정 인풋을 하면 원하는 아웃풋이 나오는지 체크하는 **functional testing**을 실행하였다. 비록 사람이 테스트하는 것이긴 하지만, 최대한 **자동화** 된 테스팅 방법과 이후 코드를 바꾼다고 해도 지속가능성이 있는 테스트 코드를 짜려고 했다. 때문에 새로운 fake object, dummy object 를 사용하거나, 새로운 class 를 만들어서 필요한 기능들을 복붙해서 테스트하기보다는 이미 있는 스크립트를 불러오거나 inheritance를 사용하는 등의 방법을 사용하는 것이 더 나을 것 같다고 판단하였다.

##### 테스팅 코드 구현 
먼저 테스트할 시나리오는: "발사된 레이저가 드론과 충돌한다면, 드론의 drone damage audio 가 잘 재생되는가? " 그리고 "NPC가 레이저를 발사할 때, enemy shooting audio 가 잘 재생되는가?" 이었다. 둘을 따로 테스트하기 위해 각 테스트마다 test object와 스크립트 하나씩 배정하였다 (DroundSoundTest, EnemySoundTest). 이걸 각자 테스트하기 위해 실제 드론과 레이저 prefab을 사용하였다 ( DroneSoundTest.cs line 7-8). 
맵의 다른 요소들의 방해가 없게 하기 위해 조금 떨어진 곳으로 드론을 옮겼고 (DroneSoundTest.cs line 22), 로봇 레이저 prefab을 생성해서 드론의 살짝 앞에서 생성되어 드론과 충돌하도록 했다 (DroneSoundTest.cs line 22-24). 여기까지는 레이저가 방해 없이 잘 드론을 통과하고, 효과음도 잘 나는 것을 확인할 수는 있었다. 하지만 조금 더 자동화시키기 위해 DroneController.cs 와 EnemyLaserController.cs 를 살짝 수정하였다.

##### Test Double: Spy
수업 때 배운 Test Double - Spy 기법을 참고해서 (기존의 class를 상속 받거나 implement한 것은 아니지만), 실제 효과음을 재생시키는 DroneController.cs, EnemyLaserController.cs 스크립트에서 spy와 비슷하게, 소리가 잘 호출되었는지를 기록하도록 했다.

**DroneController.cs**
```    
private bool damageAudioWasPlayed;
string DroneGetDamaged(int damage)
    {
        droneHp -= damage;
        playerAudio.PlayOneShot(droneDamageAudio);
        damageAudioWasPlayed = true;
        if (droneHp <= 0)
        {
            GameOver();
        }
        return "Drone Sound Successfully played";
    } `
```

데미지를 입을 때마다 damageAudioWasPlayed boolean 이 기록되어서, DroneSoundTest 가 getter를 통해 damageAudioWasPlayed 을 가져와 실제 효과음 코드가 원활하게 돌아갔는지 체크하도록 헀다 (DroneController.cs line1 82-186). 
EnemyLaserController.cs 또한 비슷하게 레이저를 발사할 때마다 enemyShootAudioPlayed 라는 값을 업데이트하고 기록하도록 했다. 그리고 test object의 스크린트인 EnemySoundTest에서 이 값을 가져와 실제 효과음이 잘 재생된건지 콘솔에 띄우도록 했다( EnemySoundTest.cs) lines 29-31). 
실제 테스팅 결과 성공적으로 나왔다.<br/>

#### StartMissionTest.cs 유닛 테스트
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2508865222

StartMissionTest.cs : Unit Test로 RiveAnimationManager.cs의 isMainMapMissionCleared 배열의 초기 값이 주어졌을 때 게임을 시작할 때 미션이 정상적인 순서로 등장하는지 검증하였다. 이는 이후 미션 선택 창에서 미션을 선택할 때 선택된 미션부터 게임이 진행하도록 동작하기 위함이며, 이를 검증하기 위해 StartMissionTest.cs라는 스크립트를 구현하여 해당 배열 값에 대해 RiveAnimationManager.cs의 Awake 함수 이전에 초기화가 동작하도록 Unity에서 설정하고, 실행하였다. (Line 9-13) <br/>

<br/>

### 페어 당 1회 이상의 Integrated Test 직접 실천 (스프린트3)
#### P149 - 맵 클리어 UI 관련 Integrated Test
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/38#issuecomment-2509663608

> Assets/Rive/RiveScreenTutorial의 missionBools 변수 변경에 따른 DroneController.DroneGameState, DroneUIManager.ShowMapClearScreen()의 정상 작동 확인

`Assets/Scripts/MapClearIntegratedTest.cs`스크립트를 추가해 튜토리얼 맵에서 맵 클리어 UI가 정상 작동하는지 Integrated test를 진행했습니다.

튜토리얼 맵에서 Rive 에셋을 이용해 게임 화면 UI를 구성하는 스크립트인 **Assets/Rive/RiveScreenTutorial.cs**에서 `missionBools`는 현재 튜토리얼 맵에서 전체 미션 중 몇 개를 클리어했는지 관리하는 변수인데 이 변수를 **Assets/Scripts/MapClearIntegratedTest.cs**에서 전부 `True`로 변경한 뒤, 이후 현재 드론에 달린 스크립트인  **Assets/Scripts/DroneController.cs**에서 현재 게임 상태를 관리하고 있는 변수인 `droneGameState`가 예상대로 `DroneController.DroneGameState.MapClear`와 일치하는지 확인했습니다.
또한 이후 `DroneUIManager.ShowMapClearScreen()`함수가 호출되어야 하는데 이를 확인하기 위해 **Assets/Scripts/DroneUIManager.cs**에 `hasMapClearScreenShown`라는 테스트용 변수를 추가하여 테스트하려는 함수가 예상대로 잘 호출되었는지 확인했습니다.
테스트를 위해 튜토리얼 맵에 MapClearIntegratedTest라는 Empty Object를 만들고, `Assets/Scripts/MapClearIntegratedTest.cs`스크립트를 추가해 튜토리얼 맵을 플레이하면 테스트할 수 있고, 테스트가 아닌 실제 플레이 경우 MapClearIntegratedTest를 비활성화하여 게임 플레이에 지장이 없도록 했습니다.
위 과정에서 
```
    void checkDroneGameState(DroneController.DroneGameState expectedDroneGameState)
    {
        Debug.Assert(droneController.droneGameState == expectedDroneGameState);
        Debug.Log("[checkDroneGameState] expected state: " + expectedDroneGameState + ", current state: " + droneController.droneGameState);
    }
    void checkMapClearScreenShowed(bool expected)
    {
        Debug.Assert(droneUIManager.hasMapClearScreenShown == expected);
        Debug.Log("[checkMapClearScreenShowed] expected : " + expected + ", current : " + droneUIManager.hasMapClearScreenShown);
    }
```
`checkDroneGameState()`, `checkMapClearScreenShowed()` 두 함수를 만들어 변수를 바꾸기 전과 바꾼 후, 각각 예상한 상태와 맞는지 확인했습니다.
또한 현재 **Assets/Rive/RiveScreenTutorial.cs** 코드 상 바로 맵 클리어 UI가 나타나지 않고, 5초간 기다린 뒤 실행되기 때문에 테스트할 때 충분한 시간을 기다렸다가 확인하도록 했습니다. 

테스트 결과 예상대로 잘 작동하는 것을 확인했습니다. <br/>

#### P147 Integrated testing on HP Ingame UI
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2508865222

HPIntegrateTest.cs : Integrate Test로 Rive를 사용한 UI와 Drone 내부의 변수 값이 잘 동기화되는지 확인하기 위해 DroneController.cs 쪽의 drone HP 변수를 조작하고, RiveAnimationManager.cs 쪽의 UI value가 정상적으로 나오는지 검증하는 스크립트인 HPIntegrateTest.cs를 작성하였다. 이는 매 Update마다 Drone의 HP와 UI의 hp 변수를 비교하며 (Line 19-22), Drone의 HP가 1보다 크면 1씩 감소시키는 작업을 한다. (Line 23-26) 이를 통해 1부터 100 범위의 모든 자연수에 대해 Drone의 HP가 정상적으로 동기화됨을 검증하였다. <br/>

<br/>

-----------------------

<br/>

# 리팩토링 (스프린트 4~)
스프린트 3에서는 해당 사항 없음.

<br/>

-----------------------

<br/>

# 그외
## Linter 및 PR Template
수업 중에 진행된 실습 내용을 실제 개발 프로젝트에 적용하고자 노력하였습니다. <br/>

<br/>

* 11월 20일 PR 템플릿 내용 반영 커밋
    * [Create pull_request_template.md](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/c895227f75cf2afd2d139142ba2b3a21ae9108bc)
    * [Fix: update pull_request_template.md](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/137c545080b68456d650576ced6d1d827a94e17e)
* 11월 23일 Linter 추가 커밋
    * [Create linter.yml](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/4166a5392ea8cff38ade5ffee5e6b08453d18116)
    * [Update linter.yml](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/cce3e4ca68ec87dc26275949251d40dc74f3db81)
* 11월 25일 Linter 수정 커밋
    * [Fix: Add Linter Fix Setting](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/2a6ac38101e4d3eceec140a696cad53f60eb0a8f)
    * [Fix: Add Linter Fix Settings](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/7d829ea9a317d7acb540cfd1ca1f2cb86fc5fac8)
* 12월 1일 Linter 재수정 커밋
    * [린터가 C#만 확인하도록 변경](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/d33a7e827cd622f41646aeee250faf8950ac468b)
    * [Fix: 린터 오류 수정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/commit/29cc1e602b84b040e7ef2aa86cbdec5f9695d99c)

<br/>

상기 지속적인 수정 과정은 아래와 같은 팀 논의를 통해 진행되었습니다. 
* 킥오프 미팅 직전 스프린트3 기간에 관련 내용 수업 실습 진행
    * [킥오프 미팅 때 논의 후 해당 백로그 할당 및 즉시 반영 진행 결정](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Kickoff-Meeting#%ED%85%8C%EC%8A%A4%ED%8A%B8)
* 11/21 PR 템플릿만 반영되고 Linter 반영이 되지 않음이 스크럼 미팅 때에 확인됨
    * [11/21 스크럼 미팅 때에 추가 요청 진행](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#pair-1%EC%98%A4%ED%95%98%EC%A4%80-%ED%8E%B8%EC%98%88%EB%B9%88-%EC%9E%91%EC%97%85-%EB%82%B4%EC%9A%A9-%EA%B3%B5%EC%9C%A0)
    * 11월 23일 커밋 반영
* 11/23 Linter 추가 커밋 내 오류 확인되어 스크럼 미팅 공유
    * [11/23 스크럼 미팅 때에 수정 요청 진행](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#pair-1%EC%98%A4%ED%95%98%EC%A4%80-%ED%8E%B8%EC%98%88%EB%B9%88-%EC%9E%91%EC%97%85-%EB%82%B4%EC%9A%A9-%EA%B3%B5%EC%9C%A0-1)
    * 11월 23일 수정 커밋 반영
* 11/25 스크럼 미팅 때 Linter의 자동 변경 기능 도입 여부 논의
    * [11/25 미팅 결과](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-2) 도입하기로 결정
    * 11월 25일 업데이트 커밋 진행
* 11/28 스크럼 미팅 때에 Linter의 관할 범위를 Csharp로 한정 수정 논의
    * [11/25 미팅 결과](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#%EA%B8%B0%ED%83%80-%EB%85%BC%EC%9D%98-%ED%95%84%EC%9A%94-%EC%82%AC%ED%95%AD-3) 수정 필요성 공감하여 수정 작업 진행
    * 12월 1일 수정 커밋 진행