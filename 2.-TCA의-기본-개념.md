# TCA의 기본 개념들
### Reducer
- 애플리케이션의 현 상태를 주어진 action을 바탕으로 어떻게 다음 상태로 바꿀 것인지를 묘사하는 프로토콜이자, <br> 어떤 결과(Effect)가 존재한다면 store를 통해 어떻게 실행되어야 하는지를 설명하는 프로토콜이다.
    > A protocol that describes how to evolve the current state of an application to the next state, given an action, and describes what Effects should be executed later by the store, if any.
- 애플리케이션의 상태(`State`)를 함수형으로, 알아보기 쉽게 작성할 수 없을까? 라는 고민으로 고안된 개념
- 클라이언트의 입장에서 유저의 상호작용에 따라 상태를 변형(mutate)할 수 있도록 돕는 프로토콜
- `Reducer` 프로토콜을 채택하는 인스턴스(대체로 `store`가 역할을 수행)는 하나의 기능을 대변하는 상태(`State`)와 액션(`Action`)을 갖는다.
- 단일 기능의 `Reducer`는 `reduce(into:action:)` 메소드 혹은 `ReducerOf<SomeType: Reducer>`를 리턴하는 계산 속성`body`를 갖는다.
    - 전자의 경우, Domain Feature Store에 해당하는 하나의 Reducer를 가진다.
    - 후자의 경우, Global Feature Store가 다른 Domain Reducer 인스턴스를 combine 할 수 있다. <br> 즉, **여러 개의 Reducer를 가질 수 있다**.
    - `Reducer`를 채택하는 인스턴스는 `Store`의 생성자에서 초기화한다.
- `reduce(into:action:)` 혹은 `body`의 클로저 내에서 상태와 액션을 처리한다.
```Swift
/// Reducer 프로토콜은 추상 타입으로 State와 Action을 요구한다.
struct AFeature: Reducer {
    /// State는 구조체이다. 어플리케이션의 UI를 그리기 위해 필요한 상태를 보관한다.
    struct State: Equatable { /* code */ }

    /// Action은 열거형이다. 어떤 Action이 유저의 상호작용에 의해 트리거 되는지,
    /// 혹은 어떤 Effect로 인해 되먹임 될 것인지를 정의한다.
    enum Action: Equatable { /* code */ }
    
    var body: some ReducerOf<AStore> {

    /// body 혹은 func reduce(into:action)에서
    /// State가 Action에 의해 어떻게 변형되는지 구체화한다.
    /// 각각 프로토콜을 채택한 타입의 State와 Action을 클로저의 아규먼트로 전달한다.
        Reduce<State, Action> { state, action in }
    }
}
```
---
#### `func reduce(into:action:)`와 `body`
- `reduce(into:action:)`은 인스턴스의 상태와 액션을 아규먼트로 받아서 이를 `Effect` 타입으로 반환한다.
- 단일한 `Effect` 타입의 리턴을 통해 애플리케이션 전체의 코드 일관성을 높일 수 있다.
    - `State`에 대한 리턴이 아닌 `Action`에 대한 리턴으로서, 해당 `Action`이 그 다음에 어떤 `Action`을 수행하는지 정의한다.
- `body`는 계산 속성 클로저 내부에 전달되는 모든 리듀서를 순차적으로 실행하고, 이들을 하나로 merge하는 프로퍼티래퍼, `@ReducerBuilder`로 정의되어 있다.
    - `body`는 여러 단위의 리듀서를 합성할 때 주로 활용된다.
    - `reduce(into:action:)`가 성능상에서 조금 더 나을 수 있지만, `body`를 사용하는 것을 권장한다. <br> [참고](https://github.com/pointfreeco/swift-composable-architecture/discussions/2102)
```swift
func reduce(
    into state: inout Self.State,
    action: Self.Action
) -> Effect<Self.Action>

@ReducerBuilder<Self.State, Self.Action> var body: Self.Body { get }

```
---
### Store
- 어플리케이션의 런타임 동안 `Reducer`의 인스턴스를 관리하는 참조 타입의 `class` 객체이다.
    - View 혹은 다른 Effect에서 파생된 Action에 따라 State를 처리하고, 사이드 이펙트를 실행하고 다시 시스템으로 되돌리는 등의 책임을 갖는다.
    > It is the thing that is responsible for actually mutating the feature’s state when actions are sent, executing the side effects, and feeding their data back into the system.
- 각각의 기능을 관리하는 `Store`를 하위 뷰로 전달하기 위해 `scope(state:action:)` 메소드를 호출할 수 있다.
    - Child Feature의 State와 Action을 상위 Feature에서 관리할 수 있다.
    - 앱 전체의 기능 중 특정 뷰에서 특정 기능만을 담당해야 할 때 주요하게 활용할 수 있다.
- `Store`는 참조 타입이며, Thread-Safe 하지 않기 때문에 각 `Store`의 인스턴스에 대한 상호작용은 main Thread에서 진행하는 것을 권장한다.
- 값 타입 `State`는 current State를 갖는 Reducer에서 처리되고, 다른 다수의 Thread에서 이에 접근할 수 없기 때문이다.
    - 이에 따라 `send()`는 main Thread에서 처리되어야 한다.
    - `Effect`의 비동기 작업이 output을 non-main Thread에서 처리할 경우, 해당 변화를 main Thread로 되먹이기 위해 `receive(on:)`에서 main Thread를 지정해야 한다.

```swift
struct ParentFeature: Reducer {
    /// 하위 기능을 갖는 ParentFeature는 내부에 ChilFeature가 관리하는 State와 Action 타입을 가질 수 있고,
    /// 이를 scope하여 하위 뷰에 전달할 수 있다.
    struct State: Equatable {
        var childState: ChildFeature.State
    }
    
    enum Action: Equatable {
        var childAction: ChildFeature.Action
    }
    
    var body: some ReducerOf<ParentFeature> {
        Reduce<State, Action> { state, action in }
    }
}
        
struct ChildFeature: Reducer {
    struct State: Equatable { /* code */ }
    enum Action: Equatable { /* code */ }
    
    var body: some ReducerOf<ChildFeature> {
        Reduce<State, Action> { state, action in }
    }
}
        
struct AppIntroView: View {
    /// store는 State와 Reducer를 초기화하는 것으로 생성할 수 있다.
    /// 제너릭 파라미터는 어떤 타입의 Store를 초기화할 것인지를 정의한다.
    let store: StoreOf<ParentFeature> = Store(initialState: ParentFeature.State()) {
      ParentFeature()
    }
    
    var body: some View {
        NavigationStack {
            ChildView(
                /// childView가 필요로하는 ChildFeature는 ParentFeature의 하위 기능이며,
                /// 의존성을 전달할 때에는 아래와 같은 방식으로 scope하여 전달한다.
                store: self.store.scope(
                    state: \.childState,
                    action: ParentFeature.Action.childAction
                )
            )
        }
    }
}
```
---
### State
- `Reducer`의 현 상태를 보관하는 구조체를 일컫는다.
- 비즈니스 로직과 UI 렌더링에 필요한 데이터를 갖는다.
    > A type that describes the data your feature needs to perform its logic and render its UI.
- `Reducer` 프로토콜의 요구사항이다.
- `@BindingState` 등의 프로퍼티 래퍼를 활용하여 View에서 직접 접근하고 binding할 수 있다.
    - SwiftUI의 `TextField`나 `Toggle` 등의 View에 전달할 binding을 위해 주로 사용할 수 있다.
    - 이 경우, binding된 `State` 속성에 대한 처리가 필요하며, <br>`Action` 열거형 타입이 `BindableAction` 프로토콜을 채택하고 `Reducer`가 `BindingReducer()`를 초기화해야 한다(Effect에 대한 처리는 필요하지 않다면 수행하지 않는다).
    - 가급적 **사용하지 않는 것**을 [공식 문서](https://pointfreeco.github.io/swift-composable-architecture/main/documentation/composablearchitecture/bindingstate)에서 권장한다.
```swift
struct AFeature: Reducer {
    /// Equatable 프로토콜을 채택함으로써 View가 State의 변화를 감지할 수 있다.
    struct State: Equatable {
        var id: UUID?
        var name: String = ""
        var startDate: Date = .now
    }
    
    enum Action: Equatable { /* code */ }
    
    var body: some ReducerOf<AFeature> {
        Reduce<State, Action> { state, action in }
    }
}
```
---
### Action
- Reducer의 상태(`State`)를 변경하거나 외부 세계와 통신할 수 있는 사이드 이펙트를 유발할 수 있는 모든 작업을 포함하는 타입이다.
    > A type that holds all possible actions that cause the State of the reducer to change and/or kick off a side Effect that can communicate with the outside world
- 해당 `Reducer`에서 발생할 수 있는 모든 작업을 나타내며, 각 작업은 열거형의 케이스로 정의된다.
    - 작업에 필요한 데이터가 `Reducer`가 아닌 뷰에서 전달된다면 열거형의 연관값으로 전달받는다.
    - 케이스의 이름은 기능이 아닌 변화에 집중하여 짓는 것이 직관적이다(예시1).
    - `View`에서 어떤 작업을 호출하는지 바로 이해할 수 있으며, 작업의 확장 및 수정에 따라 케이스 이름 수정을 최소화할 수 있다.
    ➡️ [관련 영상](https://www.pointfree.co/collections/tours/composable-architecture-1-0/ep243-tour-of-the-composable-architecture-1-0-the-basics)
- `Reducer` 프로토콜의 요구사항이다.

```swift
struct AFeature: Reducer {
    struct State: Equatable {
        var id: UUID?
        var name: String = ""
        var startDate: Date = .now
    }
    
    enum Action: Equatable {
        /* ✅ */ case registerButtonTapped(startDate: Date) // 예시1
        /* ❌ */ case createNewUser(startDate: Date) // 예시1
        case alertDismissed
    }
    
    var body: some ReducerOf<AFeature> {
        Reduce<State, Action> { state, action in }
    }
}
```
---
### Effect
- `Action` 타입을 제너릭으로 받는 '구조체'이다.
- 크게 4가지의 타입 속성 및 메소드를 갖고 있다.
    - `.none`: 특정 액션이 끝나고 아무런 추가 액션이 필요하지 않을 때의 리턴 값으로 활용한다.
    - `.send(_:Action)`: 특정 액션 이후, 추가적인 동기 액션이 필요할 때 리턴한다. 다만 부모-자식 간의 로직 공유의 목적으로 활용하는 것을 권장한다. 액션이 전달될 때, 여러 층의 레이어를 경유하기 때문이다.
    - `.run(priority:operation:catch:fileID:line:) -> Effect<Action>`: 비동기 작업을 리턴한다.
        - 각 핸들러 클로저에 전달되는 `Send` 구조체는 `MainActor`이며 `callAsFunction`으로 호출할 수 있다.
        - 클로저 내부에서 원칙적으로 `throw` 한 작업을 호출할 수 있으며, non-cancellation 메소드들은 catch handler로 에러에 대한 처리가 필요하다.
    - `.cancel(id:)`: 주어진 identifier를 갖는 비동기 작업을 취소한다.
    - `.cancellable(id:)`: 취소될 수 있는 비동기 작업이 되도록 identifier를 제공한다. TCA 내부의 취소 작업은 `NSRecursiveLock` 및 `Combine` 프레임워크와 연계되어 처리된다.
- `Effect`는 다른 `Effect`와의 구조화된 작업을 처리할 수 있는 메소드를 제공한다.
    - `.merge(_:)`: 하나의 `Effect`와 다른 모든 `Effect`를 동시에 처리한다. `Sequence`를 만족하는 배열도 파라미터로 전달할 수 있으며, 가변 파라미터를 받는다.
    - `.merge(with:)`: 하나의 `Effect`와 다른 `Effect`를 동시에 처리한다. 각 `Effect`가 비동기 작업 혹은 동기 작업이어도 내부 Combine 프레임워크와의 연계로 작업을 합칠 수 있다.
    - `.concatenate(_:)`: 하나의 `Effect`와 다른 모든 `Effect`가 파라미터로 전달되는 순서대로 처리한다. 가변 파라미터를 받는다.
    - `.map(_:)`: 업스트림의 `Effect` 요소를 처리할 클로저를 통해 요소들을 처리한다.
        - TODO: 예시 코드 구현해두기

```swift
struct AFeature: Reducer {
    struct State: Equatable {
        var id: UUID?
        var name: String = ""
        var startDate: Date = .now
    }
    
    enum Action: Equatable {
        case registerButtonTapped(startDate: Date)
        case filterButtonTapped
        case alertDismissed
        case doNothing
    }
    
    var body: some ReducerOf<AFeature> {
        Reduce<State, Action> { state, action in
            switch action {
            case let .registerButtonTapped(startDate):
                print("Do Things")
                return .run { send in
                    print("Start Now", startDate)
                    await send(.doNothing)
                }
                
            case .filterButtonTapped:
                print("Start Filter")
                return .none
                
            case .alertDismissed:
                print("Alert Dismissed")
                // .alertDismissed Action을 처리하는 동시에
                // .doNothing Action을 처리한다.
                return .merge(.send(.doNothing))
                
            case .doNothing:
                print("Do Nothing!")
                return .none
            }
        }
    }
}
```