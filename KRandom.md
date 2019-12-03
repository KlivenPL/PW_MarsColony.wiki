# KRandom
If no randomness was introduced to the simulation it would be boring.

Here's where KRandom class kicks-in:
```C#
public static class KRandom {
    // only declarations are showed here, see KRandom.cs for more.
    public static void Seed (int seed);
    public static int Int (int min = int.MinValue, int max = int.MaxValue);
    public static float Float (float min = float.MinValue, float max = float.MaxValue);
    public static float Float01 ();
    public static bool Bool (int chancesPercent = 50);
    public static string Name ();
}
```
KRandom class helps with randomizing things. It returns random values of various objects.

You can also use `Seed(int seed)` method, to set seed of randomness. It can be used for saving *random* properies.