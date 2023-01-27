A complex is a type that contains a set of members and a constructor. It is usually a .NET class but it extends to any other structure that can represent a set of member->value pairs (i.e.: members, properties), such as:

- Anonymous classes, are handled just as regular ones.
- `Dictionary<string, object>`, each key-pair value represents a member,
- `JsonObject` where each value node represents a member.
- Any other custom type that can hold a set of member _name _-> _value_ pairs.

