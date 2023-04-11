Unlike JavaScript, C# does not have an `undefined` value, so that, when deserializing, the values that are not present in source Json are set to default().

**That could be a problem if default is a valid value for the business logic!**

Clr .NET primitives, such as `boolean`, `int`, etc. can be turned to `Nullable<>`, so, for example if `int x = 0` (zero) is a valid value, then `int? x = null` can be safely used as `undefined`
