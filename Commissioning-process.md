1. End Device send a Device Announcement by sending 0x004d
1. When the plugin receive Device Announcement, it will send a 0x0045 Active Endpoint request, this will give information on the number of EndPoints available on the End Device
1. End Device at reception of 0x0045 will send 0x8045 Active Endpoint request with the list of Endpoints
1. The Plugin will then 
   1. send 0x0043 for each EndPoint
   1. If at that stage the Model Name is unknown it will send a Read Attribute Request on cluster 0x0000
   1. If at that stage the Manufacturer is unknown it will send a 0x0042 to get a Node Descriptor
1. When the Plugin will receive 0x8043 in response to 0x0043 with the list of Clusters per EndPoint, all necessary informations are available to create the corresponding widgets in Domoticz. In addition we could also get the response to Read Attribute Request to get the Model Name.

