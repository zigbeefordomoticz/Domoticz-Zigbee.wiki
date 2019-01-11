## 1. Purpose
The purpose is to offer the possibility to use the Zigate group functionality.

## 2. Approach
The group will be managed through domoticz widgets (not in the group section, but in the switch).

## 3. General Approach
As we don't have any user interface to manage the group, the plugin will rely on 
1. any Remote Controller wih which the user has created group. Automatically the Plugin will retreive those groups and will create a widget in Domoticz
1. an ZigateGroupsConfig-xx.txt file in which the user will describe the groups to be created/managed by Zigate.

Through the Domoticz Widget the user will be able to manage ( On/Off, Set Level, Color Control) the set of devices attached to that group

## 3.1. Using a Remote Controller
1. Pair/Commission each single object to the Zigate (including the remote controller)
1. Pair the Remote Control with each Bulb you want to be part of such group
1. Start the plugin and make sure to enable the Group Management
   1. During the startup of the Plugin it will check each single main powered device (which have cluster 0x0004 ) and will request the list of group membership.
   1. With all groups discovered during the scan of each device, the plugin will if require create corresponding widget in Domoticz under the name of "`<hardware name> - Zigate Group <group id>`"

### Attention
During the first discovery, you might see quiet a number of group poping-up in Domoticz. These are groups which were created prior and which might relate to some Hub or other commands.
We suggest in order to start with a clean and managed situation to remove all of them. To do so
1. Remove the group as you would remove a widget in Domoticz Device List
1. wait a while ( around 1 or 2 minutes so the plugin get enough time to proceed
1. Restart the plugin. Some group might pop-up again, then redo the steps from (1) until you don't see any more groups.

## 3.2. Using  configuration file

You can manually configure your group through a configuration file `ZigateGroupsConfig-xx.txt` (where xx is the ID of your Hardware in Domoticz. If HardwareID is 7, then your configuration file will be `ZigateGroupsConfig-07.txt`

This is a text file with 1 line per group. Each field will be separated by a ','. Usually call csv

Column description
1. Group Id: this is a 4 digits hexa number ( from 0001 to ffff ) user define
1. Group Name: a series of ASCII characters to name the group. This name will be use for creating the widget into Domoticz.
1. Device ID List: this is a list of IEEE addresses separated by a ',' The user can find the IEEE in the Domoticz Device list under the column (Device ID)

### To create a group
1. define the group id
2. define a name for this group (you will get it as the widget name created in Domoticz)
3. List the IEEE (mac address) of each devices you want to get in this group

for example:

`0014,Shutters North,20918a0000038f6f,20918a0000038f6f,20918a0000038f6f`

In the above example, the plugin will be creating a group name _Shutters North_ which includes 3 devices

### To remove a group

You can either remove the group from Domoticz by removing the corresponding widget, or you can simply leave the group id with no other device listed

for example:

`0014`

In the above example, at the next start, the group Id _0014_ will be removed. This means that any object which belongs to group _0014_ will get their membership removed.

### To Update a group

You want to add or to remove a device from the group, you simply edit the ZigateGroupConfig-xx.txt file and then you add or remove the device you want to add or remove

for example:

I wanted to remove one shutter '20918a0000038f6f'

My initial setup was:

`0014,Shutters North,20918a0000038f6f,20918a0000038f6f, 

The update configuration will will be : 

`0014,Shutters North,20918a0000038f6f`


ZigateGroupsConfig-03.txt
`888d,Lampes Salon,90fd9ffffee77f7e, 90fd9ffffe1fb2c1`

`1001,Volets Sud,20918a0000038f6b,20918a0000038f6d,20918a0000038f6f`

`1002,Volets Nord,20918a0000038f65,20918a0000038f63,20918a0000038f69,20918a0000038f67`

`1003,Volets Chambres,20918a0000038f69,20918a0000038f6d, 20918a0000038f6f, 20918a0000038f67`

`1004,Volets Maison,20918a0000038f6b,20918a0000038f6d,20918a0000038f6f, 20918a0000038f65,20918a0000038f63,20918a0000038f69,20918a0000038f67`


### 3.3. How to enable it

1. Enable the functionality in the plugin
Edit the file PluginConf.txt and add in the middle the here after line:
`'enablegroupmanagement':'1',`


### 3.4 Warnings

* In the current implementation of the Zigate and its plugin, when Zigate is sending a command to an object or a list of objects, there is no guaranty that the object receives the command. 


## 4 Internals

Here after is an abstract on how the Group Management is handled by the plugin. 

### General Process

1. For each device in the Plugin database, 
   1. request its group membership
   1. Build a first list of Groups and device memberships
1. If a ZigateConfiguration file exist
   1. Check from the config file, which device must remove their group ownership
   1. Check from the config file, which device must add a group membership
1. If nothing to do ( no add/del group membership ) exist with Creation/Removal of Domoticz Devices
1. Remove the necessary group membership
1. Add the necessary group membership
1. Go back to start ( in order to cross-check that the membership are aligned with the Config file)


