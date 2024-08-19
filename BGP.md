# Boarder GateWay Protocol:
1. ## Over view:
BGP(Exterior Gateway Protocol) is "**Path Vector**" Routing protocol. It maintains seperate Routing table based on shortest AS Path and various other attributes. BGP Autonomous Systems are assigned an ASN, which is 16 bit number ranging from 1-65535. A specific subnet of this range, **64512-65535**, has been used for private(internal) use. It uses TCP for reliable packet transfer on **179 port**

2. ## When to Use:
* Multiple connections exists to the external AS's(such as internet) via different providers.
* Multiple connections exists to the external AS's(such as internet) through the same provider, however with a separate routing policy.
BGP's true benefit is in controlling how traffic enters to local AS, rather than how traffic exists



