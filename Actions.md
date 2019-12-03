# Actions
`Actions` is another "**major concept**" in Mars Colony Engine.

It is the system that automatically registers methods that suppose to be Actions.

Take a look at a simplest **Action**:
```C#
// WorldActions.cs

[ActionRequirement(AvailableActions.GenerateNewWorld_Static_User_Paramless)]
private static bool GenerateNewWorldRequirement (ref string res) {
    return ColonyContext.Current.World == null;
}

[ActionProcedure(AvailableActions.GenerateNewWorld_Static_User_Paramless, null)]
private static World GenerateNewWorldProcedure (ref string res) {
    var world = new World();
    ColonyContext.Current.World = world;
    res = "World generated successfully";
    return world;
}
```
As you can see, Actions are actually two separate methods - **Action Requirement** and **Action Procedure**  
* **Action Requirement** checks if given action can be executed (in *business* and *technical* terms). **It is not required** for the Action to work. If not provided, **it "returns" true by default**. It must be marked with **ActionRequirement** attribute.
* **Action Procedure** is an Action itself.  It must be marked with **ActionProcedure** attribute.

Both attributes must have same AvailableActions enum assigned to them.

Example above is a static action, that does not take any parameters (except `ref string res` parameter, **that every ActionRequirement and ActionProcedure must have as the first parameter**)

But Actions can be more than that:
```C#
// ColonizerAction.cs

[ActionRequirement(AvailableActions.SpawnColonizer_Static_Simulation_Args)]
private static bool SpawnColonizerRequirement (ref string res) {
	return ColonyContext.Current.World != null;
}

[ActionProcedure(AvailableActions.SpawnColonizer_Static_Simulation_Args, null)]
private static Colonizer SpawnColonizerProcedure (ref string res, Type type) {
	Colonizer spawnedColonizer = null;
	if (type == typeof(Engineer)) {
		spawnedColonizer = new Engineer {
			BaseColonyStatsAffect = new Business.Stats.ColonyStats(0, 1, 0, 0),
			DeltaDayColonyStatsAffect = new Business.Stats.ColonyStats(-1, 0, 0, (int)(-2000 * KRandom.Float(0.8f, 1.2f))),
			Name = KRandom.Name(),
			Stats = new Business.Colonizers.ColonizerStats(KRandom.Float(80, 110), KRandom.Float(80, 110), KRandom.Float(80, 110), KRandom.Float(80, 110), KRandom.Float(30, 70))
		};
	} else {
	(...)
	if (spawnedColonizer == null)
		res = "Invalid Colonizer class was given.";

	return spawnedColonizer;
}
```
Action given above is an **static** action with **parameter** *Type*.  
Every type can be used as a parameter and many parameters can be provided.  

Now let's see a **non-static** Action with **Handler**:
```C#
// Engineer.cs

[ActionRequirement(AvailableActions.BuildStructureSimpleShelter_Handler_User_Paramless)]
private bool BuildStructureSimpleShelterRequirement (ref string res) {
	return IsAlive && this.Stats.Efficiency >= 25f;
}

[ActionProcedure(AvailableActions.BuildStructureSimpleShelter_Handler_User_Paramless, typeof(Engineer))]
/* Engineer is IActionHandler and becomes a Handler in this Action (because of typeof(Engineer)) */
private Structure BuildStructureSimpleShelterProcedure (ref string res) {
	return new Structure {
		(...)
	};
}
```
**Handler** (stated by non-static Action and `typeof(Engineer)`) is an instance that implements **IActionHandler**.

Every handler is able to perform specific Actions, returned in implemented `GetAvailableActions` collection of `AvailableActions` enum: 
```C#
// Engineer.cs
public override AvailableActions[] GetAvailableActions () {
    // return all available Actions for IActionHandler here
    return base.GetAvailableActions().Concat(new AvailableActions[] {
	AvailableActions.BuildStructureSimpleShelter_Handler_User_Paramless,
    }).ToArray();
}
```
## Calling Actions
### Before using Actions this method must be called:
```C#
ColonyActions.Initalize();
```
then

Static actions are called like this:
``` C#
ColonyActions.ExecuteAction<World>(AvailableActions.GenerateNewWorld_Static_User_Paramless, null);
// World is the return type of the Action. Use object if no return type provided.
```
Where Handler-based actions are called like this:
``` C#
ColonyActions.ExecuteAction<Engineer>(AvailableActions.BuildStructureSimpleShelter_Handler_User_Paramless, engineerInstance);
// Calls BuildStructureSimpleShelter Action on the given Engineer. Handler-based actions cannot have different return type, than the given Handler itself.
```
## Why would I use Actions?!
ColonyAction class can automatically detect which Actions are available to perform in given circumstances of the simulation.

To get all currently available Actions just use: 
* `ColonyActions.GetAvailableActions()` for all static and handler-based Actions
* `ColonyActions.GetAvailableActions(IAcitonHandler handler)` to get Actions for specific Handler.

ColonyActions uses **ActionRequirement** to determine if given Action is currently available. If Action is Handler based it checks if Handler exists and `IsActive` flag implemented from `IActionHandler`.