# Simulator
As the Mars Colony is a *simulation* it need a *simulator* to *simulate* it.

```C#
public class Simulator {
(...)
	internal Simulator () { }
	internal AffectorsManager affectorsManager = new AffectorsManager();

	internal Action OnNextTurnStarted { get; set; }
	internal Action OnFirstTurnStarted { get; set; }

	public void NextTurn () {
		var currTurn = ColonyContext.Current.Turn;
		affectorsManager.GetTotalColonyStats(out ColonyStats baseStats, out ColonyStats deltaDayStats);
		currTurn.PrevDeltaDayColonyStats = currTurn.DeltaDayColonyStats;
		currTurn.Day++;
		OnNextTurnStarted?.Invoke();
		OnFirstTurnStarted?.Invoke();
		OnFirstTurnStarted = null;
	}
}
```
Simulator is responsible for calling Turn Events such as `OnNextTurnStarted` or `OnFirstTurnStarted`

It contains method `NextTurn()` that forces Stats to update and calls `OnNextTurnStarted' event.

The preferable way of calling NextTurn is by using an [Action](https://github.com/KlivenPL/PW_MarsColony/wiki/Actions):
```C#
ColonyActions.ExecuteAction<World>(AvailableActions.NextTurn_Static_User_Paramless, null);
```