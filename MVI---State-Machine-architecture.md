# MVI - StateMachine Architecture
Model View Intent - using state machines
- Model: Represents the **state** layer. They should be immutable to ensure a unidirectional data flow between the different layers.
- View: Represents the UI layer, usually Activity or Fragments.
- Intent: Represents an intention or desired action to be performed, can be by the user or system. It **submits** an action which transforms a model into a View State. *(Not to be confused with Android's android.content.Intent)*

// TODO: Add gif for MVI state

## Pros of MVI architecture
- Unidirectional Data Flow. Means that the app has a one way data flow making the state of the app more predictable and easier to debug.
- Every view has a single state, so there is no longer a state problem.
- Immutability. Since every model *should* be immutable, we benefit from thread safety, shareability, caching, and other immutability benefits
- Decoupled logic, each state has it's own responsability.
- Testability. Makes it easier to write unit tests for business logic and verify if the expected state happened.
- Initial state can be tested (Not doable in MVVM).

## Cons of MVI architecture
- Boilerplate code. Even small UI changes might require to update classes in all different layers.
- Complexity. There is a higher learning curve for this architecture pattern with a more complex logic which should be followed strictly. Aswell as making it harder to onboard new team members. 
- Object creation, which is expensive. If too many objects are created at once it can cause a memory heap slowing down the garbage collection which could lead to memory leaks.
- SingleLiveEvents. To create these with MVI architecture (for example displaying a snackbar message), you should have a state with showMessage = true attribute and render it by showing the snackbar. However, what if a config change comes into play? Then you should display the latest state, which would present the snackbar again. Although that’s correct behavior, it is not so user friendly. We have to create another state telling us not to display the message again. A couple of seconds after emitting the state with showMessage = true we have to create a new state with showMessage = false (e.g. by using the RxJava timer operator). It is not the most ideal solution, but that’s how it is usually done.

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