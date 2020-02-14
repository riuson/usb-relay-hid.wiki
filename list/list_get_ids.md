# Getting array of Id's
```csharp
RelaysEnumerator en = new RelaysEnumerator();
IEnumerable<RelayInfo> relaysInfo = en.CollectDevices();

string[] ids = relaysInfo.Select(x => x.Id).ToArray();
```
