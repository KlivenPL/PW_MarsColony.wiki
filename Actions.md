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
* **Action Requirement** checks if given action can be executed (in *business* and *technical* terms). **It is not required** for the Action to work. If not provided, **it "returns" true by default**.
* **Action Procedure** is an Action itself.  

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
private Structure BuildStructureSimpleShelterProcedure (ref string res) {
	return new Structure {[ActionRequirement(AvailableActions.BuildStructureSimpleShelter_Handler_User_Paramless)]
private bool BuildStructureSimpleShelterRequirement (ref string res) {
	return IsAlive && this.Stats.Efficiency >= 25f;
}

[ActionProcedure(AvailableActions.BuildStructureSimpleShelter_Handler_User_Paramless, typeof(Engineer))]
private Structure BuildStructureSimpleShelterProcedure (ref string res) {
	return new Structure {
		Name = "SimpleShelter",
		BaseColonizerStatsAffect = new Business.Colonizers.ColonizerStats(0, 0, 0, 0, 10f),
		DeltaDayColonizerStatsAffect = default,
		BaseColonyStatsAffect = new Business.Stats.ColonyStats(0, 0, 1, 0),
		DeltaDayColonyStatsAffect = default,
		Stats = new StructureStats(50, 100)
	};
}
		Name = "SimpleShelter",
		BaseColonizerStatsAffect = new Business.Colonizers.ColonizerStats(0, 0, 0, 0, 10f),
		DeltaDayColonizerStatsAffect = default,
		BaseColonyStatsAffect = new Business.Stats.ColonyStats(0, 0, 1, 0),
		DeltaDayColonyStatsAffect = default,
		Stats = new StructureStats(50, 100)
	};
}
```