# **UPDATE TO 1.7.0**
- VROSections has been deleted.
- VROViewModelBasics added to encapsulate all the viewmodel common logic.
- Starter logic updated.
- VROComposableFragment updated to use same compose initialization.
- VROFragmentScreen deleted (Now Composable Fragments use the same VROScreen than Composable Screens).
- VROStateDialog class added to create Dialogs with viewmodel.
- VRODialogViewModel logic updated.
- Now all the viewmodels use the same updateScreen() function to update the state and refresh the screen.
- Error trigger/listener added to viewmodel. Now you can trigger error events to your Screens.
```kotlin
//Trigger (ViewModel class)
fun updateError(error: Throwable, data: Any? = null) {
        observableStepper.tryEmit(VROStepper.VROErrorStep(error, data))
}

//Listener (Screen class)
@Composable
    open fun OnError(error: Throwable, data: Any?) = Unit
```
- Single trigger/listener added to viewmodel. Now you can trigger simple events that are only triggered once from the ViewModel to the Screens.
```kotlin
//Trigger (ViewModel class)
fun updateOneTime(id: Int, state: S) {
     observableOneTime.tryEmit(VROOneTimeState.Launch(state = state, id = id))
}

//Listener (Screen class)
open fun oneTimeHandler(id: Int, state: S) = Unit
```
- Screen TopBar buttons and title are now composable functions. Now you can add any composable you want to the buttons.
```kotlin
title = {
        Text(
            text = context.getString(R.string.home_toolbar),
            fontSize = 16.sp,
            textAlign = TextAlign.Center
        )
    },
    actionButton = {
        SetTopBarButton(
            VROTopBarButton(
                iconVector = Icons.Default.Person,
                iconSize = 26.dp,
                onClick = onAction
            )
        )
    }
```
- VROSkeleton class added to add a skeleton to VROScreen.
```kotlin
abstract class VROSkeleton {
    @Composable
    abstract fun SkeletonContent()

    @Composable
    abstract fun SkeletonPreview()
}
```
- Now you can use VROViewModelTest to test all your viewModels.

```kotlin
fun verifyDialog(dialogType: Int)
fun verifyUpdateScreen()
fun verifyNavigation(destination: KClass<*>)
fun verifyNoNavigation(destination: KClass<*>)
fun verifyNavigation(destination: VRODestination)
fun verifyNavigateBack(result: Serializable? = null)
fun verifyError()
fun verifyError(error: Throwable)
fun verifyOneTime(id: Int)
```