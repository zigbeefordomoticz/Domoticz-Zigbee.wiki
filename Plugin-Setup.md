# Plugin Setup

## First time installation
To install the plugin on your Domoticz environment, follow the following steps

1. Go to the Domoticz plugin folder
`cd ../domoticz/plugin`

1. Download the Zigate plugin
`git clone https://github.com/sasu-drooz/Domoticz-Zigate.git`

1. Select if you want to stay on the default branch, or move to the beta branch
git checkout <beta-x.y>

## How to keep your plugin up to date

`cd ../domoticz/plugin/Domoticz-Zigate`
`git pull`

## Protect your data

You have some critical files under the Domoticz-Zigate folder. In case of crash, you might want to have backup to restore. Here after are the files to backup

1. DeviceList-xx.txt
1. PluginConf.txt
1. The Domoticz Database domoticz.db (check to Domoticz)

