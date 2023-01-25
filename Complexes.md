A complex is a schema that contains a set of members and a constructor. 

It can be backed by different types:
- .NET regular class with properties, both defined or anonymous.
- `Dictionary<string, object>`, each key-pair value represents a member,
- `JsonObject` where each value node represents a member.
- Any custom type that can hold a set of member _name _-> _value_ pairs.

