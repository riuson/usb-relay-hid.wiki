# Writing channel's state

```csharp
Relay relay = ...

bool state = true;
relay.WriteChannels(state);
```
This operaion will set states of all existing channels on relay module.
