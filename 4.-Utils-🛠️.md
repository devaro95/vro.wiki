# Modifiers
Add a modifier to composable for tablet screens.
```kotlin
@Composable
fun Modifier.tabletModifier(modifier: Modifier.() -> Modifier): Modifier {
    return if (isTablet())
        this.then(modifier.invoke(this))
    else this
}
```
Add a modifier to composable for mobile screens.
```kotlin
@Composable
fun Modifier.mobileModifier(modifier: Modifier.() -> Modifier): Modifier {
    return if (!isTablet())
        this.then(modifier.invoke(this))
    else this
}
```
Add verticall scroll to composable.
```kotlin
@Composable
fun Modifier.vroVerticalScroll(): Modifier {
    return this.verticalScroll(rememberScrollState())
}
```