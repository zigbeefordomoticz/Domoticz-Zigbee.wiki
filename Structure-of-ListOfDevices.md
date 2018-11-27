ListOfDevices is an internal plugin structure which is managing the all plugin database. This object is store in the DeviceList-xx.txt at different period of time:

1. When a new Domoticz Device is created
1. When stoping the plugin
1. Every 15'

Data Structure

| Field Name | Description |
| ---------- | ----------- |
| Ep | list of End Points, and for each of them list of clusters |
| NbEp | Number of End points |
| Type |
| Model | Model name |
| MacCapa | Device capabilities as per ZigBee definition |
| IEEE | IEEE address |
| ProfileID | profileID as per ZigBee definition |
| ZDeviceID | DeviceID as per ZigBee definition |
| Manufacturer | Manufacturer code |
| DeviceType | FFD ( Full Functional Device ) , RFD ( Reduced Functional Device) |
| LogicalType | Router, Controller, End Device |
| PowerSource | Main, Battery |
| ReceiveOnIdle | On (able to receive command when Idle), Off ( cannot receive command on Idle) |
| App Version | Application version |
| Stack Version | Zigbee stack version |
| HW Version | Hardware version |
| Status | inDB (in Domoticz DB), UNKNOWN (unidentified device) |
| Battery | battery % |
| RSSI | Link quality |
| SQN | Sequence Number |
| ClusterType | Domoticz device Id and Cluster Type |
| RIA | Used during the pairing process |
| Version | plugin data structure version |
| Stamp | timestamp of the last message received |
| ColorInfos | Color info reported by the device (if applicable) |
| NO cfg rprtng | list of clusters not able to be managed via Configure Reportin |
