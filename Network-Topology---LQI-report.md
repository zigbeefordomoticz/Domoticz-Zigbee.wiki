The plugin allow to generate a Network Topology report based on the LQI ( Detected signal strength ). 
It is important to know that the Packet filtering implemented is using the LQI value 

| LQI range | Cost |
| ---------| -----|
| >= 51 | 1 |
| 46 - 50 | 2 |
| 41 - 45 | 3 |
| 39 - 40 | 4 |
| 36 - 38 | 5 |

Source: https://www.nxp.com/docs/en/user-guide/JN-UG-3113.pdf

A cost of 5 is used as the packet filtering threshold, which means that above that level packets might be discarded

## 1. Enable the report

## 2. Example of report

The report will take a certain time based on the size of the network ( number of devices and especially number of routers). The output will be put in the domoticz log in the here after format.
A raw format is also provided and is analysed via the Web UI.


**(Zigate) LQI Results:**

`(Zigate)  Node 0000 child 27a3 relation   Child type  End Device deepth  1 linkQty  86 Rx-Idl Rx-Off`

`(Zigate)  Node 0000 child 9b5f relation   Child type  End Device deepth  1 linkQty 119 Rx-Idl Rx-Off`

`(Zigate)  Node 0000 child 0000 relation  Parent type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`

`(Zigate)  Node 0000 child 1d81 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`

`(Zigate)  Node 0000 child 1df8 relation    None type      Router deepth 15 linkQty 255 Rx-Idl  Rx-On`

`(Zigate)  Node a6e8 child 0000 relation  Parent type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node a6e8 child 1a19 relation    None type      Router deepth 15 linkQty 255 Rx-Idl  Rx-On`
`(Zigate)  Node a6e8 child 1d81 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node b218 child 0000 relation  Parent type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node b218 child 1a19 relation    None type      Router deepth 15 linkQty 253 Rx-Idl  Rx-On`
`(Zigate)  Node b218 child 1d81 relation    None type      Router deepth 15 linkQty 255 Rx-Idl  Rx-On`
`(Zigate)  Node 1d81 child 0000 relation    None type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 1d81 child 1a19 relation    None type      Router deepth 15 linkQty  46 Rx-Idl  Rx-On`
`(Zigate)  Node 1d81 child 1df8 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 1d81 child 27a3 relation   Child type  End Device deepth  1 linkQty  86 Rx-Idl Rx-Off`
`(Zigate)  Node 1d81 child 9b5f relation   Child type  End Device deepth  1 linkQty 119 Rx-Idl Rx-Off`
`(Zigate)  Node 1a19 child 0000 relation    None type Coordinator deepth  0 linkQty 249 Rx-Idl  Rx-On`
`(Zigate)  Node 1a19 child 1d81 relation    None type      Router deepth 15 linkQty  76 Rx-Idl  Rx-On`
`(Zigate)  Node 1a19 child 1df8 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 2657 child 0000 relation  Parent type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 2657 child 1a19 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 2657 child 1d81 relation    None type      Router deepth 15 linkQty 152 Rx-Idl  Rx-On`
`(Zigate)  Node e86c child 0000 relation  Parent type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node e86c child 1d81 relation    None type      Router deepth 15 linkQty 252 Rx-Idl  Rx-On`
`(Zigate)  Node e86c child 1df8 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 550f child 0000 relation    None type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 550f child 1d81 relation  Parent type      Router deepth 15 linkQty 255 Rx-Idl  Rx-On`
`(Zigate)  Node 550f child 1df8 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 9ae9 child e86c relation Sibling type      Router deepth  2 linkQty  63 Rx-Idl  Rx-On`
`(Zigate)  Node 9ae9 child b218 relation Sibling type      Router deepth  2 linkQty 156 Rx-Idl  Rx-On`
`(Zigate)  Node ee05 child 0000 relation Sibling type Coordinator deepth  0 linkQty 216 Rx-Idl  Rx-On`
`(Zigate)  Node ee05 child 1a19 relation Sibling type      Router deepth 15 linkQty  42 Rx-Idl  Rx-On`
`(Zigate)  Node ee05 child 1d81 relation Sibling type      Router deepth 15 linkQty  89 Rx-Idl  Rx-On`
`(Zigate)  Node 0c1f child 0000 relation Sibling type Coordinator deepth  0 linkQty 255 Rx-Idl  Rx-On`
`(Zigate)  Node 0c1f child 1a19 relation Sibling type      Router deepth 15 linkQty  46 Rx-Idl  Rx-On`
`(Zigate)  Node 0c1f child 1d81 relation Sibling type      Router deepth 15 linkQty  52 Rx-Idl  Rx-On`
`(Zigate)  Node 8bf6 child 27a3 relation   Child type  End Device deepth  1 linkQty  86 Rx-Idl Rx-Off`
`(Zigate)  Node 8bf6 child 9b5f relation   Child type  End Device deepth  1 linkQty 119 Rx-Idl Rx-Off`
`(Zigate)  Node 1df8 child 0000 relation    None type Coordinator deepth  0 linkQty 249 Rx-Idl  Rx-On`
`(Zigate)  Node 1df8 child 1d81 relation    None type      Router deepth 15 linkQty  76 Rx-Idl  Rx-On`
`(Zigate)  Node 1df8 child 1df8 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 1df8 child 1a19 relation Sibling type      Router deepth 15 linkQty  46 Rx-Idl  Rx-On`
`(Zigate)  Node 06f8 child 0000 relation    None type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 06f8 child 1df8 relation    None type      Router deepth 15 linkQty 252 Rx-Idl  Rx-On`
`(Zigate)  Node 06f8 child 2657 relation    None type      Router deepth 15 linkQty  58 Rx-Idl  Rx-On`
`(Zigate)  Node 27a3 child 27a3 relation   Child type  End Device deepth  1 linkQty  86 Rx-Idl Rx-Off`
`(Zigate)  Node 27a3 child 9b5f relation   Child type  End Device deepth  1 linkQty 119 Rx-Idl Rx-Off`
`(Zigate)  Node 9b5f child 0000 relation    None type Coordinator deepth  0 linkQty 249 Rx-Idl  Rx-On`
`(Zigate)  Node 9b5f child 1d81 relation    None type      Router deepth 15 linkQty  76 Rx-Idl  Rx-On`
`(Zigate)  Node 9b5f child 1df8 relation    None type      Router deepth 15 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 2c7f child 0000 relation    None type Coordinator deepth  0 linkQty 254 Rx-Idl  Rx-On`
`(Zigate)  Node 2c7f child 1df8 relation    None type      Router deepth 15 linkQty 252 Rx-Idl  Rx-On`
`(Zigate)  Node 2c7f child 2657 relation    None type      Router deepth 15 linkQty  57 Rx-Idl  Rx-On`
