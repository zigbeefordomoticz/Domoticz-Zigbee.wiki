# Dealing with un-certified device

If you have a device which is unknown in the [DeviceConf.txt](https://github.com/sasu-drooz/Domoticz-Zigate/wiki/DeviceConf), here are the steps to follow 

1. Enable frame discovery archiving
Purpose is to archive the discovery frames during the pairing process.
To do so, edit [PluginConf.txt](https://github.com/sasu-drooz/Domoticz-Zigate/wiki/PluginConf) and set 'storeDiscoveryFrames' to '1'
This will create a file at the end of the discovery process under `Zdatas` directory

1. `Enable Permit to Join` in the Hardware plugin menu
Pair your new device, the process will take a while, and will be completed when a file like  `DiscoveryDevice-f8c6.txt` will be created under `Zdatas` directory
