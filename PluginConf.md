# PluginConf

This file is used to customized some behaviour of the plugin at run time

`{
'CrcCheck':'On',
'RemoveDevice':'0',
'sendDelay':'1',
'storeDiscoveryFrames':'0',
'LQI':'0',
'ForceCreationDevice':'0',
'NetworkScan':'21600',
'logFORMAT':'0'
}`

| Field                | Default | Description |
| -----                | ------- | ----------- |
| CrcCheck             |   On    | Enable/Disable Checksum control when receiving message            |
| sendDelay            |   1     | #seconds of delay between each message send to Zigate. We recommend 1s and you can go to 2s when using a Wifi Zigate. We do not encourage to set it to 0            |
| storeDiscoveryFrames |   0     | Enable/Disable the storage of Discovery messages when pairing a new device. The result is store on the Zdatas directory of the plugin            |
| logFORMAT            |   0     | Enable/Disable a log formated of incoming message with Zigate Code, SQN, RSSI            |
| ForceCreationDevice | 0 | Allow to force creation of device even if there is already one in Domoticz. This could be usefull if you loose your DeviceList-xx.txt file |
| RemoveDevice        | 0        | if set to 1 it will remove device from Zigate in case of removal from Domoticz |
| NetworkScan         | 21600 | Do a Network scan every 6 hours ( 21600 seconds ), output will be find in the log . At startup it will do a Network scan 2 minutes after start|
| LQI       | 0 | Enable a Network Topology report after n seconds. if you put 1, it will start when the plugin start otherwise it will delay by the number of seconds you put |