## Extensibility

Simulator itself does not have any rendering engine. It's bare code that calculates Colony stats over time in given circumstances. That said, as a programmer you can make it look however you only want to.

Code itself is written in such a way, to be as extensible, as possible with little effort to add new features.

Let's take a look at Colonizer class:
```C# 
public abstract class Colonizer : Registrator, IActionHandler, IColonyStatsAffector,
    IDestructable, IOnFirstTurnStartedRec {
    
    public ColonizerStats Stats { get; private set; }
    public ColonyStats BaseColonyStatsAffect { get; private set; }
    public ColonyStats DeltaDayColonyStatsAffect { get; private set; }
    public bool IsAlive => Stats.HP > 0;
    public Action Destroy => () => {
        Unregister();
        ColonyContext.Current.Colonizers.Remove(this);
    };

    protected Colonizer (string name, ColonizerStats stats,
    ColonyStats baseColonyStatsAffect, ColonyStats deltaDayColonyStatsAffect) {
        Name = name;
        Stats = stats;
        BaseColonyStatsAffect = baseColonyStatsAffect;
        DeltaDayColonyStatsAffect = deltaDayColonyStatsAffect;
    }

    public virtual bool IsActive => Stats.HP > 0 && Stats.Efficiency > 0;

    public virtual AvailableActions[] GetAvailableActions () {
        return new AvailableActions[]{

        };
    }
    public void OnFirstTurnStarted () {
        Register();
    }
}
```
As you can see it implements many interfaces and a base class `Registrator`. We will discuss them in the further sections.