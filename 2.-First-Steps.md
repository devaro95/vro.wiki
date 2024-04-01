# Using the State
The state will be responsible for containing all the screen information. To do this, we will add the necessary variables that will be updated when painting the screen.

We will work at all times with a sample screen based on a basic user login.

We add two variables to the state that will contain the information the user enters: Username and Password.

```
data class LoginState(){
     val username: String,
     val password: String
} : VROState {
     companion object{
          val INITIAL = LoginState(
              username = "",
              password = ""
     } // This will be the initial state for the screen (We will use it later in the view model)
} 
```

In this example, we have the state for a Login screen, and this screen will capture the username and password when entered by the user.

# Adding a Navigator
After the State, we will create the LoginNavigator and its possible destinations.

```
class LoginNavigator(
    activity: VROComposableActivity,
    navController: NavController,
) : VROComposableNavigator<LoginDestinations>(activity, navController) {

    override fun navigate(destination: LoginDestinations) {
        //This function can be used to navigate
    }

    sealed class LoginDestinations : VRODestination() This sealed class will be inherited in the future.
}
```

# Creating the Events
Now, we will create the Event class. We will use this class to group all possible actions that the user can perform on the screen.

WIP
