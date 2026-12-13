# Core concepts

## MVI driven by states

VRO is an MVI architecture: the UI never changes itself. It sends an **event**, the **ViewModel** decides what happens and publishes a new **state**, and the UI draws that state.

```
                 event(HomeEvents.ButtonClick)
  ┌──────────────┐ ─────────────────────────────▶ ┌────────────────────┐
  │ Template /   │                                 │ ViewModel          │
  │ Screen       │ ◀───────────────────────────── │ onEvent(event)     │
  └──────────────┘    VROStepper (state, dialog,   │ updateScreen { }   │
        ▲             error, skeleton)             │ navigate(dest)     │
        │                                          └─────────┬──────────┘
        │                                                    │ VRONavigationState
        │                                          ┌─────────▼──────────┐
        └──────────── next screen ──────────────── │ Navigator          │
                                                   │ onDestination(d)   │
                                                   └────────────────────┘
```

* The **State** is a single immutable data class implementing `VROState`. It is the only source of truth for what the screen shows.
* The ViewModel holds the current state (`screenState`) and changes it with `updateScreen { copy(...) }`, which also tells the UI to redraw.
* Everything the ViewModel emits travels through a **stepper** (`VROStepper`): a normal state (`VROStateStep`), a state plus a dialog (`VRODialogStep`), a state plus an error (`VROErrorStep`) or a loading skeleton (`VROSkeletonStep`). One-time events (toasts, launching an intent…) travel on a separate channel.
* Navigation is also emitted by the ViewModel (`navigate(destination)`), but executed by the **Navigator**, which is the only class that knows about other screens.

## Clean architecture per screen

A VRO screen splits responsibilities so that each class has a single reason to change:

| Class | Knows about | Does not know about |
| --- | --- | --- |
| State | Data to show | Android, Compose |
| Events | User actions | How they are handled |
| ViewModel | State, events, destinations, use cases | Compose, other screens' classes, resources |
| Navigator | Destinations and the screens they open | Business logic |
| Template / TemplateContent | Which mapper and render to use, top/bottom bar | Logic |
| TemplateRender | Layout (composables) | Where texts, colors and icons come from |
| Mapper / MapperImpl | Texts, colors, icons, formats | Layout |

`vro-core` (states, events, destinations, ViewModels) is Kotlin Multiplatform and has no Android dependency, so the ViewModel layer can be unit tested on the JVM and shared.

For the domain and data layers VRO offers two small helpers: `VROUseCase<I, O>` (runs `useCaseFunction` on `Dispatchers.IO` by default) and `VROResult<T, E>` (success/failure with `map`, `flatMap`, `onSuccess`, `onFailure`…). See the [Components reference](Components-reference).

## Template or Screen?

VRO offers two ways to build the UI of a screen. Both share the same State, Events, Navigator and ViewModel.

| | **Template** (recommended) | **Screen** |
| --- | --- | --- |
| Classes | `VROTemplate` + `VROTemplateContent` + `VROTemplateRender` + `VROTemplateMapper` | `VROScreen` + `VROScreenContent` |
| Registered with | `vroComposableTemplate(...)` | `vroComposableScreen(...)` |
| Texts, colors, icons | In the Mapper, injected per screen with Koin | Wherever you put them |
| Best for | Apps that want swappable look & texts (white label, A/B, brands) and a render without hard-coded values | Small screens, prototypes |
| Default transition | None (instant) | 400 ms fade |

With a Template, the render contains **no fixed colors, texts or icons**: it asks the mapper. Changing a brand or a copy means providing a different `MapperImpl` in Koin, without touching the layout.

## The Activity

A VRO app is a single `VROComposableActivity`. It creates the `NavHost`, the `Scaffold` (top bar, bottom bar, snackbar host) and a modal bottom sheet layout, applies the theme, and registers every screen of the app in `createComposableContent`. Screens are identified by their class: the route of a screen is its fully qualified class name (`KClass.destinationRoute()`).

## Dependency injection

ViewModels are resolved from Koin when a screen is registered (`injectViewModel<HomeViewModel>()`) and wrapped in an AndroidX `ViewModel`, so they survive configuration changes. Each `VROTemplateContent` (and `VROTemplate`, `VROScreenBase`) is a `KoinScopeComponent`: it owns a Koin scope named after its class, which is where its Mapper lives (`scope<HomeTemplateContent> { scopedOf(::HomeTemplateMapperImpl) bind HomeTemplateMapper::class }`).

Next: [Step-by-step guide](Step-by-step-guide).
