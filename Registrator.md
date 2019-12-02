# Registrator
### Registrator class is a component that **registers** (and unregisters) specified objects in indicated Collections.

Take a look at `Register()` method:
```C#
public abstract class Registrator : IIdentifiable {
        (...)
        protected void Register () {
            Id = instanceCounter++;
            if (this is Colonizer) {
                ColonyContext.Current.Colonizers.Add((Colonizer)this);
            }
            if (this is IActionHandler) {
                ColonyActions.ColonyActions.RegisterHandler((IActionHandler)this);
            }
            if (this is IColonyStatsAffector) {
                Simulator.Current?.affectorsManager.RegisterColonyStatsAffector((IColonyStatsAffector)this);
            }
        }
        (...)
}
````
In that method Registrator recognizes inherited object's implemented interfaces and registers it in given Collection. 

Later this collection may be used to automatically check for Stats changes etc. 

In most cases `Register()` method is called in `OnFirstTurnStarted` event, triggered on every instance implementing `IOnFirstTurnStartedRec`.  
Registrator automatically subscribes to `OnFirstTurnStarted` in its **constructor**:
```C#
internal Registrator () {
    if (this is IOnFirstTurnStartedRec) {
        Simulator.Current.OnFirstTurnStarted += ((IOnFirstTurnStartedRec)this).OnFirstTurnStarted;
    }
}
```
Reverse process is called in the **finalizer**:

```C#
~Registrator () {
     Unregister();
}
```
As well as `OnDestroy()` events (implemented from `IDestructable`).