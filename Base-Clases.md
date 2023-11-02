# State
The state is one of the most important part of the Vro framework. The state controls all the data for the view and its the direct conection with the viewModel. The state is a simple data class acting as a LiveData.

```
data class FavoritesState(
    val favorites: List<PharmacyModel> = emptyList(),
    val loadView: Boolean = false
) : VROState
```
