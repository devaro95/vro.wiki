# Lifecycle and events

## ViewModel lifecycle callbacks

VRO observes the lifecycle of each screen's navigation entry and calls the ViewModel:

| Lifecycle event | ViewModel call | Typical use |
| --- | --- | --- |
| `ON_CREATE` | `onStarter(starter: VRONavStarter?)` | Read the parameters of the screen. (Templates also apply their top/bottom bar here.) |
| `ON_START` | `onStart()` | Load data, start observing repositories. |
| `ON_RESUME` | `getResult()`, then `onResume()` | Read [back results](Navigation#back-results). `onResume()` by default does nothing visible. |
| `ON_PAUSE` | `onPause()` | Stop work tied to the visible screen. |
| Screen leaves the composition | `onPause()` | |
| System back button | `onBackSystem()` | Default: `doBack(null)`. |

> [!IMPORTANT]
> These callbacks run **every time the screen enters the composition**, not only the first time. When you navigate forward and then come back, the screen receives `onStarter(null)`, `onStart()`, `getResult()` and `onResume()` again. The ViewModel instance itself is kept (it lives in an AndroidX ViewModel tied to the navigation entry), so its state survives. If something must happen only once, guard it:

```kotlin
private var hasStarted = false

override fun onStart() {
    if (hasStarted) return
    hasStarted = true
    loadData()
}
```

`onDestroy()` exists in `VROViewModelCore` but the Compose integration does not call it.

## What the ViewModel can emit

### State

```kotlin
updateScreen { copy(name = newName) }  // change state + redraw
updateScreen()                          // redraw current state
updateState { copy(draft = text) }      // change state, no redraw
val state = checkDataState()            // read current state
```

The screen is drawn from the **last emitted** state. If no custom skeleton is set, the first frame uses `initialState`.

### Skeleton (loading placeholder)

If the screen (`VROScreenBase.skeleton`) has a custom `VROSkeleton`, the screen starts showing it and keeps it until the ViewModel emits its first state with `updateScreen`. You can show it again with `showSkeleton()`. See [Customization](Customization#skeleton).

### Dialogs

```kotlin
updateDialog(VRODialogData(type = DIALOG_LOADING))
updateDialog(VRODialogData(type = DIALOG_SIMPLE, value = SampleSimpleDialogData(onButtonClick = ::hide)))
```

The screen keeps drawing the state and the `dialogHandler.OnDialog(data)` composable draws the dialog. Call `updateScreen()` to hide it. By default `updateDialog` first redraws the current state (`clearScreen = true`). See [Dialogs and bottom sheets](Dialogs-and-bottom-sheets).

### Errors

```kotlin
updateError(error = exception, data = retryAction)
```

The screen's `errorHandler.OnError(error, data)` composable is drawn on top of the content.

### One-time events

For things that must happen once and not be repeated on recomposition (a toast, opening the camera, sharing a file):

```kotlin
// ViewModel
updateOneTime(id = ONE_TIME_LAUNCH, state = checkDataState())

// Screen
class SampleHomeOneTimeHandler : VROOneTimeHandler<SampleHomeState, SampleHomeEvents>() {
    override fun onOneTime(id: Int, state: SampleHomeState) {
        when (id) {
            ONE_TIME_LAUNCH -> Toast.makeText(context, "1000", Toast.LENGTH_LONG).show()
        }
    }
}
```

After the handler runs, VRO clears the one-time event (`clearOneTime()`).

### Navigation

`navigate(destination)` and `doBack(result)`: see [Navigation](Navigation).

## Events: from the UI to the ViewModel

Everything the user does is an event. Send it from:

* a `VROTemplateRender`: `event(HomeEvents.Increment)`
* a `VROTemplateContent` or `VROScreenContent`: `event(...)`
* a handler (`VRODialogHandler`, `VROErrorHandler`, `VROOneTimeHandler`): `event(...)`
* a dialog content: `event(...)`

VRO collects them and calls `onEvent(event)` on the ViewModel, on the main thread.

> [!NOTE]
> The default event flow (`eventObservable`) has a buffer of one event and drops the oldest when it overflows. If your screen can emit several events in a burst before they are processed, override it in your base ViewModel:
>
> ```kotlin
> override val eventObservable: MutableSharedFlow<E> = MutableSharedFlow(extraBufferCapacity = 64)
> ```

## Coroutines

`executeCoroutine` runs a suspend block on the ViewModel's `concurrencyManager` (main dispatcher by default) and lets you chain callbacks:

```kotlin
executeCoroutine { loginUseCase.execute(credentials) }
    .onSuccess { user -> navigate(LoginDestinations.Home) }
    .onError { error -> updateError(error) }
    .onFinish { updateScreen { copy(isLoading = false) } }
```

* `onSuccess` and `onError` can be chained in either order, then `onFinish`.
* `fullException = true` uses a regular `Job` instead of a `SupervisorJob`.
* For long-running collectors use the manager directly: `concurrencyManager.launch(fullException = false) { repository.observe().collect { ... } }`. Cancel everything with `concurrencyManager.cancelPendingTasks()` (suspend) or one job with `cancelTask(job)`.
* Tests replace the manager with `VROTestDefaultConcurrencyManager` (see [Testing](Testing)).

`VROUseCase<I, O>` runs its `useCaseFunction` on `Dispatchers.IO` (override `dispatcher` to change it), so calling `useCase.execute(input)` inside `executeCoroutine` keeps heavy work off the main thread.
