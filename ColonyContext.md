# Context 
In the beginning, we have to be in some Context to start simulation.

So there it is:
```C#
public class ColonyContext {
    private static ColonyContext _current = null;
    public static ColonyContext Current {
        get {
            (...)
        }
    }
    private ColonyContext () { }
    internal Action OnUnload { get; private set; }
    internal void RegisterOnUnloadReciever (Action action) {
        OnUnload += action;
    }

    public Turn Turn { get; private set; }
    private World.World _world = null;
    public World.World World {
        (...)
    }
    public List<Colonizer> Colonizers { get; private set; } = new List<Colonizer>();
    public static bool IsInitalized {
        get {
            return _current != null;
        }
    }

    public static void Load (FileInfo file) {
        (...)
    }

    public static void Create (World.World world = null) {
        (...)
    }

    public void Unload () {
        (...)
    }
}
```

**ColonyContext** provides Context to whole Mars Colony Engine.  
### Without it, nothing will work properly.

That's why it is **very important** to call one of two available methods to set up our context:
* `Create()` - that creates new Context for out simulation
* `Load(FileInfo file)` - that loads the Context from Json file.

There is also `Save(FileInfo file)` method available to save our Context to file.