# Simulator
As the Mars Colony is a *simulation* it need a *simulator* to *simulate* it.

```C#
public class Simulator {
    internal Simulator () { }
    private static Simulator _current;
    internal AffectorsManager affectorsManager = new AffectorsManager();
    public static Simulator Current {
        get {
            (...)
        }
    }

    internal Action OnNextTurnStarted { get; private set; }
    internal Action OnFirstTurnStarted { get; private set; }

    internal void RegisterIOnNextTurnStartedReciever (Action action) {
        OnNextTurnStarted += action;
    }
    internal void RegisterIOnFirstTurnStartedReciever (Action action) {
        OnFirstTurnStarted += action;
    }
    public void NextTurn () {
        var currTurn = ColonyContext.Current.Turn;
        affectorsManager.GetTotalColonyStats(out ColonyStats baseStats, out ColonyStats deltaDayStats);
        currTurn.SetNextTurn(currTurn.DeltaDayColonyStats);
        OnNextTurnStarted?.Invoke();
        OnFirstTurnStarted?.Invoke();
        OnFirstTurnStarted = null;
    }
}
```
Simulator is responsible for calling Turn Events such as `OnNextTurnStarted` or `OnFirstTurnStarted`

It contains method `NextTurn()` that forces Stats to update and calls `OnNextTurnStarted` event.

The preferable way of calling NextTurn is by using an [Action](https://github.com/KlivenPL/PW_MarsColony/wiki/Actions):
```C#
ColonyActions.ExecuteAction<World>(AvailableActions.NextTurn_Static_User_Paramless, null);
```