- [LogBenchmark](#logbenchmark)
- [LogCalls](#logcalls)

### LogBenchmark
Logs a benchmark of each intercepted call, optionally taking a log level, message format and/or timing format. The timing format should be specified as according to [this documentation](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-string).

The message format string replaces the following:

`%timing%` with the timing in ms, formatted as specified by `timingFormat` (defaults to F2, a 2-digit float such as 101.34)

`%method%` with the full method signature of the calling method

`%args%` with a comma-delimited list of arguments passed to the method for the benchmarked run

```cs

```

### LogCalls
Logs all intercepted calls to the class' NLog logger. Optionally takes log level and message format as parameters.

Additionally there are several default log formats which can be used by passing a value of type `MethodCallDetailLevel` as a parameter.

When `MethodCallDetailLevel.MethodSignature` is passed, the message format `called method %method%` is used.

When `MethodCallDetailLevel.Args` is passed, the message format `called method %method% with arguments (%args%)` is used.

The message format string replaces the following:

`%method%` with the full method signature of the calling method

`%args%` with a comma-delimited list of arguments passed to the method for the benchmarked run

```cs
```