# 디자인 패턴 (스프린트 2~)
## 디자인 패턴 관련 지식 공유
> 디자인 패턴 관련 내용은 아래와 같이 PM이 수업 내용을 정리하여 팀원에게 공유하여, 팀원이 개발 과정에서 해당 내용을 충분히 숙지할 수 있도록 하였습니다.

<br/>

### 디자인 패턴 공유 일정 및 관련 증빙
* 1차 공유: [11월 7일 킥오프 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Kickoff-Meeting#%EB%94%94%EC%9E%90%EC%9D%B8-%ED%8C%A8%ED%84%B4)
* 2차 공유: [11월 11일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#%EB%94%94%EC%9E%90%EC%9D%B8-%ED%8C%A8%ED%84%B4-%EA%B4%80%EB%A0%A8-%EC%88%98%EC%97%85-%EB%82%B4%EC%9A%A9-%EC%B6%94%EA%B0%80-%EC%A0%84%EB%8B%AC-by-pm)
* 3차 공유: [11월 14일 스크럼 미팅](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-2%5D-Scrum-Meeting-Log#1113-%EC%88%98%EC%97%85-%EB%82%B4%EC%9A%A9)

<br/>

### 디자인 패턴 공유 내용 종합
* Design Patterns 1 (Week 11)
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

## 디자인 패턴 관련 실제 코드 반영 내용
> 금번 스프린트에 진행된, PR 10, 11, 13, 16에서 정리된 디자인 패턴 관련 내용을 정리합니다. 해당 태스크를 담당한 개인 혹은 페어가 개발을 진행한 후, 작업자가 속한 페어의 내비게이터가 디자인 패턴이 반영된 부분에 대해 요약 서술하여, PR 리뷰 코멘트를 다는 형태로 작업되었습니다.

### [PR10] Feat: 레이저 장애물 및 비밀번호 정보 맵에 추가, Scene에 적을 생성해 주는 오브젝트 추가, 경보 Base 단계 추가, 경보 1단계 추가, 경보 2단계 추가
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/10#issuecomment-2467365479
* 원 글 출처 (구글드라이브 문서): https://drive.google.com/file/d/1Pfs3fRnm-s5SdXXPgk3DM5gfNgOr03sW/view?usp=drive_link

EnemyGenerator.cs에서 Builder 패턴을 사용하여 각 Instance의 Attribute를 다룰 수 있도록 하였다. 구체적으로, EnemyBuilder<TBuilder, Tenemy> 형식을 가진 클래스 탬플릿 (Line 113-146)이 존재하며, 각각의 Class에 해당하는 Builder는 탬플릿에 해당하는 Builder와 Enemy Class를 지정하여 사용하는 방식 (Line 148-197)로 구현하여 Builder들 내에서 중복되는 코드를 제거할 수 있었다. <br/>

또한, 모든 코드에 공통되는 내용으로, Class 내 변수들에 Setter/Getter를 사용하고, 변수를 private으로 지정하여 Encapsulation을 구현하고자 하였다. 단, 현재로서는 개발 과정 중 디버깅을 용이하게 하기 위하여 EnemyController에 해당하는 코드들의 경우 일부 변수가 public으로 설정되어 있다. <br/>

<br/>

### [PR11] Feat: 드론과 카메라 관련 기능 구현
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/11#pullrequestreview-2431747193

#### Single Responsibility Principle
각 class 가 한가지의 기능만 하도록 구현했다. DroneController 는 main camera 와 aircraft가 들어있는 “Drone” 의 움직임을 다루고, DroneLaserController 는 드론이 쏘는 레이저를 다룬다. 이같이 해야 나중에 드론의 움직임이나 레이저 기능을 수정하고 싶을 때 찾기 쉽고, 너무 한 스크립트가 복잡해지는 것을 어느정도 방지할 수 있을 것이라 생각해서 이 패턴을 사용하게 됐다.<br/>

#### Encapsulation
Public 이어야 하는 변수 외의 모든 변수들을 private 으로 지정하고, getter setter function 으로만 접근가능하도록 encapsulate 을 했다. (DroneController.cs line 88-98, line 100-103) 그 class의 변수를 getter setter 함수를 사용하지 않는 이상 함부로 변수의 값을 바꾸지 못하고, 안전하고 통제된 방식으로 변경하기 위해서 사용했다.<br/>

<br/>

### [PR13] Feat: P57 P58 십자조준선 추가, 상호작용 기능 구현 (컴퓨터, 서버)
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/13#issue-2658613430

#### Singleton
InteractionManager.cs 가 매번 씬마다 새로 생성되는 게 아니라 계속 같은 하나의 instance 를 사용하도록 했다 (InteractionManager.cs line 24). DontDestroyOnLoad() 를 사용해 다른 씬으로 옮겨가더라도 InteractionManager 는 사라지지 않도록 했다.
매번 새로운 InteractionManager를 사용하고 복잡하게 관리하기보다는 하나로 게임 설정 관리를 하기 위해 이 패턴을 사용하였다.
드론도 singleton 을 활용해 하나의 instance 만 사용할 수도 있지만 나중에 메인 메뉴를 넣었을 때 드론을 숨기고 다시 넣는 작업이 복잡할 것 같아 지금으로서는 하지 않았다.

#### Single Responsibility Principle
각 클래스가 하나의 역할을 하도록 했다. InteractionManager는 컴퓨터와 카메라의 상호작용을 위한 클래스이고, LaptopController ServerController는 각 상호작용 에셋의 상호작용 과정을 위한 클래스이고, DroneUIManager 는 상호작용하기 전 드론의 카메라에서 보이는 UI 작동을 위해 만든 클래스이다.
여러 책임을 가지게 되면 수정이나 유지보수가 어려워질 것을 고려해 이 패턴을 사용했다.

#### Liskov Substitution Principle
InteractionController 의 서브클래스 LaptopController ServerController가 부모 클래스의 역할이나 기능을 변경하거나 제한하지 않도록 구현하였다. 서브클래스 다 부모 클래스가 가진 함수와 변수를 똑같이 사용해서 대체가 가능하도록 하였다. 나중에 부모 클래스의 함수나 변수를 사용할 때 예상치 못한 동작을 하거나 기존의 기능을 해치지 않게 하기 위해 사용했다.

#### Dependency Inversion Principle
서브클래스인 LaptopController와 ServerController가 구상클래스가 아닌 추상 클래스 (InteractionController.cs)에 의존하도록 구현했다. 상위 클래스와 하위 클래스가 서로 의존하는 리스크가 생기지 않기 위해 사용했다.

<br/>

### [PR16] Feat: P55, 59, 60, 61, 62 드론과 적 NPC의 HP와, NPC 죽음 구현
* 원 글 출처 (GitHub PR 코멘트): https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/pull/16#issuecomment-2480586167

전반적으로 간단한 작업들이라 현재는 주목할 만한 디자인 패턴은 사용되지 않았습니다.

<br/>

-----------------------

<br/>

# 테스트 (스프린트 3~)
스프린트 2에서는 해당 사항 없음.

<br/>

-----------------------

<br/>

# 리팩토링 (스프린트 4~)
스프린트 2에서는 해당 사항 없음.