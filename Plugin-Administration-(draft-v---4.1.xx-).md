The plugin is providing 3 widgets for administration purposes. Those Widgets are created by the plugin itself at startup phase

## 1.1 Status Widget
In domoticz you will find a Widget name 'Zigate Status xx' where 'xx is the HardwareID of the plugin
This status widget will give you information on the current state of the plugin. You can even see in the Log of the widget what have been the different states in the past 
1. Off
The plugin set the status to Off when it is going Off

1. Startup
The plugin set the status to Startup, when starting up

1. Ready
This is a normal state, where the plug-in is ready to handle messages and commands

1. Enrolment
The plugin switch to this mode, when an object is currently in pairing/enrolment process.

1. Busy
The plugin switch to this mode, when the number of commands to Zigate is exceeding a certain threshold. In that state, you can experiment delays.

## 1.2 Text Widget
to be implemented

## 1.3 Admin Widget
to be implemented