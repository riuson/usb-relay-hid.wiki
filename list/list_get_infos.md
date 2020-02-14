# Getting a list of relay modules connected to a PC
```csharp
RelaysEnumerator en = new RelaysEnumerator();
IEnumerable<RelayInfo> relaysInfo = en.CollectDevices();
```
This is a collection of information (see [RelayInfo](https://github.com/riuson/usb-relay-hid/blob/master/UsbRelayNet/RelayLib/RelayInfo.cs)) about all found modules.
