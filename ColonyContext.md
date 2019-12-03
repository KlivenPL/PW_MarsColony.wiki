# Context 
In the beginning, we have to be in some Context to start simulation.

So there it is:
```C#
public class ColonyContext {
	(...)
	internal Action OnUnload { get; set; }

	public Turn Turn { get; internal set; }
	public World.World World { get; internal set; } = null;
	public List<Colonizer> Colonizers { get; internal set; } = new List<Colonizer>();
	public static bool IsInitalized {
		get {
			(...)
		}
	}

	public static void Load (FileInfo file) {
		(...)
	}

	public static void Create () {
		(...)
		KLogger.Log.Quiet("ColonyContext created successfully.");
	}

        public void Save (FileInfo file){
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