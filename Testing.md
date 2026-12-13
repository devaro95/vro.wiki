# Testing

ViewModels in VRO are plain Kotlin classes, so they are tested on the JVM. `vro-core-androidx` (included with `vro-compose`) ships `VROViewModelTest`, a JUnit 4 base class, and brings JUnit, Mockito, `kotlinx-coroutines-test` and `androidx.arch.core:core-testing` with it.

## VROViewModelTest

```kotlin
class SampleHomeViewModelTest : VROViewModelTest<SampleHomeState, SampleHomeViewModel, SampleHomeEvents>() {

    override fun onSetupInitialState() = SampleHomeState.INITIAL

    override fun onSetupViewModel() = SampleHomeViewModel()

    @Test
    fun `UpdateText Event should update screen state`() {
        event(UpdateText)
        getDataState().also {
            assertEquals(SECOND_TEXT, it.text)
        }
    }

    @Test
    fun `Profile Event should navigate to profile`() {
        event(Profile)
        verifyNavigation(ProfileNavigation)
    }

    @Test
    fun `DetailNavigation Event should navigate to DetailNavigation`() {
        event(Detail)
        verifyNavigation(DetailNavigation::class)
    }

    @Test
    fun `ShowSimpleDialog Event should open dialog`() {
        event(ShowSimpleDialog)
        verifyDialog(DIALOG_SIMPLE)
    }

    @Test
    fun `OneTimeLaunch Event should launch one time`() {
        event(OneTimeLaunch)
        verifyOneTime(ONE_TIME_LAUNCH)
    }
}
```

`setup()` (a JUnit `@Before`) creates the ViewModel with `onSetupViewModel()`, initializes Mockito annotations, and replaces its `concurrencyManager` with `VROTestDefaultConcurrencyManager`, which runs `executeCoroutine` blocks on `Dispatchers.Unconfined` so they finish synchronously. Override `setup()` (calling `super.setup()`) to prepare mocks.

## API

| Member | Checks |
| --- | --- |
| `viewModel` | The ViewModel under test. Call lifecycle methods directly: `viewModel.onStart()`, `viewModel.onStarter(MyStarter(...))`. |
| `event(event)` | Sends an event (calls `onEvent`). |
| `getDataState()` | Current state. |
| `verifyUpdateScreen()` | Last emission is a state (`updateScreen`). |
| `verifyDialog(dialogType: Int)` | Last emission is a dialog of that type. |
| `verifyError()` / `verifyError(error: Throwable)` | Last emission is an error (with that throwable). |
| `verifyNavigation(destination: VRODestination)` | Navigated to that destination (equality). |
| `verifyNavigation(destination: KClass<*>)` | Navigated to a destination of that class (useful with data classes). |
| `verifyNoNavigation(destination: KClass<*>)` | The last navigation was not to that class. |
| `verifyNavigateBack(result: Serializable? = null)` | Navigated back. |
| `verifyOneTime(id: Int)` | Fired a one-time event with that id. |

Each `verify*` waits up to 5 seconds for the emission and fails with `MissingMethodInvocationException` if nothing arrives. Since the stepper and the navigation flow replay their **last** emission, verify the last thing the ViewModel did.
