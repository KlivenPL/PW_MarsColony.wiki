# Testing features
If you, as a tester, want to test the Engine properly, you have to always test the functionality of Main Classes, that are:
* ColonyContext
* Registrator
* Actions
* AffectorsManager
* Simulator

First try to play [Simplified Gameplay](https://github.com/KlivenPL/PW_MarsColony/wiki/Simplified-Gameplay).  
Then:

* To test ColonyContext
```C#
ColonyContext.Create() // should create new Context without throwing an error
ColonyContext.Load(FileInfo file) // should correctly load context from proper previously saved file.
ColonyContext.Save(FileInfo file) // should correctly save context to given file.
```

* To test Registrator
```C#
// example
var scientist = new Scientist();
Simulator.Current.NextTurn();
// now Scientist should be registered in proper registers (depends on what interfaces it implements)
```
* To test Actions
```C#
ColonyActions.Initalize(); // should load all Actions without throwing any errors.
// Now generate new World
ColonyActions.ExecuteAction<World>(AvailableActions.GenerateNewWorld_Static_User_Paramless, null); // generates successfully
// then you should test for cases when particaular Actions should not be accepted to call.
// then
var actions = ColonyActions.GetAvailableActions(); // gets available actions at current time.
var handlerActions = ColonyActions.GetAvailableActions(handler); // gets available actions for handler at current time.
```
* To test AffectorsManager - the best way is to play SimplifiedGameplay and check on Stats.
* To test Simulator - the best way do this same as above.
### Consider writing own NUnit tests for automatization.