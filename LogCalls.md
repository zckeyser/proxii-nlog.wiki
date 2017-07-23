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