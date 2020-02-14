# Reading state of all channels

```csharp
Relay relay = ...

int status = relay.ReadStatus();
```

The lower 8 bits reflect the status of the corresponding channels.
For example, how to get state of channels #1 & #8:
```csharp
int status = this.ReadStatus();
int channel = 1;
bool state1 = (status & (1 << (channel - 1))) != 0;
channel = 8;
bool state8 = (status & (1 << (channel - 1))) != 0;
```