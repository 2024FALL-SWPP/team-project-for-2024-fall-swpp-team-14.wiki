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

## 디자인 패턴 관련 실제 코드 반영 내용 (스프린트4)
> 금번 스프린트에 진행된, PR 43, 44, 45, 48, 49, 50, 51에서 정리된 디자인 패턴 관련 내용을 정리합니다. 해당 태스크를 담당한 개인 혹은 페어가 개발을 진행한 후, 작업자가 속한 페어의 내비게이터가 디자인 패턴이 반영된 부분에 대해 요약 서술하여, PR 리뷰 코멘트를 다는 형태로 작업되었습니다.

### [PR43] Fix. P159 초기화면 디버깅 완료
* 원 글 출처 (GitHub PR 코멘트 1): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/43#issue-2724686735
* 원 글 출처 (GitHub PR 코멘트 2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/43#pullrequestreview-2486749154

Single Responsibility Principle (SRP)를 더 준수하도록 바꾸었습니다. 씬마다 스크립트를 분리하여 에러가 발생할 가능성을 줄이고, Single Responsibility Principle (SRP)를 지키기 위한 노력이라고 생각할 수 있을 것 같습니다. <br/>

<br/>

### [PR49] Fix: P156, P160, P178 - Refactoring, Map mission select, restart and Unit Test
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issuecomment-2543001423

이번 Task에서 Code flow를 바꾸는 부분이 거의 없었기 때문에 Design Pattern을 신규 적용할 부분은 없었으나, Refactoring 과정에서 Class의 Inheritance를 더 적극적으로 사용하여 중복되는 코드들을 상위 Class로 묶어 내는 Generalization을 진행할 수 있었다. <br/>

<br/>

-----------------------

<br/>

# 테스트 (스프린트 3~)
## 테스팅 관련 지식 공유 (스프린트3, 4에 공유 진행)
> 디자인 패턴 관련 내용은 아래와 같이 PM이 수업 내용을 정리하여 팀원에게 공유하여, 팀원이 개발 과정에서 해당 내용을 충분히 숙지할 수 있도록 하였습니다.

<br/>

### 테스팅 공유 일정 및 관련 증빙 (스프린트3, 4)
* [11월 28일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-3%5D-Scrum-Meeting-Log#1127-wed-testing-week-7)
* [12월 09일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#1209-mon-testing-week-8)

<br/>

### 테스팅 공유 내용 종합 (스프린트3, 4)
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

#### 12/09 (Mon) Testing Week 8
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

## 테스팅 관련 실제 코드 반영 내용 (스프린트4)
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
* 스프린트4 킥오프 미팅 [백로그 리뷰](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#reviewing-backlog)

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

#### 스프린트 4 PR 기록에서의 직접 플레이 테스트 관련 코멘트 기록 증빙
* Fix. P159 초기화면 디버깅 완료 #43
    * Navigator 리뷰 및 테스트 확인 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/43#pullrequestreview-2486749154
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/43#pullrequestreview-2486829271
* Feat: 상호작용 관련 테스트 및 디버깅, 배경음악 추가 #44
    * Navigator 리뷰 및 테스트 확인 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/44#pullrequestreview-2487844750
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/44#issuecomment-2527110969
* Refactor: InteractionManager.cs 코드 리팩토링 #45
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/45#issuecomment-2527126114
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/45#pullrequestreview-2487966824
* Fix. P159 tutorial UI Revision #48
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/48#issuecomment-2538813379
    * Navigator 테스트 확인 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/48#issuecomment-2538820535
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (1): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/48#issuecomment-2535836860
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/48#issuecomment-2536197931
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/48#pullrequestreview-2499733006
* Fix: P156, P160, P178 - Refactoring, Map mission select, restart and Unit Test #49
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issuecomment-2541430054
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issuecomment-2543074114
* Feat. Tutorial Spacebar trigger unit test P177 #50
    * Navigator 리뷰 및 테스트 확인 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/50#pullrequestreview-2504278577
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/50#issuecomment-2543445886
    * PM 테스트 코멘트(2차): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/50#issuecomment-2543878366
* Feat/Fix: P162, P163, P164, P166 - UI Fixes, Audio now changes in main map mission 3 #51
    * Navigator 리뷰 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#pullrequestreview-2505321722
    * Navigator 리뷰 코멘트 (2차): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#issuecomment-2547359645
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (1): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#pullrequestreview-2504594471
    * 전체 구성원 대상 - 다른 페어 테스트 코멘트 (2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#issuecomment-2544603352
    * PM 테스트 코멘트: https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#issuecomment-2545520742
    * PM 테스트 코멘트(2차): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#pullrequestreview-2506605836

<br/>

### 페어 당 1회 이상의 Unit Test 직접 실천 (스프린트4)
#### P177 - Unit testing on tutorial UI space key trigger
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/50#issue-2740013374

튜토리얼 맵에서 next 버튼 대신 스페이스바를 누르면 다음 나레이션으로 넘어가도록 수정한 P159를 테스트하기 위한 유닛 테스트를 만들었습니다.

##### 테스팅 코드 구현 
Unit test와 functional testing을 진행하였습니다. 이번에 테스트할 시나리오는 "튜토리얼 맵에서 스페이스바를 누르면 안내 문구가 다음 안내 문구로 넘어가는가?" 였습니다. Rive animation 에서는 각 안내 문구마다 번호를 부여했고, 매 프레임마다 현재 디스플레이되는 안내 문구를 가져와서 narrationInt 라는 변수에 저장했습니다. 따라서 시나리오를 테스트하기 위해서 narrationInt 가 증가하는지를 확인하는 방식으로 테스트를 만들었습니다. <br/>

보다 더 정확한 검증을 위해서는 스크린의 안내 문구가 실제로 바뀌었는지도 확인할 수도 있습니다. <br/>

저번과 비슷하게 튜토리얼 맵에서 "SpaceBarTest"라는 empty object를 만들고 그 위에 "TutorialSpacebarTest.cs" 스크립트를 만들어 이 테스트를 맡도록 했습니다. 
튜토리얼 맵의 Rive animation을 담당하는 스크립트(RiveScreenTutorial.cs)에서는 스페이스바를 누르면 바로 OnSpacePressed() 함수로 가게 되어있습니다. 따라서 TutorialSpacebarTest 에서는 이 함수를 호출시켜 그 전의 narrationInt와 호출된 이후의 narrationInt를 비교하도록 했습니다 (TutorialSpacebarTest.cs lines 13-15, 27-33). <br/>

```
void Start()
    {
        narrationInt1 = riveScreenTutorial.narrationInt;
        Debug.Log("Initial Narration Int: " + narrationInt1);
        Invoke(nameof(playOnce), 1f);
    }

 void playOnce()
    {
        //Spacebar trigger once
        riveScreenTutorial.OnSpacePressed();
        narrationInt2 = riveScreenTutorial.narrationInt;
        Debug.Log("Next Narration Int: " + narrationInt2);
        if (narrationInt1 + 1 == narrationInt2)
        {
            Debug.Log("Space bar trigger test 1 successful");
        }

    }
```
맨 처음에 Rive animation 을 불러오고 narrationInt 가 1로 초기화되는 것까지 조금 딜레이가 있는 것 같아 playOnce() 라는 함수를 만들어 딜레이를 준 후 함수가 호출되도록 구현했습니다. <br/>

테스트를 해본 결과 위 스크린샷과 같이 성공적으로 narrationInt가 올라가고, 실제 안내 문구도 두 번째 안내문구가 표시되는 것으로 확인됐습니다. <br/>

<br/>

#### P178 - Unit testing on Map initialization
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issue-2735386594
* 원 글 출처 (GitHub PR 코멘트 2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issuecomment-2541430054

P160에서 미션의 시작점에 드론이 잘 배치되었는지 확인하는 Unit Test. Unit 테스트로 P160이 정상적으로 진행되었는지 확인하기 위해, 각각의 시작 지점별로 Drone이 있어야 하는 Position와 Rotation를 비교하는 Unit test를 실행하였습니다. 각각의 코드는 Start() 함수에서 값들을 비교하며, 결과를 Debug Log로 남기도록 작성하였습니다. Main map(UnitTest_MainMapInitialization.cs), Tutorial map(UnitTest_TutorialMapInitialization.cs)에 하나씩 작성하였고, 시작 지점의 개수가 6개로 적기 때문에 직접 모든 시작 지점에 대해 정상적으로 Log가 뜨는지 확인하여 Unit Test를 진행할 수 있었습니다.

<br/>

### 페어 당 1회 이상의 Integrated Test 직접 실천 (스프린트4)
#### P176 - Integrated testing on Interaction
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/44#issuecomment-2526845779
* 원 글 출처 (GitHub PR 코멘트 2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/44#issuecomment-2526845779

튜토리얼 맵 마지막 노트북에서 드론의 시야 정중앙에 상호작용 가능한 물체가 있는데도 불구하고 상호작용이 불가능했던 오류를 해결하고, 관련 Integrated test를 추가했습니다. 드론의 시야 정중앙에 상호작용 가능한 물체가 있을 경우를 실제로 상호작용 가능 메시지가 뜨는지 확인하기 위해 튜토리얼 맵에 InteractionIntegratedTest라는 Empty Object를 만들고, Assets/Scripts/InteractionIntegratedTest.cs스크립트를 추가해 튜토리얼 맵을 플레이하면 테스트할 수 있고, 테스트가 아닌 실제 플레이 경우 InteractionIntegratedTest를 비활성화하여 게임 플레이에 지장이 없도록 했습니다.

##### 테스팅 코드 구현 
드론의 시야 정중앙에 상호작용 가능한 물체가 있을 경우 아직 상호작용이 완료되지 않았다면 물체에 빨간색으로 외곽선이 그려지고, 상호작용이 완료되면 초록색 외곽선이 그려지는 기능을 P58(Interaction Implementation)에서 구현했습니다. 하지만 머지 과정에서 [튜토리얼 맵에서 마지막 상호작용 미션을 수행할 수 없는 오류](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/26#issuecomment-2516202902)가 발생하여 이를 해결하고, 관련 테스트를 추가했습니다. <br/>

오류를 수정하기 전에는 본 테스트에서 실패했지만, 오류를 수정한 후에는 성공하는 것을 확인했습니다. <br/>

현재 구현상으로는 `Assets/Scripts/InteractionManager.cs`스크립트에서 Physics.Raycast를 이용해 상호작용이 가능한지를 판정하고, 상호작용이 가능하다면 유저에게 상호작용이 가능함을 알리기 위해 `Assets/Scripts/DroneUIManager.cs` 스크립트에서ShowPressInteractionImage(), HidePressInteractionImage()함수를 이용해 상호작용 메시지를 보여주는데 이 부분을 테스트하는 코드입니다. 튜토리얼 맵에서 InteractionIntegratedTest라는 오브젝트를 활성화한 상태로 플레이할 경우, 드론과 노트북을 특정 장소로 옮기고, 노트북을 움직여가면서 시간에 따라 상호작용이 되는지 확인합니다. 구체적으로 움직이기 시작하고 2초 뒤에는 상호작용이 불가능하고, 4초 뒤에는 상호작용이 가능하고, 6초 뒤에는 다시 불가능한지 테스트합니다. <br/>

아래와 같은 코드를 추가해 예상과 다를 경우 Assert를 이용하여 오류를 발견하고, 로그를 쓰는 부분을 함수로 만들어 반복적으로 사용했습니다.
```
void checkPressInteractionMessageEnabled(bool expected)
{
    Debug.Assert(pressInteractionMessage.enabled == expected);
    Debug.Log("[checkPressInteractionMessageEnabled] expected : " + expected + ", current : " + pressInteractionMessage.enabled);
}
```

<br/>

#### P179 - Integrated testing on Exiting
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/51#issuecomment-2547359645

메인 맵의 종료 후 메인 메뉴로 돌아가서 다시 게임을 실행하는 상황을 가정하여 음악과 UI가 정상적으로 출력되는지 확인하는 Integrated Test를 시행하였습니다. 이를 위해 Main Map과 Menu Screen Scene에 각각 테스트용 Empty object를 추가하고, UIMusicIntegratedTestMainMap.cs와 UIMusicIntegratedTestMenu.cs라는 코드를 각각 추가하였습니다. 해당 코드들은 일정 시간이 지나면 자동으로 게임의 진행 상황이 다음으로 넘어가도록 하며, Debug.Log를 사용하여 현재 재생 중인 audioSource를 확인하고, Rive object의 state machine이 존재하는지 확인하였습니다. (UIMusicIntegratedTestMainMap.cs, Line 19, 26, 32) <br/>

<br/>

## 풀 시나리오 엔드-투-엔드 플레이 테스트 (스프린트4)
> 금번 스프린트에 진행된, 풀 시나리오 엔드-투-엔드 플레이 테스트 내용을 정리합니다. 

본 스프린트는 최종 산출물을 빌드하는 단계이므로, 최종 산출물 단계에서, 기존 기획된 유저 스토리 및 백로그 상의 기능 기획이 모두 정상적으로 게임에 반영되었는지를 검증하기 위해, 전 팀원에게 게임의 시나리오별, 기능별 영역을 할당하여, 빠짐 없이 모든 시나리오에 대해 엔드-투-엔드로 플레이 테스트를 진행하고, 이에 대한 보고서를 작성하였습니다. 아래는 실제로 본 스프린트에 할당되어 진행된 엔드-투-엔드 테스팅 관련 신설된 백로그입니다.

<br/>

### 관련 백로그 할당
|분류|Driver|코드|백로그|시작일|종료일|소요 시간|우선순위|설명|
|:--:|:----:|:--:|:----|:---:|:---:|:-----:|:-----:|:---|
|개인|편예빈|P92 | UI Test (1) Screen UI |12.13|12.14| 1 |낮음| 게임 화면 (초기, 메뉴, 게임 오버, 스테이지/맵 클리어 등) UI에 대한 테스트를 진행합니다.
|개인|오하준|P95 | Mission Test (1) Tutorial |12.09.|12.16.| 1 |중간| 튜토리얼 미션 수행 플레이 테스트를 진행합니다.
|개인|박세현|P93 | UI Test (2) Ingame UI |12.16.|12.17.| 1 |높음| 인게임 화면 (체력 표기, 경보 단계 표기 등) UI에 대한 테스트를 진행합니다.
|개인|박세현|P96 | Mission Test (2) Map2 Mission 1,2 |12.16.|12.17.| 1 |낮음| 맵2 미션 1,2 수행 플레이 테스트를 진행합니다.
|개인|이민재|P98 | Mission Test (3) Map2 Mission 3 |12.16.|12.17.| 1 |중간| 맵2 미션 3 수행 플레이 테스트를 진행합니다.
|개인|이민재|P99 | Mission Test (4) Map2 Mission 4 |12.16.|12.17.| 1 |높음| 맵2 미션 4 수행 플레이 테스트를 진행합니다.

<br/>

### 실제 테스트 결과 및 보고서
테스팅 관련 보고서는 [[Sprint 4] End‐to‐End Testing Note](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-End%E2%80%90to%E2%80%90End-Testing-Note)에서 확인 가능합니다. 보고서는 아래와 같은 요소로 구성되었습니다. 

1. 관련 테스팅 백로그
1. UI Test (1) Screen UI
    1. 관련 기능 백로그
    2. 테스트 대상 포인트 정리
    3. 포인트별 테스트 결과 확인 (및 증빙 이미지 첨부)
    4. 테스트 결과 정리
1. UI Test (2) Ingame UI
    1. 관련 유저 스토리
    2. 관련 기능 백로그
    3. 테스트 대상 포인트 정리
    4. 포인트별 테스트 결과 확인 (및 증빙 이미지 첨부)
    5. 테스트 결과 정리
1. Mission Test (1) Tutorial
    1. 관련 기능 백로그
    2. 테스트 대상 포인트 정리
    3. 포인트별 테스트 결과 확인 (및 증빙 이미지 첨부)
    4. 테스트 결과 정리
1. Mission Test (2) Map2 Mission 1,2
    1. 관련 기능 백로그
    2. 테스트 대상 포인트 정리
    3. 포인트별 테스트 결과 확인 (및 증빙 이미지 첨부)
    4. 테스트 결과 정리
1. Mission Test (3) Map2 Mission 3
    1. 관련 기능 백로그
    2. 테스트 대상 포인트 정리
    3. 포인트별 테스트 결과 확인 (및 증빙 이미지 첨부)
    4. 테스트 결과 정리
1. Mission Test (4) Map2 Mission 4
    1. 관련 기능 백로그
    2. 테스트 대상 포인트 정리
    3. 포인트별 테스트 결과 확인 (및 증빙 이미지 첨부)
    4. 테스트 결과 정리

<br/>

-----------------------

<br/>

# 리팩토링 (스프린트 4)
## 리팩토링 관련 지식 공유 (스프린트4에 공유 진행)
> 리팩토링 관련 내용은 아래와 같이 PM이 수업 내용을 정리하여 팀원에게 공유하여, 팀원이 개발 과정에서 해당 내용을 충분히 숙지할 수 있도록 하였습니다.

<br/>

### 리팩토링 공유 일정 및 관련 증빙 (스프린트 4)
* [12월 09일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#1209-mon-refactoring-week-13)
* [12월 11일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Scrum-Meeting-Log#1211-wed-refactoring-week-13)

<br/>

### 리팩토링 공유 내용 종합 (스프린트 4)
#### 12/09 (Mon) Refactoring Week 13
* "exe나 Web으로 플레이 가능 형태 파일을 export하기"
* Refactoring
    * A change made to the internal structure of software to make it easier to understand and cheaper to modify without changing its observable behavior 
        * 리팩토링은 기능을 수정해서는 안된다. 본래 구현 내용이 통과한 것과 동일하게 테스트를 통과해야 한다.
    * Refactoring is for an economic purpose, not for moral reasons
        * 기능 개발의 재사용성 향상 및 가독성 향상을 통한 생산성 향상, 이익 및 시장 평판의 향상.

<br/>

#### 12/11 (Wed) Refactoring Week 13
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

## 리팩토링 관련 실제 코드 반영 내용 (스프린트4)
> 금번 스프린트에 진행된, 리팩토링 관련 내용을 정리합니다. 

<br/>

### 페어 당 1회 이상의 리팩토링 직접 실천 (스프린트4)
#### P156 - Refactoring (1) Robot Contoller Script
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issue-2735386594
* 원 글 출처 (GitHub PR 코멘트 2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/49#issuecomment-2541430054

P156 : StandingEnemyController, WorkingEnemyController, PatrolEnemyController가 동시에 상속받을 하나의 부모 클래스(EnemyController)를 만들어 코드의 재사용성 강화.

##### 리팩토링 코드 구현 
기존에 Enemy의 동작 패턴에 따라 이동을 PatrolEnemyController.cs, StandingEnemyController.cs, WorkingEnemyController.cs의 3개 코드로 나누어 관리했으나, 이들 중 동일한 내용의 코드와 Method가 많아서 이들의 상위 Class를 만들어 해당 사항들을 Generalization하는 것을 고려하였다. 이는 수업시간에 배운 Refactoring 내용 중 Pull Up Field/Method에 해당한다. 새로운 C# 코드인 EnemyController.cs를 만들어 기존 코드들이 공통적으로 가지고 있는 변수 (Line 7-26), 해당 변수들의 Getter/Setter (Line 27-70), 이외 공통된 Method(Line 72-204)를 추가하였다. <br/>

Update()의 경우 전체 Logic은 같으나 이 중 호출하는 AlertZero() 함수의 동작이 Subclass마다 다르기 때문에 AlertZero() 함수를 abstract로 정의하였고 (Line 98), 이에 따라 Class 자체도 Abstract class로 정의하게 되었다. 또한, 기존의 Method들이나 변수들이 Private로 정의된 경우 subclass에서 접근이 불가하기 때문에 접근을 Protected로 변환해 주었다.<br/>

<br/>

#### P157 - Refactoring (2) Interaction Manager
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/45#issue-2726208819
* 원 글 출처 (GitHub PR 코멘트 2): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/45#issuecomment-2527126114

Interaction Manager를 당초 설계 Singleton 패턴 적용했다가 수정되며 코드가 혼잡해져 리팩토링을 진행했습니다.

##### 리팩토링 코드 구현 
처음 P58(Interaction Implementation)을 구현할 때에는 상호작용이 가능한지 체크하는 부분의 코드를 추가할 때 너무 길어질 수 있을 것 같아 원래 드론 관련 스크립트인 DroneController.cs보다는 InteractionManager.cs에 새로운 코드로 작성했고, 이 부분은 디자인 패턴 강의에서 배운 내용을 반영해 게임 내내 단 하나만 존재하면 될 것으로 생각해 Singleton 패턴을 이용하여 설계하였습니다. 하지만 게임 개발이 더 진행될수록 다른 튜토리얼 맵, 메인 맵뿐만 아니라 드론이 존재하지 않는 초기 화면, 메뉴 화면 등도 생기게 되고 관련 예외 처리가 복잡해짐에 따라 싱글톤 패턴을 포기하고 각 맵에 오브젝트를 하나씩 만드는 방식으로 변경했습니다. 하지만 코드상에는 초기 싱글톤 패턴 도입 흔적이 남아 필요하지 않은 코드가 이해를 어렵게 만들었습니다. 따라서 리팩토링을 수행해 코드를 처음 보는 사람도 이해하기 쉽도록 변경하였습니다. 구체적인 변경 내용은 다음과 같습니다. <br/>

- Instance 관련 property 삭제
```
public static InteractionManager Instance { get; private set; }
```
위 코드를 삭제했습니다.

- Awake() 함수에서 싱글톤 패턴의 구현을 위해 static 변수인 Instance가 존재하는지 확인하고 없다면 새로 만들고, 이미 존재하는 것이 있다면 하나를 파괴하는 부분의 코드를 삭제했습니다.
```
private void Awake()
{
    if (Instance == null)
    {
        Instance = this;
        // DontDestroyOnLoad(gameObject);
        SceneManager.sceneLoaded += OnSceneLoaded;
    }
    else
    {
        Destroy(gameObject);
    }
}
```
위 코드를 삭제했습니다. <br/>

- 사용하지 않는 코드 삭제
코드 변경에 따라 사용하지 않게 된 코드를 삭제했습니다.
```
private void OnDestroy()
{
    SceneManager.sceneLoaded -= OnSceneLoaded;
}
public Camera GetMainCamera()
{
    return mainCamera;
}
```
위 코드를 삭제했습니다. <br/>

- OnSceneLoaded 에서 담당하는 작업을 Start 부분으로 옮기기
 Scene을 이동할때, 초기화 작업을 매 Scene마다 수행할 것이라고 생각해 OnSceneLoaded()에서 수행하던 작업을 Start()로 옮겨 이해하기 쉽도록 변경했습니다.
 ```
GameObject[] interactableObjects = GameObject.FindGameObjectsWithTag("Laptop");
for (int i = 0; i < interactableObjects.Length; i++)
{
    interactableObjects[i].GetComponent<Outline>().enabled = false;
}
interactableObjects = GameObject.FindGameObjectsWithTag("Server");
for (int i = 0; i < interactableObjects.Length; i++)
{
    interactableObjects[i].GetComponent<Outline>().enabled = false;
}
drone = GameObject.Find("Drone");
droneController = drone.GetComponent<DroneController>();
droneUIManager = drone.GetComponent<DroneUIManager>();
droneRenderer = GameObject.Find("Aircraft1").GetComponent<Renderer>();
droneRenderer.enabled = true;
 ```
위 코드가 OnSceneLoaded()에서 Start()로 이동되었습니다.<br/>

<br/>
