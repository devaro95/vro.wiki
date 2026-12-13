# FAQ

### The app crashes with `NoSuchMethodException` when opening a screen
VRO creates `VROTemplate` and `VROScreen` classes by reflection with a no-argument constructor. Give every constructor parameter a default value:

```kotlin
class HomeTemplate(
    override val templateContent: VROTemplateContent<...> = HomeTemplateContent(),
) : VROTemplate<...>()
```

The same applies to navigation bottom sheet contents.

### `NoDefinitionFoundException` for my Mapper
The mapper is resolved from the Koin scope of its **TemplateContent**, not from the root scope. Register it as:

```kotlin
scope<HomeTemplateContent> {
    scopedOf(::HomeTemplateMapperImpl) bind HomeTemplateMapper::class
}
```

and declare it with `override val mapper: HomeTemplateMapper by injectMapper()`.

### My screen does not update
`updateState { }` changes the state without redrawing. Use `updateScreen { }`, or call `updateScreen()` after `updateState`.

### How do I close a dialog?
Emit a normal state: `updateScreen()`. Dialogs live in the stepper; the next state emission replaces them.

### `onStart` (or `onStarter`) runs again when I come back to a screen
That is expected: VRO calls the lifecycle callbacks every time the screen enters the composition. The ViewModel (and its state) is the same instance, so guard one-time work with a flag. See [Lifecycle and events](Lifecycle-and-events).

### `onStarter` receives `null`
Starters are delivered once and kept in memory. You get `null` when the screen comes back to the front, and also when Android restores the app after killing the process. Store what you need in the ViewModel the first time, and decide what to do if it never arrived (for example, `doBack()`).

### Some events are lost when several arrive at once
The default event flow keeps one pending event and drops the oldest. Override `eventObservable` with a bigger buffer in your base ViewModel:

```kotlin
override val eventObservable: MutableSharedFlow<E> = MutableSharedFlow(extraBufferCapacity = 64)
```

### Can I pass data back to the previous screen?
Yes: `doBack(VROBackResult(id, data))` in the closing screen and `resultListener(id) { }` inside `getResult()` in the previous one. See [Navigation](Navigation#back-results).

### Can the same screen appear twice in the back stack with different data?
The route of a screen is its class name, so a screen is a single destination in the graph. You can navigate to it again (use `singleTop = true` to avoid stacking copies), and each navigation can carry its own starter.

### Should I use `VROTemplate` or `VROScreen`?
`VROTemplate` for production screens: its Mapper keeps texts, colors and icons out of the layout, so you can change them per brand or flavor by binding another `MapperImpl`. `VROScreen` for quick or very simple screens. See [Core concepts](Core-concepts#template-or-screen).

### Which ViewModel class should a template use?
`VROViewModel<S, D, E>`, the same as a screen. `vroComposableTemplate` requires a `VROViewModel`.

### Where do texts go in a template?
In the Mapper. The Render takes everything from `state` and `mapper`, with no fixed colors, texts or icons.

### The custom theme does not style Material components
`customTheme` only provides your CompositionLocals and the background. Override `CreateCustomTheme` to wrap the app in `MaterialTheme` and call `Initialize(background)` inside. See [Customization](Customization#custom-theme-your-own-design-tokens).

### Content is hidden behind the bottom bar
The bottom bar floats over the content on purpose. Add bottom padding to scrollable screens that show it.

### Does VRO work with Kotlin Multiplatform?
`vro-core` and `vro-common` are multiplatform (JVM and iOS), so states, events, destinations and ViewModels can live in shared code. The UI layer (`vro-compose`) is Android only.

### Known limitations in 2.3.0
* `VROTemplateContent.UpdateTopBar` and `UpdateBottomBar` use internal properties that are never initialized for templates, so calling them throws. Use `setTopBar` / `setBottomBar` instead (they work in templates), or `VROScreenContent`.
* `VROTemplateContent.showSnackbar` needs `snackbarState` assigned first (`snackbarState = LocalSnackbarState.current` inside `Content`).
* `onDestroy()` of the ViewModel is not called by the Compose integration.
