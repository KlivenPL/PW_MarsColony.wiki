# Stats and Stats Affectors

Sometimes we want out Stats to be affected by many objects in simulation. We can easily achieve that using Stats and Stats Affectors system built-in the Mars Colony Engine.

First let's see ColonyStats:
```C#
public struct ColonyStats : IStats {
    public float Oxygen { get; private set; }
    public int Population { get; private set; }
    public int PopulationLimit { get; private set; }
    public int Food { get; private set; }

    public ColonyStats (float oxygen, int population, int populationLimit, int food) {
        Oxygen = oxygen;
        Population = population;
        PopulationLimit = populationLimit;
        Food = food;
    }

    public IStats Add (IStats other) {
        (...)
    }
    public static ColonyStats operator + (ColonyStats a, ColonyStats b) {
        var add = a.Add(b);
        return (ColonyStats)add;
    }
}
```
ColonyStats implement IStats, so they must have Add method.

**Also every IStats should be a `struct` to work properly.**

Now let's see the Structure class:

```C#
public class Structure : Registrator, IDestructable, IColonizerStatsAffector, IColonyStatsAffector, IOnFirstTurnStartedRec {
    public bool IsAlive => Stats.HP > 0;
    public Action Destroy => () => {
        Unregister();
    };
    public StructureStats Stats { get; private set; }
    public ColonizerStats BaseColonizerStatsAffect { get; private set; }
    public ColonizerStats DeltaDayColonizerStatsAffect { get; private set; }
    public ColonyStats BaseColonyStatsAffect { get; private set; }
    public ColonyStats DeltaDayColonyStatsAffect { get; private set; }

    internal Structure (string name, StructureStats stats, ColonyStats baseColonyStatsAffect,
    ColonyStats deltaDayColonyStatsAffect, ColonizerStats baseColonizerStatsAffect, ColonizerStats deltaDayColonizerStatsAffect) {
        Name = name;
        Stats = stats;
        BaseColonyStatsAffect = baseColonyStatsAffect;
        DeltaDayColonyStatsAffect = deltaDayColonyStatsAffect;
        BaseColonizerStatsAffect = baseColonizerStatsAffect;
        DeltaDayColonizerStatsAffect = deltaDayColonizerStatsAffect;
    }

    public void OnFirstTurnStarted () {
        Register();
    }
}
```
Class `Structure` implements IColonizerStatsAffector and IColonyStatsAffector, so every Structure (registered by [Registrator](https://github.com/KlivenPL/PW_MarsColony/wiki/Registrator)) can have affect on Colonizer and Colony Stats.

It is enough to modify `Base(...)StatsAffect` and `DeltaDay(...)StatsAffect` and so on every *Next Turn*, Base and DayDelta (Daily) Stats of Base and Colonizers will be affected.

For example this Engineer:
```C#
var spawnedColonizer = new Engineer(
    baseColonyStatsAffect: new Business.Stats.ColonyStats(0, 1, 0, 0),
    deltaDayColonyStatsAffect: new Business.Stats.ColonyStats(-1, 0, 0, (int)(-2000 * KRandom.Float(0.8f, 1.2f))),
    (...)
);
```
increases Base Colony's population by 1, and then on Every Turn decreases the Colony's Oxygen by 1 and Colony's Food by +- 2000 (kcal).

### How "automagic" Stats addition is happening?
Look at this piece of code:
```C#
// AffectorsManager.cs
internal ColonyStats GetTotalColonyStats (out ColonyStats baseAffect, out ColonyStats deltaDayAffect) {
    baseAffect = new ColonyStats();
    deltaDayAffect = new ColonyStats();

    foreach (var affector in colonyStatsAffectors) {
        baseAffect = (ColonyStats)baseAffect.Add(affector.BaseColonyStatsAffect);
        deltaDayAffect = (ColonyStats)deltaDayAffect.Add(affector.DeltaDayColonyStatsAffect);

    }
    return (ColonyStats)baseAffect.Add(deltaDayAffect);
}
```
`GetTotalColonyStats()` iterates through all ColonyAffectors and sums up all the affects.

Each Affector is registered automatically by the [Registrator](https://github.com/KlivenPL/PW_MarsColony/wiki/Registrator).

You can create your own StatsAffectors and Stats too. Just look up this and other already existing exmaples in code.
