Logs a benchmark of each intercepted call, optionally taking a log level, message format and/or timing format. The timing format should be specified as according to [this documentation](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-string).

The message format string replaces the following:

`%timing%` with the timing in ms, formatted as specified by `timingFormat` (defaults to F2, a 2-digit float such as 101.34)

`%method%` with the full method signature of the calling method

`%args%` with a comma-delimited list of arguments passed to the method for the benchmarked run

```cs
var proxy = Proxii.Proxy<ILogBenchmarkTester, LogBenchmarkTester>()
                              .LogBenchmark(LogLevel.Trace, "running %method% with arguments (%args%) took %timing% milliseconds", "F4")
                              .Create();

// logs something like "running Do(Int32 i) with arguments (1000) took 12.3456 milliseconds"
proxy.Do(1000);
```