# MVI - StateMachine Architecture
Model View Intent - using state machines
- Model: Represents the **state** layer. They should be immutable to ensure a unidirectional data flow between the different layers.
- View: Represents the UI layer, usually Activity or Fragments.
- Intent: Represents an intention or desired action to be performed, can be by the user or system. It **submits** an action which transforms a model into a View State. *(Not to be confused with Android's android.content.Intent)*

// TODO: Add gif for MVI state

## Pros
- Unidirectional Data Flow. Means that the app has a one way data flow making the state of the app more predictable and easier to debug.
- Every view has a single state, so there is no longer a state problem.
- Immutability. Since every model *should* be immutable, we benefit from thread safety, shareability, caching, and other immutability benefits
- Decoupled logic, each state has it's own responsability.
- Testability. Makes it easier to write unit tests for business logic and verify if the expected state happened.

## Cons
- Boilerplate code. Even small UI changes might require to update classes in all different layers.
- Complexity. There is a higher learning curve for this architecture pattern with a more complex logic which should be followed strictly. Aswell as making it harder to onboard new team members. 
- Object creation, which is expensive. If too many objects are created at once it can cause a memory heap slowing down the garbage collection which could lead to memory leaks.
- SingleLiveEvents. To create these with MVI architecture (for example displaying a snackbar message), you should have a state with showMessage = true attribute and render it by showing the snackbar. However, what if a config change comes into play? Then you should display the latest state, which would present the snackbar again. Although that’s correct behavior, it is not so user friendly. We have to create another state telling us not to display the message again. A couple of seconds after emitting the state with showMessage = true we have to create a new state with showMessage = false (e.g. by using the RxJava timer operator). It is not the most ideal solution, but that’s how it is usually done.

## State Machine Architecture

### State
A state is usually a sealed class or enum. It defined on a case-by-case basis, however a ViewState will always have a `Init, Loading, and Error` states.
```kt
sealed class BaseState {
    object Init : BaseState()
    object Loading : BaseState()
    data class Error(val throwable: Throwable, val msg: String?) : BaseState()
}
sealed class UseCaseState {
    data ViewState(val viewState: BaseState): UseCaseState()
    data Success(val data: <T>): UseCaseState()
}
```

### StateCallback

Interface meant to be implemented by an Activity or Fragment. It uses [Kotlin's *delegates*](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-delegates/observable.html) to tie the StateCallback with a lifecycle aware callback which is triggered every time the state changes

``` kt
interface StateCallback<State> {
    /**
     * The current state will be published to this property
     */
    var state: State
}

class SomeActivity: Activity(), StateCallback<State> {
    override state: State by Delegates.observable(State.Initial) { property, previousState, newState
        // Consume states
    }
}
```

### Action
An Action is usually a sealed class or enum. It is an event, by the user or system, which causes an action. For example when we first initialize a screen, we would submit an `Init` or `InitWith<Data>` action. Same as a state, actions are defined on a case-by-case basis, however there will always be an *Init or InitWith* action.
```kt
sealed class Action<D> {
    data class InitWith<InitialData>(val data: InitialData) : Action<InitialData>()
    object Init : Action<Unit>()
}
```

### State Machine
Similar to a ViewModel layer, the State Machine layer is where the interaction between the data layer (repository) and ui layer happens.
In this architecture, it will be a class which implements an abstract class `StateMachine` with an Action and State objects.
The submit method works as a reducer, meaning that it takes the result of an action and transforms it to the model which will then be returned to the view.
```kt
abstract class StateMachine<Action, State> {

    /**
     * Used to publish the current state of the [StateMachine].
     */
    protected abstract val stateCallback: StateCallback<State>

    /**
     * Reducer function which will calculate the new state of the StateMachine, should a
     * state be calculated, and returned via the stateCallback. This function can be
     * considered the single input port of new actions on the StateMachine
     *
     * @param action: should be a type with a restricted class hierarchy of distinct types
     * example: Enums or Sealed Classes.
     */
    abstract fun submit(action: Action)
}
```

**NOTES:** 
1. Each state machine has its own state callback.
2. Previous state can be accessed
3. The initial state can be tested easily; this is quite difficult to do in MVVM
4. From my testing so far, StateMachine solves the process death problem which is quite common in MVVM
5. Depending who you ask, [ViewModels can be considered bad practice](https://www.techyourchance.com/android-viewmodel-architecture-component-harmful/) as it has problems with saving and restoring states.


## Gotchas for State Machine
- When using Dagger2, injecting a callback for the state (StateCallback) can be tricky. In vanilla Dagger it requires the use of `@AssistedInject`; in Dagger-Android we can get away by injecting them using @ContributesAndroidInjector in the ActivityBuildersModule or FragmentBuildersModule, since the stateCallback is an instance of an activity/fragment it can be injected.
- When using a coroutine scope it needs to be tied in to the view's lifecycle. Otherwise the jobs launched by the coroutineScope will not succeed.

```
MV-X repository is meant to be a sample app used to compare MVI-State Machine architecture with MVVM and traditional MVI architecture.
V1.0 - MVVM and MVI-StateMachine basic implementation is completed
```

### Resources
- **Recommended** video for MVI architecture - [Orbit MVI](https://www.youtube.com/watch?v=E6obYmkkdko )
- [Difference between MVC/MVVM/MVP and MVI](https://stackoverflow.com/questions/59205614/what-is-the-difference-between-mvi-compared-to-mvc-and-mvvm)
- [MVI (state machine) and Jetpack Compose:](https://medium.com/@OscarSequeiros/mvi-state-machine-and-jetpack-compose-74bba0283f07)
- [The Contract of the Model-View-Intent Architecture](https://proandroiddev.com/the-contract-of-the-model-view-intent-architecture-777f95706c1e)
- [MVI a new member of MV-brand](https://proandroiddev.com/mvi-a-new-member-of-the-mv-band-6f7f0d23bc8a)
- [Testing states using state callback (state machine)](https://github.com/dbacinski/Android-Testing-With-Kotlin/blob/master/docs/Unit-Testing-Mockito.md)
- [ViewModels considered harmful](https://www.techyourchance.com/android-viewmodel-architecture-component-harmful/)