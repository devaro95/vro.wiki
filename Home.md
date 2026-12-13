# Welcome to the VRO wiki 👋

VRO is an Android architecture framework for **Jetpack Compose**, based on [EMA](https://github.com/carmabs/ema). It follows **MVI driven by states** and keeps a **clean architecture** split per screen:

| Piece | Responsibility |
| --- | --- |
| **State** (`VROState`) | Everything the screen shows. Immutable data class. |
| **Events** (`VROEvent`) | Everything the user can do on the screen. |
| **Destinations** (`VRODestination`) + **Navigator** | Where the screen can go and how to get there. |
| **ViewModel** (`VROViewModel`) | Receives events, updates the state, navigates, shows dialogs and errors. |
| **Template** + **TemplateContent** | Plug the screen into VRO: mapper, render, top/bottom bar. |
| **TemplateRender** | The composables that draw the state. |
| **Mapper** + **MapperImpl** | Texts, colors, icons and formats used by the render. |

Current version: **2.3.0** on Maven Central (`io.github.devaro95.vro:vro-core` and `io.github.devaro95.vro:vro-compose`).

## Where to start

1. 📦 [Installation](Installation): add the dependencies and set up Koin.
2. 🧠 [Core concepts](Core-concepts): how data flows through a VRO screen.
3. 🚀 [Step-by-step guide](Step-by-step-guide): build a complete screen, from the State to the Activity.
4. Then go deeper:
   * 🧭 [Navigation](Navigation): destinations, starters, back results, bottom bar navigation.
   * ♻️ [Lifecycle and events](Lifecycle-and-events): ViewModel callbacks and everything the ViewModel can emit.
   * 💬 [Dialogs and bottom sheets](Dialogs-and-bottom-sheets)
   * 🎨 [Customization](Customization): theme, top bar, bottom bar, snackbar, skeleton, tablet layouts.
   * 📖 [Components reference](Components-reference): every public class and its API.
   * 🧪 [Testing](Testing)
   * ❓ [FAQ](FAQ)
   * 🗒️ [Version updates](Version-Updates)

The [`sampleapp`](https://github.com/devaro95/vro/tree/master/sampleapp) module of the repository is a runnable example of every feature described here.
