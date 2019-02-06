# PluginConf

This file is used to customized some behaviour of the plugin at run time
If you are updating values in PluginConf, we strongly recommend you to make a copy of it in order to avoid any lost when doing an update of the plugin.

If you name the file PluginConf-xx.txt ( where xx is the HardwareId of the plugin zigate), the plugin will use that one instead of the generic PluginConf.txt .


`{
'allowStoreDiscoveryFrames':'0',
'logFORMAT':'0',
'logLQI':'0',
'allowRemoveZigateDevice':'0',
'allowForceCreationDomoDevice':'0',
'networkScan':'0',
'channel':'0'
}`

### Device Management
| Field                | Default | Description |
| -----                | ------- | ----------- |
| allowStoreDiscoveryFrames | 0 | If set to '1' it will store the Frames during the discovery messages |
| allowForceCreationDomoDevice | 0 | If set to '1' it will allow to create Domoticz widget even if there is one existing |
| forceConfigureReporting | 0 | If set to '1' it will force to re-set all configure reporting attributes |
| forceReadAttributes | 0 | If set to 1 it will force to reset all ReadAttributes | 
| resetMotiondelay | 30 | Number of seconds before a reset of the Motion widget status |
| vibrationAqarasensitivity | 'medium' | Sensitivity of Vibration aqara device ('high', 'medium', 'low') |

### Zigate Configuration
| Field                | Default | Description |
| -----                | ------- | ----------- |
| allowRemoveZigateDevice | 0 | if set to 1, when removing a device, it will also remove the pairing from Zigate |
| blueLedOff | 0 | If set to 1, the Zigate blue light will be disabled |
| channel | 0 | Channel list for the ZigBee Radio |
| TXpower | 0 | This function allows control for transmission and reception on a JN516x high-power module to be enabled or disabled. |
| Ping | 1 | Enable or Disable a ping feature, which ensure that the Zigate connectivity is always on. In case of failure , retry to connect |

### Plugin Directories
| Field                | Default | Description |
| -----                | ------- | ----------- |
| pluginData | pluginHome + './' | Absolute path to Data files ( DeviceList-xx.txt ... ) |
| pluginZData | pluginHome + './Zdatas/' | Absolute path to Zdatas files ( where Discovery report will be put) |
| pluginConfig | pluginHome + './' | Absolution path where Config files ( DeviceConf.txt ) will be find
| pluginWWW | pluginHome + '../../www/templates/' | Absolute path where Domoticz www/templates can be found |
| pluginReports| pluginWWW + 'zigate/reports/' | Absolute path where reports will be created |

### Groups Management
| Field                | Default | Description |
| -----                | ------- | ----------- |
| enablegroupmanagement | 0 | '1' enable Group Management functionality |
| discoverZigateGroups | 1 | '0' disable a discover of existing Groups by quering each device |
| enableConfigGroups | 1 | '0' disable a read of ZigateGroupsConfig-xx.txt for Creating/Updating/Removing groups |

## Reports
| Field                | Default | Description |
| -----                | ------- | ----------- |
| logLQI | 0 | Time when the report must be trigger. 0 means disabled |
| networkScan | 0 | Delay before doing a Scan for Interferences   |






