# Dialogs and bottom sheets

VRO supports four kinds of overlays, from simplest to richest:

| Kind | State lives in | Opened with |
| --- | --- | --- |
| Simple dialog | The screen's ViewModel | `updateDialog(VRODialogData(type, value))` + `VRODialogHandler` |
| Dialog with its own ViewModel | A `VRODialogViewModel` | `VROComposableDialog(...)` from the dialog handler |
| Bottom sheet (stateful or stateless) | A `VRODialogViewModel`, or just an initial state | `VroBottomSheet(...)` from the dialog handler |
| Navigation bottom sheet | A `VROViewModel` with navigator | `navigate(MySheet::class)` after registering it with `vroBottomSheet(...)` |

## Simple dialogs: `updateDialog` + `VRODialogHandler`

1. The ViewModel emits a `VRODialogData(type: Int, value: Any? = null)`:

```kotlin
abstract class SampleBaseViewModel<S : VROState, D : VRODestination, E : VROEvent> : VROViewModel<S, D, E>() {

    fun showLoading() {
        updateDialog(VRODialogData(DIALOG_LOADING))
    }

    fun showSimpleDialog() {
        updateDialog(
            VRODialogData(
                DIALOG_SIMPLE,
                SampleSimpleDialogData(onButtonClick = ::hideSimpleDialog)
            )
        )
    }

    private fun hideSimpleDialog() {
        updateScreen()   // emitting a plain state hides the dialog
    }

    companion object {
        const val DIALOG_LOADING = 1000
        const val DIALOG_SIMPLE = 1001
    }
}
```

2. A `VRODialogHandler<E>` draws it:

```kotlin
open class SampleBaseDialogHandler<E : VROEvent> : VRODialogHandler<E>() {
    @Composable
    override fun OnDialog(data: VRODialogData) {
        when (data.type) {
            DIALOG_LOADING -> LoadingDialog()
            DIALOG_SIMPLE -> SampleSimpleDialog(data.value as SampleSimpleDialogData)
        }
    }
}
```

3. The screen (or template) uses that handler. A base class lets every screen share it:

```kotlin
abstract class SampleBaseScreen<S : VROState, E : VROEvent>(
    override val dialogHandler: VRODialogHandler<E> = SampleBaseDialogHandler(),
) : VROScreen<S, E>()
```

For a template, override `dialogHandler` in your `VROTemplate` subclass the same way.

Handlers (`VRODialogHandler`, `VROErrorHandler`, `VROOneTimeHandler`) have `context` and `event(...)` available, so a dialog button can send an event to the screen's ViewModel.

## Dialog with its own ViewModel

When a dialog has its own logic, give it a `VRODialogViewModel<S, E>` and a `VROComposableDialogContent<S, E>`:

```kotlin
class SampleVMDialogViewModel : VRODialogViewModel<SampleVMDialogState, SampleVMDialogEvents>() {

    override val initialState: SampleVMDialogState = SampleVMDialogState.INITIAL

    override fun onEvent(event: SampleVMDialogEvents) {
        when (event) {
            SampleVMDialogEvents.TextChange -> updateScreen { copy(buttonText = "Pressed") }
        }
    }
}

class SampleVMDialog : VROComposableDialogContent<SampleVMDialogState, SampleVMDialogEvents>() {

    @Composable
    override fun ComposableContent(state: SampleVMDialogState, dismiss: () -> Unit) {
        Column(Modifier.background(Color.White).padding(32.dp)) {
            SampleButton(text = state.buttonText, onClick = { event(TextChange) })
            SampleButton(text = "Hide Dialog", onClick = { (dialogListener as? SampleVMDialogListener)?.hideDialog() })
        }
    }

    @VROLightMultiDevicePreview
    @Composable
    override fun ComposablePreview() {
        ComposableContent(state = SampleVMDialogState.INITIAL, dismiss = {})
    }
}

interface SampleVMDialogListener : VRODialogListener {
    fun hideDialog()
}
```

Show it from the screen's dialog handler:

```kotlin
class SampleHomeDialogHandler : SampleBaseDialogHandler<SampleHomeEvents>() {
    @Composable
    override fun OnDialog(data: VRODialogData) {
        when (data.type) {
            SIMPLE_VIEW_MODEL_DIALOG -> VROComposableDialog(
                viewModel = { injectViewModel<SampleVMDialogViewModel>() },
                content = SampleVMDialog(),
                onDismiss = { event(SampleHomeEvents.VmDialogDismiss) },
                listener = object : SampleVMDialogListener {
                    override fun hideDialog() = event(SampleHomeEvents.VmDialogDismiss)
                }
            )
            else -> super.OnDialog(data)
        }
    }
}
```

`VROComposableDialogContent` options: `dismissOnBackPress` and `dismissOnClickOutside` (both `true` by default), an optional `skeleton`, and `onDialog(data)` / `onError(error, data)` to react to `updateDialog` / `updateError` from the dialog's own ViewModel. The dialog ViewModel gets `onStart()` and `onResume()`. `VRODialogViewModel.setInitialState(state)` replaces its state and redraws.

Remember to register the dialog ViewModel in Koin (`factoryOf(::SampleVMDialogViewModel)`).

## Bottom sheets from the dialog handler

`VroBottomSheet` shows a Material 3 modal bottom sheet. With a ViewModel:

```kotlin
SampleHomeViewModel.BOTTOM_SHEET -> VroBottomSheet(
    viewModel = { injectViewModel<SampleBottomSheetViewModel>() },   // a VRODialogViewModel
    content = SampleBottomSheet(),                                   // a VROComposableViewModelBottomSheetContent
    onDismiss = { event(SampleHomeEvents.BottomSheetDismiss) },
    fullExpanded = true
)
```

Without a ViewModel, pass a `VROComposableBottomSheetContent<S>` and an `initialState`:

```kotlin
VroBottomSheet(
    content = InfoSheet(),            // VROComposableBottomSheetContent<InfoState>
    initialState = InfoState(text = "Hi"),
    onDismiss = { event(HomeEvents.SheetClosed) },
)
```

Both accept `modifier`, `fullExpanded` (default `false`), `shape` (default `BottomSheetDefaults.ExpandedShape`), `containerColor` (default `Color.White`) and `listener`. The ViewModel variant also accepts `initialState`.

## Navigation bottom sheets

A bottom sheet that behaves like a screen (own `VROViewModel`, own navigator, can navigate and go back) is registered in the graph:

```kotlin
// Activity.createComposableContent
vroBottomSheet(
    viewModel = { injectViewModel<SampleBottomSheetNavViewModel>() },  // VROViewModel<S, D, E>
    navigator = SampleBottomSheetNavigator(this@SampleMainActivity, navController),
    content = SampleBottomSheet::class,                               // VROComposableViewModelBottomSheetContent<S, E>
)
```

Open it from any navigator with `navigate(SampleBottomSheet::class)` and close it from its ViewModel with `doBack()`. Its ViewModel receives `onStarter`, `onStart`, `getResult`, `onResume` and `onPause` like a screen.

There is also a stateless overload, `vroBottomSheet(initialState, content = MySheet::class, listener, onDismiss)`, for a `VROComposableBottomSheetContent<S>`.

The sheets live in the Activity's `ModalBottomSheetLayout` (rounded top corners of 10 dp).
