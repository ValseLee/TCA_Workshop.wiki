## Architecture?
#### 프로젝트에 알맞은 아키텍쳐를 적용하는 이유
  - 각 기능과 객체 책임이 어디에 어떻게 존재하는지 명확히 알 수 있다.
  - 객체간 책임을 잘 분리하여 더 쉽게 테스트를 진행할 수 있다.
  - 프로젝트가 긴 기간동안 유지 가능하도록 할 수 있다(코드의 일관성을 가져갈 수 있다).
  - 약속된 설계 규칙에 의거하여 기능을 디자인할 수 있다.

#### 아키텍쳐는 생략할 수 있다
  - 테스트도 하지 않고, 각 기능, 객체 책임이 복잡하지 않은 경우
  - 특정 아키텍쳐의 기반 코드를 작성하여 적용할 만큼 큰 단위의 프로젝트가 아닐 경우
  - 아키텍쳐를 적용하지 않을 때, 프로젝트의 유지보수가 더 쉬운 경우

#### 간단히 살펴보는 아키텍쳐들
![Architectures_Workshop](https://github.com/ValseLee/TCA_Workshop/assets/82270058/8c841f7b-8f76-493a-9bfc-edb0a5bd3182)
- 출처: ByteByteGo
---
## The Composable Architecture
#### 소개
- Composable Architecture는 다양한 목적과 복잡성을 가진 애플리케이션을 설계할 때 도움을 주는 라이브러리 입니다. 아래의 방법들을 통해 애플리케이션을 빌드할 때 마주치는 일상적인 문제들을 해결할 때 도움을 줄 수 있습니다.

- **상태 관리(State management)**
  - 단순한 '값 타입'을 활용해서 애플리케이션의 상태를 관리하는 방법, 한 화면에서의 상태 변화를 다른 화면에서 곧바로 관찰할 수 있는 방법
  > How to manage the state of your application using simple value types, and share state across many screens so that mutations in one screen can be immediately observed in another screen.

- **합성(Composition)**
  - 거대한 기능을 독립된 컴포넌트로 추출하는 방법, 그리고 이들을 다시 합쳐서 기능을 구성하는 방법(모듈화)
  > How to break down large features into smaller components that can be extracted to their own, isolated modules and be easily glued back together to form the feature.

- **사이드 이펙트(Side effects)**
  - 외부 세계와의 통신을 가장 테스터블하고 이해하기 쉬운 방식으로 구현하는 방법
  > How to let certain parts of the application talk to the outside world in the most testable and understandable way possible.

- **테스트(Testing)**
  - 아키텍쳐 내부의 코드 테스트 방법과 여러 파트로 구성된 기능들의 통합 테스트를 작성하는 방법, 끝점 테스트를 작성하여 사이드 이펙트가 애플리케이션이 끼칠 영향을 이해하는 방법,
  - 이는 우리의 비즈니스 로직이 예상대로 작동할 것이라는 확신을 보장을 갖도록 한다.
  > How to not only test a feature built in the architecture, but also write integration tests for features that have been composed of many parts, and write end-to-end tests to understand how side effects influence your application. This allows you to make strong guarantees that your business logic is running in the way you expect.

- **인체공학적(Ergonomics)**
  - 가능한 한 적은 개념과 부분들의 이동을 통해 위의 모든 내용을 달성할 수 있는지에 대한 설명
  > How to accomplish all of the above in a simple API with as few concepts and moving parts as possible.

- 영어 원문 출처: [pointfree 공식 레포지토리](https://github.com/pointfreeco/swift-composable-architecture/blob/main/README.md)

---
## The Composable Architecture를 찍어먹기 전에
> 하단의 장단점은 글쓴이의 **개인적인 견해**이며, SwiftUI 를 기준으로 작성되었습니다. <br>
> 영어 원문의 출처는 [**ComposableArchitecture 공식 문서**](https://pointfreeco.github.io/swift-composable-architecture/main/documentation/composablearchitecture/) 및 [**Pointfree.co Collection**](https://www.pointfree.co/collections)에서 발췌하였습니다.

### 장점
- 작은 단위의 기능을 설계하고 큰 단위의 기능에 합치기가 쉽다.
    - Scalable하고 Composable한 프로젝트를 설계할 수 있다.
- 각 기능이 유기적으로 맞물리지만 테스트는 독립적으로 실행할 수 있다.
- 객체 간 데이터 및 기능의 공유를 `Reducer` 단위에서 쉽게 구현할 수 있다.
    - 하나의 Global Store가 Domain Store를 가질 수 있다.
    - 부모-자식 간 `State` 구조체를 `.forEach()`, `.ifLet()` 등의 메소드로 안정적인 상태 공유가 가능하다.
    - Data 주도적인 Navigation의 구현과 응용이 가능하다.

### 단점
- 아직 버전 업데이트가 꾸준히 이루어지고 있기 때문에 꾸준히 소식을 찾아보고 유지보수해야 한다.
- TCA의 유연한 사용을 위해 이해해야 하는 특정 타입과 메소드가 분명하기 때문에 일정 수준 이상의 숙련도를 요구한다.
    - `IdentfiedArrayOf<Array<Element>>`, `.forEach(_:action:element)` 등의 API에 대한 기본적인 이해 필요
- SwiftUI의 기본 API 대신 TCA의 API를 활용하는 것이 대부분의 상황에서 강제된다.
    - 뷰에 직접 State를 바인딩하기 위해 `@BindingState`, `BindingAction<>`, `BindableAction` 등의 API를 익혀야 한다.
    - `WithViewStore` 자체가 복잡한 뷰를 래핑할 경우, 컴파일러 자체의 연산을 느리게 할 수 있다는 단점이 있다.
- 컴파일러의 자동 완성이 완전하지 않다.
- App의 Action Flow 및 Data Flow에 대한 이해가 선행되어야 코드를 작성할 수 있다.
    - 각 화면의 기능과 데이터 전달, 기능의 공유를 바탕으로 모듈화와 합성(compose)이 이루어지기 때문이다.

---
### 데이터 플로우
- **Composable Architecture**는 여타 다른 클라이언트 아키텍쳐와 같이 단방향 플로우를 지향한다.
- `MVVM`이나 `MVC` 처럼 특정 역할을 수행하는 객체로 아키텍쳐를 구성하는 형태가 아닌, 각 기능의 상태와 액션을 관리하는 domain store의 집합 혹은 global store로 아키텍쳐를 구성한다.
    - (검토 필요)
- 기본적으로 값 타입(struct, enum)을 활용하여 State의 흐름을 제어한다.
    - 속도의 이점, 세밀한 컨트롤, 변형(mutation)에 대한 보장 등을 근거로 들 수 있다.
    ➡️ [관련 영상](https://www.pointfree.co/collections/composable-architecture/reducers-and-stores/ep68-composable-state-management-reducers)
    - 값 타입의 capture를 통해 각 변형 단계에서의 State를 비교할 수 있기 때문에 테스트와 State의 흐름을 파악할 때 편리하다.
    - 값 타입의 변형에 대해 `inout`을 제안한다.
- ![데이터 플로우 이미지가 위치할 자리]
