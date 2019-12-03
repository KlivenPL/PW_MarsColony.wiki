# KLogger
KLogger (not *Key*Logger) is a class, that contains an instance of `ConsoleLogger` that implements interface `ILogger`:
```C#
// KLogger.cs
public static class KLogger {
    public static ILogger Log { get; } = new ConsoleLogger();
    public static bool LogQuietMessages { get; set; }
    public static bool LogWhisperMessages { get; set; }
}

// ILogger.cs
public interface ILogger {
    bool LogQuietMessages { get; }
    bool LogWhisperMessages { get; }
    void Message (string message);
    void Quiet (string message);
    void Whisper (string message);
    void Error (string message);
}
```
which logs the messages and errrors to the Console.

You can turn on and off QuietMessages and WhisperMessages logging.

You can create your own *N*Logger by creating a class that implements `ILogger` and, for example, print output to the file.
