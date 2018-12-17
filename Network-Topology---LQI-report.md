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

