## Installation

Python version 3.5 or higher required &amp; Domoticz version 3.87xx or greater.
For more information on Python requirements we advice you to go to the [Domoticz Python page](https://www.domoticz.com/wiki/Using_Python_plugins).

To install:

* Go in your Domoticz directory using a command line and open the plugins directory.
* Usally you should be under <code>domoticz/plugin</code>
* Run: <code>git clone https://github.com/sasu-drooz/Domoticz-Zigate.git</code>
* It will create a folder 'Domoticz-Zigate'
* Restart Domoticz.

In the web UI, navigate to the Hardware page. In the hardware dropdown there will be an entry called &quot;Zigate plugin&quot;.

## Update
The plugin is regularly updated. For bug fixing or enhacement. In order to keep the plugin up to date

* Go in your Domoticz directory using a command line and open the plugins directory then the Domoticz-Zigate-Plugin directory.
* Run: <code>git pull</code>
* Restart Domoticz.

## Protect your data
You have some critical files under the Domoticz-Zigate folder. In case of crash, you might want to have backup to restore. Here after are the files to backup

    DeviceList-xx.txt
    PluginConf.txt
    The Domoticz Database domoticz.db (check to Domoticz)

## Plugin branches

The plugin is under constant development in order to bug fix and add new features as well as taking into account new devices.

The code is available under different branches

* 'stable' this is the stable branch, you can 
* 'beta' if existing is the branch where new features are put for maturation and larger tests. You can eventually use it on a production system, but you must be aware of what you are doing.
* 'devel' this is where the new features are developped. This branch is highly un-stable and shouldn't be used in a production like environment (except if you know what you are doing)