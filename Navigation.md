# Navigation
Navigation in Potlucky app is done using React-Navigation https://reactnavigation.org/docs/navigators/ and all navigation code can be found in ./js/navigation/ from the project root.

## Adding new screens
#### The first step we need to decide if the screen is to be part of our root Stack Navigator or will be part of a Tabbed Navigation

![Navigation Image](http://i.imgur.com/HFe8rg0.png)

#### From the image above we see that the Stack Navigation Screens do not have the tab bar at the bottom, which is ment to trigger screen changes.

## Adding a Stack Navigation Screen
To add a new Screen to the Stack Navigation simply go to the NavigationLayout.ios.js file and append your Screen component to the StackNavigator.

ie. if our Stack Navigator was 

```javascript
export default StackNavigator({
  Login: { screen: SignInSignUpScreen },
  HomeScreenNavigator: { screen: HomeScreenNavigator },
},
{
  initialRouteName: 'Login',
  headerMode: 'screen'
}) 
```

and we wanted to add a NumberOfGuest Screen we would simply add it to the StackNavigator Object

```javascript
export default StackNavigator({
  Login: { screen: SignInSignUpScreen },
  HomeScreenNavigator: { screen: HomeScreenNavigator },
  NumberOfGuest: { screen: NumberOfGuestScreen },  // New Screen Added
},
{
  initialRouteName: 'Login',
  headerMode: 'screen'
}) 
```

Now to access this screen we need would need to push it onto the StackNavigator Stack and to do that we use the navigators navigate method.

Every Screen component that is added to our StackNavigator will have a navigation property added to its props.  This prop is contains the navigate method we want to use.

So for example if we had a Screen that we wanted to link to the NumberOfGuests Screen we could add a button on that screen and call the navigate method to go to the NumberOfGuests Screen like below:

```
<Button
  onPress={() => navigation.navigate('NumberOfGuests')}
  title="Go To NumberOfGuests Screen"
/>
```