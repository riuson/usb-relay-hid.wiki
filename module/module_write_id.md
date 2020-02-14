# Writing unique ID to the relay module

ID is a string with max length of 5 characters.

```csharp
Relay relay = ...

string id = "NewId";
relay.WriteId(id);
```
