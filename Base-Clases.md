# State
***
The state is one of the most important part of the Vro framework. It controls all the view date and it can be defined as the "state of the view". it is the direct conection between the view model and the view. It is a simple data class acting as a LiveData.

**_Each fragment must have its own State class._**

***

```
data class StateExample(
    val userName: String
) : VROState
```

We should define a default state for the view.

```
data class StateExample(
    val userName: String
) : VROState {
    companion object {
        val DEFAULT = StateExample(
            userName = ""
        )
    }
}
```