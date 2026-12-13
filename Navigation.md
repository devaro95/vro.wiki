# Navigation

Navigation in VRO has three parts:

1. The **ViewModel** decides *that* it wants to go somewhere: `navigate(destination)` or `doBack(result)`.
2. The **Destination** (`VRODestination`) describes *where*, with any data it needs.
3. The **Navigator** (`VROComposableNavigator`) decides *how*: which screen, with which starter, popping what.

Screens are identified by their class. The route of a screen is `MyTemplate::class.destinationRoute()`, its fully qualified class name, so a screen can only appear once in the graph.

## Destinations

```kotlin
sealed class HomeDestinations : VRODestination() {
    data object Profile : HomeDestinations()
    data class Detail(val id: String) : HomeDestinations()
}
```

A screen without destinations still needs the type: `sealed class AboutDestinations : VRODestination()`. Several screens can share one sealed class of destinations (the sample uses `SampleDestinations` for most screens).

`VRODestination` keeps an internal `isNavigated` flag so that the same emission is not executed twice when the screen recomposes; `navigate()` resets it, so you can navigate to the same destination object again.

## Navigator

```kotlin
class HomeNavigator(
    activity: VROComposableActivity,
    navController: NavController,
) : VROComposableNavigator<HomeDestinations>(activity, navController) {

    override fun onDestination(destination: HomeDestinations) {
        when (destination) {
            HomeDestinations.Profile -> navigate(ProfileTemplate::class)
            is HomeDestinations.Detail -> navigate(
                destination = DetailTemplate::class,
                starter = DetailStarter(destination.id),
            )
        }
    }
}
```

### Navigator API

| Function | Description |
| --- | --- |
| `navigate(destination: KClass<out Any>, starter: VRONavStarter? = null, popDestination: KClass<out Any>? = null, inclusive: Boolean = false, singleTop: Boolean = false)` | Opens a screen, template or navigation bottom sheet. Hides the keyboard first. `popDestination` + `inclusive` pop the back stack up to that screen; `singleTop` avoids a second copy on top. |
| `navigateBack(result: VROBackResult?)` | Pops the back stack (storing the result, if any). If there is nothing to pop, finishes the Activity. |
| `finish()` | Finishes the Activity. |
| `startActivity(intent: Intent)` | Starts another Activity. |
| `activity`, `navController` | The host `VROComposableActivity` and the `NavController`. |

Examples:

```kotlin
// After login, open Home and remove Login from the back stack
LoginDestinations.Home -> navigate(HomeTemplate::class, popDestination = LoginTemplate::class, inclusive = true)

// Open another Activity
SampleDestinations.ActivityFragmentNavigation -> startActivity(SampleFragmentActivity.createIntent(activity.baseContext))

// Explicit back destination
TicketDetailDestinations.Back -> navigateBack(null)
```

## Starters: passing parameters to the next screen

A starter is any class implementing `VRONavStarter`.

```kotlin
sealed class SampleDetailStarter : VRONavStarter {
    data class Initial(val state: SampleDetailState) : SampleDetailStarter()
}
```

The navigator passes it:

```kotlin
is DetailNavigation -> navigate(
    destination = SampleDetailScreen::class,
    starter = SampleDetailStarter.Initial(state = destination.state)
)
```

and the ViewModel of the next screen receives it in `onStarter`, before `onStart`:

```kotlin
override fun onStarter(starter: VRONavStarter?) {
    when (starter) {
        is SampleDetailStarter.Initial -> updateScreen { starter.state }
    }
}
```

> [!IMPORTANT]
> * A starter is delivered **once**. `onStarter` runs every time the screen enters the composition (for example when you come back to it from another screen); after the first time it receives `null`.
> * Starters are kept **in memory**, keyed by the navigation entry id. If Android kills the process and restores the app on that screen, `onStarter` receives `null`. Keep what you need from the starter in the ViewModel and decide what to do when it is missing (for example, go back).

## Going back

From the ViewModel:

```kotlin
doBack()                                   // back without result
doBack(VROBackResult(id = "colorPicked", data = color))
```

From a `VROTemplateRender` use `doBack(result)`; from a `VROTemplateContent` or `VROScreenContent` use `navigateBack(result)`. Both reach the ViewModel's `doBack`, which the navigator executes with `navigateBack(result)`.

The **system back button** calls `onBackSystem()` in the ViewModel, which by default does `doBack(null)`. Override it to intercept back (for example, to close a panel or ask for confirmation):

```kotlin
override fun onBackSystem() {
    if (checkDataState().isEditing) updateScreen { copy(isEditing = false) } else doBack()
}
```

## Back results

A `VROBackResult(id: String, data: Any? = null)` travels from the closing screen to the previous one:

1. The closing screen calls `doBack(VROBackResult("colorPicked", color))`. The navigator stores it under its `id` and pops.
2. When the previous screen resumes, VRO calls its ViewModel's `getResult()`. Read the result there with `resultListener`:

```kotlin
override fun getResult() {
    resultListener("colorPicked") { result ->
        updateScreen { copy(color = result.data as Color) }
    }
}
```

`resultListener(id) { }` (package `com.vro.navigation`) only fires if there is a stored result with that id, and removes it once read. A ViewModel can also store a result without navigating with `setResult(VROBackResult(...))`.

## Navigating from the Activity (bottom bar)

`VROComposableActivity.navigate(destination: KClass<out Any>, starter: VRONavStarter? = null)` opens a screen **clearing the whole back stack** (single top). It is meant for root navigation, such as bottom bar tabs:

```kotlin
@Composable
override fun BottomBar(selectedItem: VROBottomBarBaseState.VROBottomBarValue) {
    SampleBottomBar(
        onHomeClick = { navigate(SampleHomeScreen::class) },
        onProfileClick = { navigate(SampleProfileScreen::class) },
        selectedItem = selectedItem
    )
}
```

`getCurrentScreen()` returns the route of the current screen.

## Navigation bottom sheets

A bottom sheet with its own ViewModel and navigator can be a destination in the graph. Register it with `vroBottomSheet(...)` and open it with `navigate(MySheet::class)`. See [Dialogs and bottom sheets](Dialogs-and-bottom-sheets#navigation-bottom-sheets).

## Shared element transitions

The Activity wraps the `NavHost` in a `SharedTransitionLayout`. Read `LocalSharedTransitionScope.current` and `LocalAnimatedVisibilityScope.current` to use `Modifier.sharedElement(...)` between screens (see `SampleProfileScreenContent` in the sample).

## Fragments (legacy)

For apps that still use Fragments and the Navigation XML graph, `vro-compose` includes `VROComposableFragment` and `VROFragmentNavigator`, whose `navigateWithAction(action: Int, starter: VRONavStarter? = null)` navigates with an XML action. New code should use the single Compose Activity.
