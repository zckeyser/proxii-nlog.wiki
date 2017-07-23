- [LogBenchmark](#logbenchmark)
- [LogBenchmarkObject](#logbenchmarkobject)
- [LogCalls](#logcalls)
- [LogCallsObject](#logcallsobject)

### LogBenchmark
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

### LogCalls
Logs all intercepted calls to the class' NLog logger. Optionally takes log level and message format as parameters.

Additionally there are several default log formats which can be used by passing a value of type `MethodCallDetailLevel` as a parameter.

When `MethodCallDetailLevel.MethodSignature` is passed, the message format `called method %method%` is used.

When `MethodCallDetailLevel.Args` is passed, the message format `called method %method% with arguments (%args%)` is used.

The message format string replaces the following:

`%method%` with the full method signature of the calling method

`%args%` with a comma-delimited list of arguments passed to the method for the benchmarked run

```cs
var proxy = Proxii.Proxy<IFoo, Foo>()
                              .LogCalls(LogLevel.Trace, "this formatted message was called when intercepting %method% with arguments(%args%)")
                              .Create();

proxy.Do("foo", 10); // logs "this formatted message was called when intercepting Do(String s, Int32 i) with arguments (foo, 10)"
```

# LogCallsObject (coming in version 1.1)

Logs a JSON object, either in one of several premade formats or via a function that returns a serializable 

*Warning: this function can cause performance penalties when used in high detail mode due to the slowness of reflection, so it's advised to use not use high detail logging in production*

The formats are:

`LogDetailLevel.Low`:

```js
{
    // ISO 8601 date-time string (https://en.wikipedia.org/wiki/ISO_8601)
    timestamp: string
    class: string,
    methodName: string
}
```

`LogDetailLevel.Medium`:

```js
{
    // ISO 8601 date-time string (https://en.wikipedia.org/wiki/ISO_8601)
    timestamp: string
    class: string,
    methodName: string,
    methodSignature: string,
    // comma delimited argument list
    arguments: string
}
```

`LogDetailLevel.High`:

```js
{
    // ISO 8601 date-time string (https://en.wikipedia.org/wiki/ISO_8601)
    timestamp: string
    class: string,
    methodName: string,
    methodSignature: string,
    // comma delimited argument list
    arguments: string,
    // the object being proxied, serialized
    callingObject: object
}
```