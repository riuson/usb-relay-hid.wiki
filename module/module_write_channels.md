# Writing channel's state

```csharp
Relay relay = ...

int channel = 1;
bool state = true;
relay.WriteChannels(state);
```
This operaion will set states of all existing channels on relay module.
