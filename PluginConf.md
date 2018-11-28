# PluginConf

This file is used to customized some behaviour of the plugin at run time

`{
'sendDelay':'0',
'allowStoreDiscoveryFrames':'0',
'logFORMAT':'0',
'logLQI':'0',
'allowRemoveZigateDevice':'0',
'allowForceCreationDomoDevice':'0',
'networkScan':'0',
'channel':'0',
'zmode':'ZigBee',
'reTransmit':'1',
'zTimeOut':'2'
}`

| Field                | Default | Description |
| -----                | ------- | ----------- |
| sendDelay            |   0     | #seconds of delay between each message send to Zigate. |            |
| allowStoreDiscoveryFrames | 0  | If set to 1, all frames will be stored in a file under Zdata during the pairing process. Helpfull when working on a new device unknown by the plugin |
| logFORMAT | 0 | If set to 1, will print in the log a structured information with SQN, RSSI, Message ..|
| logLQI | 0 | enable Network Topology report. number of seconds when you wnat to start building the report | 
| allowRemoveZigateDevice | 0 | If set to 1 , when deleting a Domoticz device it will also remove the device from the Zigate |
| networkScan | 0 | enable a network scan to report the interference level per channels. Number of seconds on which you want to have the scan operated. |
| channel | 0 | Channel(s) you want to have your ZigBee network defined. 0 means all channels, you can either have one channel, or a list of channels (coma separated) |
| zmode | ZigBee | Define the way to communicate with Zigate. Zigbee stands for sending command, wiating for Status and then waiting for Data before sending a new command. You can have 'Agressive', in that case we don't wait for Data before sending the next command. |
| reTransmit | 1 | If the expected data are not received after zTimeOut then we will re send the command |
| zTimeOut | 2 | Time delay (in seconds) given for waiting a Status or Data after sending a command |
| forceConfigureReporting | 0 | Allow to re-init the Configure Reporting of all known devices |