# Customization

## Theme

Set the theme on the Activity. There are two options; if both are set, `customTheme` wins. With neither, the content is drawn without a theme wrapper.

### Material 3 theme

```kotlin
class MainActivity : VROComposableActivity() {
    override val materialTheme: VROComposableMaterialTheme = SampleMaterialTheme
    // ...
}

val SampleMaterialTheme = VROComposableMaterialTheme(
    lightColors = lightColorScheme(primary = Color.Black, background = Color.White),
    darkColors = darkColorScheme(primary = Color.White, background = Color.Black),
    typography = SampleMaterialTypography,
)
```

VRO picks `lightColors` or `darkColors` from the system setting, wraps the app in `MaterialTheme` and uses `colorScheme.background` as the Scaffold background. Any null value falls back to the Material default.

### Custom theme (your own design tokens)

Extend `VROColorScheme` (it only requires `background`), optionally `VROTypographyScheme`, and `VROComposableCustomTheme`:

```kotlin
class SampleColorScheme(
    override val background: Color,
    val primary: Color,
    val bottomBarSelected: Color,
) : VROColorScheme(background)

data class SampleComposableCustomTheme(
    override val lightColors: SampleColorScheme,
    override val darkColors: SampleColorScheme? = null,
    override val typography: SampleTypographyScheme = SampleTypographyScheme(),
) : VROComposableCustomTheme(lightColors, darkColors, typography)
```

Expose the tokens to your composables by overriding `getProvidedValues()`:

```kotlin
class SampleMainActivity : VROComposableActivity() {

    override val customTheme: SampleComposableCustomTheme = SampleCustomTheme

    @Composable
    override fun getProvidedValues(): List<ProvidedValue<*>> {
        val colors = (if (isSystemInDarkTheme()) customTheme.darkColors else customTheme.lightColors)
            ?: customTheme.lightColors
        return listOf(
            LocalActivityColors provides colors,
            LocalActivityTypography provides customTheme.typography,
        )
    }

    companion object {
        val LocalActivityColors = staticCompositionLocalOf<SampleColorScheme> { error("No colors provided") }
        val LocalActivityTypography = staticCompositionLocalOf<SampleTypographyScheme> { error("No typography provided") }
    }
}
```

The default custom theme does **not** wrap the app in `MaterialTheme`. To combine your tokens with Material components, override `CreateCustomTheme` and finish by calling `Initialize(background)`:

```kotlin
@Composable
override fun CreateCustomTheme(theme: VROComposableCustomTheme) {
    val colors = if (isSystemInDarkTheme()) AppColors.Dark else AppColors.Light
    MaterialTheme(colorScheme = lightColorScheme(primary = colors.ink, background = colors.background)) {
        CompositionLocalProvider(LocalAppColors provides colors) {
            Initialize(colors.background)
        }
    }
}
```

## Top bar

Each screen decides its top bar. In a `VROTemplateContent` override `setTopBar(currentState)`; in a `VROScreenContent` override `setTopBar(currentState, isScreenStarted)`. Return a `VROTopBarState` to show a bar, or keep the default `VROTopBarStartState()` (hidden).

```kotlin
override fun setTopBar(currentState: VROTopBarBaseState, isScreenStarted: Boolean) = VROTopBarState(
    title = {
        Text(text = context.getString(R.string.detail_toolbar), fontSize = 16.sp)
    },
    navigationButton = {
        IconButton(onClick = { navigateBack() }) {
            Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = null)
        }
    },
    background = Color(0xFFF8F8F6),
)
```

`VROTopBarState` fields: `title`, `navigationButton`, `actionButton` (a `RowScope` composable), `height`, `background` (default: `MaterialTheme.colorScheme.background`) and `visibility`. It is drawn by `VroTopBar`, a Material 3 `CenterAlignedTopAppBar`. `VROTopBarButton(icon, iconVector, onClick, tint, iconSize)` is a data holder you can use to build your buttons.

To change the bar while the screen is shown, call `UpdateTopBar { copy(title = { Text("New") }) }` from a `VROScreenContent`'s composables. In 2.3.0, `UpdateTopBar` / `UpdateBottomBar` of `VROTemplateContent` are not usable (see [FAQ](FAQ#known-limitations-in-230)): in templates, use `setTopBar` / `setBottomBar`.

> [!TIP]
> If you build your own top bar inside the screen (as many custom designs do), just keep the default hidden state.

## Bottom bar

The bottom bar is drawn by the Activity and shown per screen.

1. Define the items as values of `VROBottomBarValue`:

```kotlin
enum class SampleBottomBarValue : VROBottomBarBaseState.VROBottomBarValue { HOME, PROFILE }
```

2. Draw the bar in the Activity, using `navigate(...)` to switch tabs (it clears the back stack):

```kotlin
@Composable
override fun BottomBar(selectedItem: VROBottomBarBaseState.VROBottomBarValue) {
    VROBottomBar(
        selectedItem = selectedItem,
        background = Color.White,
        itemList = listOf(
            VROBottomBarItem(value = SampleBottomBarValue.HOME, icon = R.drawable.ic_home, onClick = { navigate(HomeTemplate::class) }),
            VROBottomBarItem(value = SampleBottomBarValue.PROFILE, icon = R.drawable.ic_profile, onClick = { navigate(ProfileTemplate::class) }),
        ),
    )
}
```

`VROBottomBar(modifier, itemList, height = 55.dp, background = Color.Black, selectedItem)` is a Material 3 `BottomAppBar`. `VROBottomBarItem` accepts `value`, `icon`, `iconSelected`, `iconTint`, `iconSelectedTint`, `iconSize` (24 dp), `contentDescription`, `text` (a composable that receives `isSelected`) and `onClick`. You can draw any composable instead (the sample draws its own floating bar in `SampleBottomBar`).

3. Show it on the screens that need it, telling which item is selected:

```kotlin
override fun setBottomBar(currentState: VROBottomBarBaseState, isScreenStarted: Boolean) =
    VROBottomBarBaseState.VROBottomBarState(selectedItem = SampleBottomBarValue.PROFILE)
```

(`setBottomBar(currentState)` in a `VROTemplateContent`.) Screens that keep the default `VROBottomBarStartState` hide it. In a `VROScreenContent`, `UpdateBottomBar { copy(...) }` changes it while the screen is shown.

The bottom bar floats over the content: the content is drawn behind it, so leave bottom padding in scrollable screens.

### Hide on scroll

Set `override val bottomBarHidesOnScroll = true` in the Activity. VRO then publishes `LocalBottomBarScrollProgress` (from `0f` at rest or scrolling up to `1f` after scrolling down 120 dp). Your `BottomBar` decides what to do with it (hide, shrink…):

```kotlin
val scrollProgress = LocalBottomBarScrollProgress.current
val barHeight by animateDpAsState(56.dp - 6.dp * scrollProgress)
```

## Snackbar

From a `VROScreenContent`:

```kotlin
val snackBarState = LocalSnackbarState.current
Button(onClick = {
    showSnackbar(state = snackBarState, message = "Hi mate!", actionLabel = "Press Me")
}) { Text("Show") }
```

`showSnackbar` also accepts `duration`, `textColor`, `backgroundColor`, `actionColor`, `onAction` and `onDismiss`.

In a `VROTemplateContent`, `showSnackbar(message, ...)` has no `state` parameter and uses the `snackbarState` property, which you must assign first: `snackbarState = LocalSnackbarState.current` inside `Content`.

## Skeleton

A skeleton is the placeholder shown until the ViewModel emits its first state (or when it calls `showSkeleton()`).

```kotlin
class SampleHomeSkeleton : VROSkeleton() {
    @Composable
    override fun SkeletonContent() {
        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            repeat(4) {
                VROTextSkeleton(
                    modifier = Modifier.padding(top = 16.dp).clip(CircleShape),
                    width = 100.dp,
                    height = 35.dp,
                    skeletonBrush = vroSkeletonBrush(color = Skeleton),
                )
            }
        }
    }

    @VROLightMultiDevicePreview
    @Composable
    override fun SkeletonPreview() = SkeletonContent()
}

class SampleHomeScreen(
    override val screenContent: VROScreenContent<SampleHomeState, SampleHomeEvents> = SampleHomeScreenContent(),
    override val skeleton: VROSkeleton = SampleHomeSkeleton(),
) : VROScreen<SampleHomeState, SampleHomeEvents>()
```

Building blocks: `VROTextSkeleton` (rectangle), `VROButtonSkeleton` (circle) and `vroSkeletonBrush(color, repeatMode)` (animated shimmer).

## Tablet layouts

Set `tabletDesignEnabled = true` in your `VROScreen` / `VROTemplate` and override `TabletContent(state)`. On screens 600 dp wide or more, VRO draws `TabletContent` instead of the normal content.

Utilities: `isTablet()`, `Modifier.tabletModifier { ... }` and `Modifier.mobileModifier { ... }` (apply a modifier only on tablets or only on phones), and `Modifier.vroVerticalScroll(removeFocus = false)` (vertical scroll; with `removeFocus = true` it clears focus while scrolling).

## Previews

`@VROLightMultiDevicePreview` (Pixel 3 + Pixel Tablet, light background), `@VRODarkMultiDevicePreview` and `@VROMultiDevicePreview` (both).

## Activity hooks

| Member | Use |
| --- | --- |
| `onInitialized()` | Called once the `NavController` is ready. |
| `Initialize(backgroundColor)` | Builds the Scaffold and the `NavHost`; call it from a custom `CreateCustomTheme`. |
| `getCurrentScreen()` | Route of the current screen. |
