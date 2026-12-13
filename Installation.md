# Installation

## 1. Repositories

VRO is published on **Maven Central**.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

## 2. Dependencies

Group: `io.github.devaro95.vro`. Current version: **2.3.0**.

```toml
# gradle/libs.versions.toml
[versions]
vro = "2.3.0"
koin = "4.2.1"

[libraries]
vro-core = { group = "io.github.devaro95.vro", name = "vro-core", version.ref = "vro" }
vro-compose = { group = "io.github.devaro95.vro", name = "vro-compose", version.ref = "vro" }
koin-android = { group = "io.insert-koin", name = "koin-android", version.ref = "koin" }
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(libs.vro.core)
    implementation(libs.vro.compose)
    implementation(libs.koin.android)
}
```

Without a version catalog:

```kotlin
dependencies {
    implementation("io.github.devaro95.vro:vro-core:2.3.0")
    implementation("io.github.devaro95.vro:vro-compose:2.3.0")
    implementation("io.insert-koin:koin-android:4.2.1")
}
```

> [!IMPORTANT]
> The group is `io.github.devaro95.vro` (with `.vro` at the end). Older docs showed `io.github.devaro95:vro-compose`, which does not exist.

## 3. Modules

| Artifact | Platform | Contains |
| --- | --- | --- |
| `vro-core` | Kotlin Multiplatform (JVM, iOS) | `VROState`, `VROEvent`, `VRODestination`, `VRONavStarter`, `VROBackResult`, `VROViewModel`, `VRODialogViewModel`, `VRODialogData`, `VROUseCase`, `VROResult`, concurrency manager. Exposes Koin core and kotlinx-serialization. |
| `vro-compose` | Android | `VROComposableActivity`, `VROTemplate`, `VROTemplateContent`, `VROTemplateRender`, `VROTemplateMapper`, `VROScreen`, `VROScreenContent`, `VROComposableNavigator`, handlers, dialogs, bottom sheets, top/bottom bar states, skeletons, previews. |
| `vro-core-androidx` | Android | Pulled in by `vro-compose`: `VRONavigator`, `VROFragmentNavigator`, `injectViewModel`, `VROViewModelTest`, ViewModel factories. |
| `vro-common` | Kotlin Multiplatform | Pulled in by `vro-core`: constants (`EMPTY_STRING`, `INT_ZERO`…) and small extensions. |

You only declare `vro-core` and `vro-compose`; the rest comes transitively. `vro-compose` also exposes Material 3, Navigation Compose, Koin Compose and the Material icons.

VRO 2.3.0 is built with Kotlin 2.3.20, Koin 4.2.1, Navigation Compose 2.9.7, Material 3 1.3.2, `compileSdk` 36 and Java 21. Use a JDK 21 toolchain in your app.

## 4. Koin

VRO resolves ViewModels and Mappers with [Koin](https://insert-koin.io). Start Koin in your `Application`:

```kotlin
class SampleApp : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(applicationContext)
            modules(presentationModule)
        }
    }
}
```

```kotlin
val presentationModule = module {
    // ViewModels: a factory each
    factoryOf(::HomeViewModel)

    // Template mappers: scoped to their TemplateContent
    scope<HomeTemplateContent> {
        scopedOf(::HomeTemplateMapperImpl) bind HomeTemplateMapper::class
    }
}
```

Register the `Application` in the manifest (`android:name=".SampleApp"`) and you are ready: go to the [Step-by-step guide](Step-by-step-guide).
