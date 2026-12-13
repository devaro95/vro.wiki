# Components reference

Every public class you normally use, with its package and API (VRO 2.3.0).

## vro-core

### `VROState` — `com.vro.state`
Marker interface for a screen state. Implement it with an immutable data class with a default value (`companion object { val INITIAL = ... }`). `VROEmptyState` is an empty implementation.

### `VROEvent` — `com.vro.event`
Marker interface for user events. Use a sealed class per screen. `VROEmptyEvent` is an empty implementation.

### `VROEventLauncher<E>` — `com.vro.event`
What the UI uses to talk to the ViewModel (the ViewModel implements it).

| Member | Description |
| --- | --- |
| `eventObservable: MutableSharedFlow<E>` | Event flow (buffer of 1, drops oldest). |
| `doEvent(event: E)` | Emits an event. |
| `doBack(result: VROBackResult? = null)` | Goes back. |

`VROEmptyEventLauncher<E>()` does nothing; handy in previews.

### `VRODestination` — `com.vro.navigation`
Open base class for destinations (`sealed class XDestinations : VRODestination()`). `VROEmptyDestination` is an empty implementation.

### `VRONavStarter` — `com.vro.navstarter`
Marker interface for the parameters passed to a screen. See [Navigation](Navigation#starters-passing-parameters-to-the-next-screen).

### `VROBackResult(id: String, data: Any? = null)` — `com.vro.navigation`
Result returned to the previous screen. Read it with `resultListener(id) { result -> }` in `getResult()`.

### `VRODialogData(type: Int, value: Any? = null)` — `com.vro.state`
Describes a dialog to show: `type` identifies it, `value` carries its data.

### `VROViewModel<S : VROState, D : VRODestination, E : VROEvent>` — `com.vro.viewmodel`
Base ViewModel of a screen.

| Member | Description |
| --- | --- |
| `abstract val initialState: S` | State the screen starts with. |
| `abstract fun onEvent(event: E)` | Handles every event. |
| `open fun onStarter(starter: VRONavStarter?)` | Parameters of the screen (`ON_CREATE`). |
| `open fun onStart()` | `ON_START`. |
| `open fun getResult()` | `ON_RESUME`, before `onResume`. Read back results here. |
| `open fun onResume()` | `ON_RESUME`. |
| `open fun onPause()` | `ON_PAUSE` and when the screen leaves the composition. |
| `open fun onBackSystem()` | System back. Default: `doBack(null)`. |
| `updateScreen(changeStateFunction: S.() -> S)` | New state + redraw. |
| `updateScreen()` | Redraw with the current state. |
| `updateState(changeStateFunction: S.() -> S)` | New state, no redraw. |
| `checkDataState(): S` | Current state. |
| `updateDialog(dialogState: VRODialogData, clearScreen: Boolean = true)` | Shows a dialog. |
| `updateError(error: Throwable, data: Any? = null)` | Sends an error to the error handler. |
| `updateOneTime(id: Int, state: S)` / `clearOneTime()` | One-time events. |
| `showSkeleton()` | Shows the skeleton. |
| `navigate(destination: D?)` | Navigates. |
| `doBack(result: VROBackResult?)` | Goes back. |
| `setResult(result: VROBackResult)` | Stores a back result without navigating. |
| `executeCoroutine(fullException: Boolean = false, action: suspend CoroutineScope.() -> T)` | Runs a coroutine; chain `.onSuccess { }`, `.onError { }`, `.onFinish { }`. |
| `var concurrencyManager: VROBaseConcurrencyManager` | Where coroutines run (`VROConcurrencyManager` by default). |
| `stepper`, `getOneTimeEvents()`, `getNavigationState()` | Flows observed by VRO. |
| `protected var screenState: S` | The state itself, for subclasses. |

`VROTemplateViewModel<S, D, E>` (`com.vro.compose.template`) also exists, but `vroComposableTemplate` expects a `VROViewModel`: use `VROViewModel` for templates too.

### `VRODialogViewModel<S : VROState, E : VROEvent>` — `com.vro.viewmodel`
ViewModel for dialogs and bottom sheets shown from a dialog handler. Same state API as `VROViewModel`, without navigation. `setInitialState(initialState: S?)` replaces the state and redraws.

### `VROUseCase<I, O>` — `com.vro.usecase`
```kotlin
class GetUserUseCase(private val repository: UserRepository) : VROUseCase<String, User>() {
    override suspend fun useCaseFunction(input: String): User = repository.getUser(input)
}
```
`execute(input)` runs `useCaseFunction` on `dispatcher` (`Dispatchers.IO` by default).

### `VROResult<T, E>` — `com.vro.coroutine`
`Success(data)` / `Failure(failure)`, created with `VROResult.success(...)` / `VROResult.failure(...)`. Members: `isSuccess`, `isFailure`, `getOrNull()`, `getOrThrow()`, `getOrDefault(default)`, `getFailureOrNull()`. Extensions: `map`, `flatMap`, `mapError`, `flatMapError`, `mapResult`, `onSuccess`, `onFailure`.

### Concurrency — `com.vro.coroutine`
`VROBaseConcurrencyManager` with `launch(dispatcher = Dispatchers.Main, fullException, block): Job`, `cancelPendingTasks()` and `cancelTask(job)`. Default implementation: `VROConcurrencyManager`. A top-level `executeCoroutine { }` exists for use outside ViewModels.

## vro-compose

### `VROComposableActivity` — `com.vro.compose`
The single Activity of the app.

| Member | Description |
| --- | --- |
| `abstract val startScreen: KClass<out VROScreenBase<*, *>>` | First screen (a `VROScreen` or `VROTemplate` class). |
| `abstract fun NavGraphBuilder.createComposableContent(navController: NavHostController)` | Register screens, templates and bottom sheets. |
| `open val materialTheme: VROComposableMaterialTheme?` | Material 3 theme. |
| `open val customTheme: VROComposableCustomTheme?` | Custom theme (wins over `materialTheme`). |
| `open fun getProvidedValues(): List<ProvidedValue<*>>` | Extra CompositionLocals for the custom theme. |
| `open fun CreateCustomTheme(theme)` | Override to wrap the app yourself; call `Initialize(background)`. |
| `open val bottomBarHidesOnScroll: Boolean = false` | Publishes `LocalBottomBarScrollProgress`. |
| `open fun BottomBar(selectedItem: VROBottomBarValue)` | Draws the bottom bar. |
| `open fun onInitialized()` | NavController ready. |
| `navigate(destination: KClass<out Any>, starter: VRONavStarter? = null)` | Root navigation, clears the back stack. |
| `getCurrentScreen(): String` | Current route. |

### Registering destinations — `com.vro.compose.extensions`

```kotlin
fun NavGraphBuilder.vroComposableTemplate(
    viewModel: @Composable () -> VM,                 // VROViewModel<S, D, E>
    navigator: VROComposableNavigator<D>,
    content: KClass<out VROTemplate<S, E, M, R>>,
    enterTransition: EnterTransition? = null,        // default: none
    exitTransition: ExitTransition? = null,
)

fun NavGraphBuilder.vroComposableScreen(
    viewModel: @Composable () -> VM,                 // VROViewModel<S, D, E>
    navigator: VROComposableNavigator<D>,
    content: KClass<out VROScreen<S, E>>,
    enterTransition: EnterTransition? = null,        // default: 400 ms fade
    exitTransition: ExitTransition? = null,
)

fun NavGraphBuilder.vroBottomSheet(viewModel, content: KClass<out VROComposableViewModelBottomSheetContent<S, E>>, navigator, listener = null, onDismiss = {})
fun NavGraphBuilder.vroBottomSheet(initialState: S, content: KClass<out VROComposableBottomSheetContent<S>>, listener = null, onDismiss = {})
```

`injectViewModel<T>(qualifier = null, parameters = null)` (`com.vro.core_android.injection`) resolves the ViewModel from Koin. `KClass.destinationRoute()` gives the route of a screen.

### `VROComposableNavigator<D>(activity, navController)` — `com.vro.compose.navigator`
Implement `onDestination(destination: D)`. Provides `navigate(destination, starter, popDestination, inclusive, singleTop)`, `navigateBack(result)`, `finish()`, `startActivity(intent)`. Interface: `VRONavigator<D>` (`com.vro.core_android.navigation`).

### `VROTemplate<S, E, M : VROTemplateMapper, R : VROTemplateRender<E, S>>` — `com.vro.compose.template`
The class registered in navigation. Must have a no-argument constructor.

| Member | Description |
| --- | --- |
| `abstract val templateContent: VROTemplateContent<S, E, M, R>` | Its content. |
| `open val dialogHandler: VRODialogHandler<E>` | Draws dialogs (default: nothing). |
| `open val errorHandler: VROErrorHandler<E>` | Draws errors (default: nothing). |
| `open val oneTimeHandler: VROOneTimeHandler<S, E>` | Handles one-time events (default: nothing). |
| `open val skeleton: VROSkeleton` | Loading placeholder (default: none). |
| `open val tabletDesignEnabled: Boolean = false` / `open fun TabletContent(state: S)` | Tablet layout. |
| `navController` | The NavController. |

These members come from `VROScreenBase<S, E>` and are the same in `VROScreen`.

### `VROTemplateContent<S, E, M, R>` — `com.vro.compose.template`

| Member | Description |
| --- | --- |
| `abstract val mapper: M` | Usually `by injectMapper()`. |
| `abstract fun render(state: S): R` | Builds the render. |
| `@Composable abstract fun Content(state: S)` | Draws the screen. |
| `@Composable abstract fun ScreenPreview()` | Preview. |
| `open fun setTopBar(currentState: VROTopBarBaseState): VROTopBarBaseState` | Top bar (default hidden). |
| `open fun setBottomBar(currentState: VROBottomBarBaseState): VROBottomBarBaseState` | Bottom bar (default hidden). |
| `event(event: E)`, `navigateBack(result: VROBackResult? = null)` | Talk to the ViewModel. |
| `showSnackbar(message, actionLabel, duration, textColor, backgroundColor, actionColor, onAction, onDismiss)` | Needs `snackbarState` assigned. |
| `context`, `events`, `coroutineScope`, `snackbarState` | Runtime properties. |

`injectMapper()` (`com.vro.compose.di`) resolves the mapper from the content's Koin scope.

### `VROTemplateRender<E, S>` — `com.vro.compose.template`
Interface for the render: `val state: S`, `val events: VROEventLauncher<E>`, `event(event: E)`, `doBack(result: VROBackResult? = null)`. It is a `KoinComponent`, so it can `inject()` too.

### `VROTemplateMapper` — `com.vro.compose.template`
Marker interface for mappers.

### `VROScreen<S, E>` / `VROScreenContent<S, E>` — `com.vro.compose.screen`
The non-template alternative. `VROScreen` has `abstract val screenContent: VROScreenContent<S, E>` plus the `VROScreenBase` members above. `VROScreenContent` has `Content(state)`, `ScreenPreview()`, `setTopBar(currentState, isScreenStarted)`, `setBottomBar(currentState, isScreenStarted)`, `event`, `navigateBack`, `showSnackbar(state: MutableState<VROSnackBarState>, message, ...)`, `UpdateTopBar { }`, `UpdateBottomBar { }`, `context`, `events`, `coroutineScope`.

### Handlers — `com.vro.compose.handler`
All have `events`, `context` and `event(...)`.

| Class | Implement |
| --- | --- |
| `VRODialogHandler<E>` | `@Composable OnDialog(data: VRODialogData)` |
| `VROErrorHandler<E>` | `@Composable OnError(error: Throwable, data: Any?)` |
| `VROOneTimeHandler<S, E>` | `onOneTime(id: Int, state: S)` |

### Dialogs and bottom sheets — `com.vro.compose.dialog`, `com.vro.compose.extensions`
`VROComposableDialogContent<S, E>`, `VROComposableViewModelBottomSheetContent<S, E>` and `VROComposableBottomSheetContent<S>` (implement `ComposableContent(state, dismiss)` and `ComposablePreview()`); `VROComposableDialog(viewModel, content, listener, onDismiss)`; `VroBottomSheet(...)`; `VRODialogListener` (`com.vro.dialog`). See [Dialogs and bottom sheets](Dialogs-and-bottom-sheets).

### Bars, snackbar and states — `com.vro.compose.states`, `com.vro.compose.components`
`VROTopBarBaseState` (`VROTopBarState`, `VROTopBarStartState`, `VROTopBarButton`), `VROBottomBarBaseState` (`VROBottomBarState(selectedItem)`, `VROBottomBarStartState`, `VROBottomBarValue`), `VroTopBar`, `VROBottomBar`, `VROBottomBarItem`, `VROSnackBarState`, `VROSnackbar`, `rememberSheetState()`.

### CompositionLocals — `com.vro.compose.composition`
`LocalTopBarState`, `LocalBottomBarState`, `LocalSnackbarState`, `LocalBottomBarScrollProgress`, `LocalSharedTransitionScope`, `LocalAnimatedVisibilityScope`.

### Theme — `com.vro.compose.theme`
`VROComposableMaterialTheme(lightColors, darkColors, typography)`, `VROComposableCustomTheme(lightColors, darkColors, typography)`, `VROColorScheme(background)`, `VROTypographyScheme`.

### Skeleton — `com.vro.compose.skeleton`
`VROSkeleton` (`SkeletonContent()`, `SkeletonPreview()`), `VROSkeletonDefault`, `VROTextSkeleton`, `VROButtonSkeleton`, `vroSkeletonBrush`.

### Utilities
`isTablet()`, `Modifier.tabletModifier { }`, `Modifier.mobileModifier { }`, `Modifier.vroVerticalScroll(removeFocus)` (`com.vro.compose.utils`); `@VROLightMultiDevicePreview`, `@VRODarkMultiDevicePreview`, `@VROMultiDevicePreview` (`com.vro.compose.preview`); `vroScopeName<T>()` (`com.vro.compose.di`).

## vro-core-androidx (transitive)
`VRONavigator<D>`, `VROFragmentNavigator<D>`, `injectViewModel`, `VROViewModelTest`, `VROTestDefaultConcurrencyManager`, `createLifecycleEventObserver(...)`.
