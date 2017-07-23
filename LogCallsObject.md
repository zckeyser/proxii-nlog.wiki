# LogCallsObject (coming in version 1.1)

Logs a JSON object, either in one of several premade formats or via a function that returns a serializable object, given information about the call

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