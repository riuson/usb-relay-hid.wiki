# Getting module from list
```csharp
RelaysEnumerator en = new RelaysEnumerator();
IEnumerable<RelayInfo> relaysInfo = en.CollectDevices();

string id = "BRDID";
RelayInfo relayInfo = relaysInfo.FirstOrDefault(x => x.Id == id);

if (relayInfo != null) {
    Relay relay = new Relay(relayInfo);

    if (relay != null) {
        ...
    }
}
```
or
```csharp
RelaysEnumerator en = new RelaysEnumerator();
IEnumerable<RelayInfo> relaysInfo = en.CollectDevices();

string id = "BRDID";
Relay relayInfo = relaysInfo
    .Where(x => x.Id = id)
    .Select(x => new Relay(x))
    .FirstOrDefault();

if (relay != null) {
    ...
}
```
