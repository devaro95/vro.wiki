# Step-by-step guide

This guide builds a complete app with two screens using the **Template** approach: a **Home** screen with a button, and a **Detail** screen that receives a parameter. Every snippet uses the real VRO 2.3.0 API; the [`sampleapp`](https://github.com/devaro95/vro/tree/master/sampleapp) module contains the same pieces (`ui/template`, `ui/home`, `ui/detail`).

Suggested package layout for each screen:

```
ui/home/
├── HomeState.kt
├── HomeEvents.kt
├── HomeNavigator.kt          (Destinations + Navigator)
├── HomeViewModel.kt
├── HomeTemplate.kt           (Template + TemplateContent)
├── HomeTemplateRender.kt
└── mapper/
    ├── HomeTemplateMapper.kt
    └── HomeTemplateMapperImpl.kt
```

Before starting, add the dependencies and start Koin as explained in [Installation](Installation).

## 1. State

The state holds **everything the screen shows**. It is an immutable data class that implements `VROState`, with an initial value the ViewModel starts from.

```kotlin
data class HomeState(
    val counter: Int,
    val isLoading: Boolean,
) : VROState {
    companion object {
        val INITIAL = HomeState(counter = 0, isLoading = false)
    }
}
```

> [!TIP]
> Keep raw data in the state (numbers, dates, enums, domain models). Turning them into text or colors is the Mapper's job.

## 2. Events

Events are **everything the user can do**. Use a sealed class implementing `VROEvent`.

```kotlin
sealed class HomeEvents : VROEvent {
    data object Increment : HomeEvents()
    data object OpenDetail : HomeEvents()
}
```

## 3. Destinations and Navigator

Destinations are **where the screen can go**: a sealed class extending `VRODestination`. A destination may carry data.

The Navigator translates each destination into a real navigation. It extends `VROComposableNavigator<D>` and implements `onDestination`.

```kotlin
sealed class HomeDestinations : VRODestination() {
    data class Detail(val counter: Int) : HomeDestinations()
}

class HomeNavigator(
    activity: VROComposableActivity,
    navController: NavController,
) : VROComposableNavigator<HomeDestinations>(activity, navController) {

    override fun onDestination(destination: HomeDestinations) {
        when (destination) {
            is HomeDestinations.Detail -> navigate(
                destination = DetailTemplate::class,
                starter = DetailStarter(counter = destination.counter),
            )
        }
    }
}
```

`navigate(...)` also accepts `popDestination`, `inclusive` and `singleTop`. Other helpers: `navigateBack(result)`, `finish()`, `startActivity(intent)`. See [Navigation](Navigation).

## 4. ViewModel

The ViewModel extends `VROViewModel<S, D, E>`. It must define `initialState` and `onEvent`.

```kotlin
class HomeViewModel(
    private val getCounter: GetCounterUseCase,
) : VROViewModel<HomeState, HomeDestinations, HomeEvents>() {

    override val initialState: HomeState = HomeState.INITIAL

    override fun onStart() {
        updateScreen { copy(isLoading = true) }
        executeCoroutine { getCounter.execute(Unit) }
            .onSuccess { counter -> updateScreen { copy(counter = counter, isLoading = false) } }
            .onError { error -> updateError(error) }
    }

    override fun onEvent(event: HomeEvents) {
        when (event) {
            HomeEvents.Increment -> updateScreen { copy(counter = counter + 1) }
            HomeEvents.OpenDetail -> navigate(HomeDestinations.Detail(checkDataState().counter))
        }
    }
}
```

What the ViewModel can do:

| Call | Effect |
| --- | --- |
| `updateScreen { copy(...) }` | Changes the state **and** redraws the screen. |
| `updateScreen()` | Redraws with the current state (also closes a dialog that is showing). |
| `updateState { copy(...) }` | Changes the state **without** redrawing. |
| `checkDataState()` | Returns the current state. |
| `navigate(destination)` | Asks the Navigator to go to a destination. |
| `doBack(result)` | Goes back, optionally with a `VROBackResult`. |
| `updateDialog(VRODialogData(type, value))` | Shows a dialog (see [Dialogs](Dialogs-and-bottom-sheets)). |
| `updateError(throwable, data)` | Sends an error to the screen's error handler. |
| `updateOneTime(id, state)` | Fires a one-time event (toast, intent…). |
| `showSkeleton()` | Shows the screen's skeleton (loading placeholder). |
| `executeCoroutine { }` | Runs suspend code with `onSuccess` / `onError` / `onFinish` callbacks. |

The lifecycle callbacks (`onStarter`, `onStart`, `onResume`, `onPause`, `getResult`, `onBackSystem`) are explained in [Lifecycle and events](Lifecycle-and-events).

## 5. Mapper and MapperImpl

The Mapper is the **only place with texts, colors, icons and formats**. Declare an interface extending `VROTemplateMapper` and implement it. Mapper functions can be `@Composable`, so they can read resources and theme values.

```kotlin
interface HomeTemplateMapper : VROTemplateMapper {
    @Composable fun title(): String
    @Composable fun counterText(counter: Int): String
    @Composable fun buttonLabel(): String
    @Composable fun accentColor(): Color
}

class HomeTemplateMapperImpl : HomeTemplateMapper {
    @Composable override fun title() = stringResource(R.string.home_title)
    @Composable override fun counterText(counter: Int) = pluralStringResource(R.plurals.home_counter, counter, counter)
    @Composable override fun buttonLabel() = stringResource(R.string.home_increment)
    @Composable override fun accentColor() = MaterialTheme.colorScheme.primary
}
```

## 6. TemplateRender

The render implements `VROTemplateRender<E, S>`. It receives the state, the event launcher and the mapper, and exposes the composables of the screen. It sends events with `event(...)` and can go back with `doBack(result)`.

```kotlin
class HomeTemplateRender(
    override val state: HomeState,
    override val events: VROEventLauncher<HomeEvents>,
    val mapper: HomeTemplateMapper,
) : VROTemplateRender<HomeEvents, HomeState> {

    @Composable
    fun GetScreen() {
        Column(modifier = Modifier.padding(24.dp)) {
            Text(text = mapper.title(), color = mapper.accentColor())
            Text(text = mapper.counterText(state.counter))
            Button(onClick = { event(HomeEvents.Increment) }) {
                Text(text = mapper.buttonLabel())
            }
            Button(onClick = { event(HomeEvents.OpenDetail) }) {
                Text(text = "→")  // better: mapper.detailLabel()
            }
        }
    }
}
```

> [!IMPORTANT]
> Keep the render free of fixed colors, texts and icons: everything comes from the state or the mapper. That is what makes a template reusable.

## 7. Template and TemplateContent

`VROTemplateContent` connects mapper and render and draws the screen. `VROTemplate` is the class registered in navigation; it just points to its content.

```kotlin
class HomeTemplate(
    override val templateContent: VROTemplateContent<HomeState, HomeEvents, HomeTemplateMapper, HomeTemplateRender> =
        HomeTemplateContent(),
) : VROTemplate<HomeState, HomeEvents, HomeTemplateMapper, HomeTemplateRender>()

class HomeTemplateContent :
    VROTemplateContent<HomeState, HomeEvents, HomeTemplateMapper, HomeTemplateRender>() {

    override val mapper: HomeTemplateMapper by injectMapper()

    override fun render(state: HomeState): HomeTemplateRender =
        HomeTemplateRender(state = state, events = events, mapper = mapper)

    @Composable
    override fun Content(state: HomeState) {
        render(state).GetScreen()
    }

    @Composable
    override fun ScreenPreview() {
        HomeTemplateRender(HomeState.INITIAL, VROEmptyEventLauncher(), HomeTemplateMapperImpl()).GetScreen()
    }
}
```

> [!WARNING]
> VRO creates the template **by reflection with a no-argument constructor**. Give every constructor parameter a default value (as above), or the app will crash when navigating to it.

`injectMapper()` resolves the mapper from the Koin scope of the `TemplateContent` (step 9). `VROTemplateContent` can also override `setTopBar` / `setBottomBar` (see [Customization](Customization)).

## 8. Starter: passing parameters (Detail screen)

To open a screen with data, define a **starter** implementing `VRONavStarter`. The navigator passes it in `navigate(..., starter = ...)` and the next ViewModel receives it in `onStarter`.

```kotlin
data class DetailStarter(val counter: Int) : VRONavStarter

class DetailViewModel : VROViewModel<DetailState, DetailDestinations, DetailEvents>() {

    override val initialState: DetailState = DetailState.INITIAL

    override fun onStarter(starter: VRONavStarter?) {
        // The starter is delivered once. When the screen comes back to the front,
        // onStarter is called again with null: ignore it.
        (starter as? DetailStarter)?.let { updateScreen { copy(counter = it.counter) } }
    }

    override fun onEvent(event: DetailEvents) {
        when (event) {
            DetailEvents.Back -> doBack()
        }
    }
}
```

The Detail screen has its own State, Events, Destinations (`sealed class DetailDestinations : VRODestination()`, possibly empty), Navigator, Template, TemplateContent, Render and Mapper, exactly like Home.

## 9. Koin module

```kotlin
val presentationModule = module {
    factoryOf(::GetCounterUseCase)

    factoryOf(::HomeViewModel)
    factoryOf(::DetailViewModel)

    scope<HomeTemplateContent> {
        scopedOf(::HomeTemplateMapperImpl) bind HomeTemplateMapper::class
    }
    scope<DetailTemplateContent> {
        scopedOf(::DetailTemplateMapperImpl) bind DetailTemplateMapper::class
    }
}
```

The default Mapper of each screen is registered **in the scope of its TemplateContent**. To change texts or colors for a flavor or a brand, register a different implementation there.

## 10. Activity

The app has a single Activity extending `VROComposableActivity`. Set the first screen with `startScreen` and register every screen in `createComposableContent`.

```kotlin
class MainActivity : VROComposableActivity() {

    override val startScreen = HomeTemplate::class

    override fun NavGraphBuilder.createComposableContent(navController: NavHostController) {
        vroComposableTemplate(
            viewModel = { injectViewModel<HomeViewModel>() },
            navigator = HomeNavigator(this@MainActivity, navController),
            content = HomeTemplate::class,
        )
        vroComposableTemplate(
            viewModel = { injectViewModel<DetailViewModel>() },
            navigator = DetailNavigator(this@MainActivity, navController),
            content = DetailTemplate::class,
        )
    }
}
```

`injectViewModel` is `com.vro.core_android.injection.injectViewModel`: it gets the ViewModel from Koin. VRO wraps it in an AndroidX ViewModel tied to the navigation entry, so it survives rotations.

`vroComposableTemplate` also accepts `enterTransition` and `exitTransition` (by default templates appear without animation).

Declare the Activity in the manifest as the launcher activity, and you are done. 🎉

## 11. Optional: shared base classes

Real apps usually add a base ViewModel and a base Navigator. For example, a base ViewModel that draws the current state as soon as the screen starts:

```kotlin
abstract class AppBaseViewModel<S : VROState, D : VRODestination, E : VROEvent> : VROViewModel<S, D, E>() {
    override fun onStart() {
        updateScreen()
    }
}
```

## Next steps

* [Navigation](Navigation): back results, popping the back stack, bottom bar navigation.
* [Lifecycle and events](Lifecycle-and-events): when each callback runs.
* [Dialogs and bottom sheets](Dialogs-and-bottom-sheets)
* [Customization](Customization): top bar, bottom bar, theme, skeletons.
* [Testing](Testing)

### Alternative: a Screen instead of a Template

If you do not need a mapper, replace steps 5 to 7 with a `VROScreen` and a `VROScreenContent`, and register it with `vroComposableScreen`:

```kotlin
class DetailScreen(
    override val screenContent: VROScreenContent<DetailState, DetailEvents> = DetailScreenContent(),
) : VROScreen<DetailState, DetailEvents>()

class DetailScreenContent : VROScreenContent<DetailState, DetailEvents>() {

    @Composable
    override fun Content(state: DetailState) {
        Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
            Text(text = state.counter.toString())
            Button(onClick = { event(DetailEvents.Back) }) { Text("Back") }
        }
    }

    @Composable
    override fun ScreenPreview() {
        Content(state = DetailState.INITIAL)
    }
}

// In the Activity
vroComposableScreen(
    viewModel = { injectViewModel<DetailViewModel>() },
    navigator = DetailNavigator(this@MainActivity, navController),
    content = DetailScreen::class,
)
```
