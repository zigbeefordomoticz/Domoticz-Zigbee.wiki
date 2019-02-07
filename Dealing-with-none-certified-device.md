# Dealing with none-certified device

If you have a device which is unknown in the [DeviceConf.txt](https://github.com/sasu-drooz/Domoticz-Zigate/wiki/DeviceConf), here are the steps to follow 

1. Enable frame discovery archiving
Purpose is to archive the discovery frames during the pairing process.
To do so, edit [PluginConf.txt](https://github.com/sasu-drooz/Domoticz-Zigate/wiki/PluginConf) and set 'allowStoreDiscoveryFrames' to '1'. ATTENTION: do not leave it to 1 after the test, as it will force the system and the DeviceConf.txt (where you have pre-configured devices) will never be look at.
This will create a json file at the end of the discovery process under `Zdatas` directory

1. `Enable Permit to Join` in the Hardware plugin menu
Pair your new device, the process will take a while, and will be completed when a file like  `DiscoveryDevice-f8c6.txt` will be created under `Zdatas` directory

Here after are the informations you can find : 

bec0 : {'004d': 'bec000158d00024d873d8e', '8043': '0800bec00e64010401070201000f02000f0004', '8045': '0400bec00401020364', 'Ep': {'01': {'0000': {}, '0006': '00', '000c': {}, 'Type': 'Plug', '0004': {}, '0003': {}, '0010': {}, '0005': {}, '000a': {}, '0001': {}, '0002': {}}, '02': {'000c': {}, 'Type': 'Power/Meter', '0200': {}}, '03': {'000c': {}}, '64': {'000f': {}, '0200': {}}}, 'MacCapa': '8e', 'IEEE': '00158d00024d873d', 'ProfileID': '0104', 'ZDeviceID': '0107', 'Model': 'lumi.plug', 'Manufacturer': '115f', '8042': '0300bec0115f006400640000008e7f4001', 'DeviceType': 'FFD', 'LogicalType': 'Router', 'PowerSource': 'Main', 'ReceiveOnIdle': 'On', 'NbEP': '04'}

| Field | Description |
| ----- | ----------- |
| 004d  | Frame received with the 0x004d code |
| 8045  | Frame received with the 0x8045 code |
| 8042  | Frame received with the 0x8041 code |
| 8043 xx | Frame received with the 0X8053 for Ep |
| ProfileID | |
| ZDeviceID | |
| Model | |
| Manufacturer | |
| DeviceType   | |
| LogicalType  | Controler / Router / End device |
| PowerSource  | Main / Battery |
| ReceiveOnIdle | Ether accept or not receiving messages when idle |



