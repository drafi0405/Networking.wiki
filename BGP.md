# Boarder GateWay Protocol:
1. ## Over view:
BGP(Exterior Gateway Protocol) is "**Path Vector**" Routing protocol. It maintains seperate Routing table based on shortest AS Path and various other attributes. BGP Autonomous Systems are assigned an ASN, which is 16 bit number ranging from 1-65535. A specific subnet of this range, **64512-65535**, has been used for private(internal) use. It uses TCP for reliable packet transfer on **179 port**

2. ## When to Use:
* Multiple connections exists to the external AS's(such as internet) via different providers.
* Multiple connections exists to the external AS's(such as internet) through the same provider, however with a separate routing policy.
BGP's true benefit is in controlling how traffic enters to local AS, rather than how traffic exists

3. ## BGP peering:
BGP must form either iBGP(with in AS) or eBGP(across ASs) neighbourship with its peers, once done each router will share its full routing table, after words only change in routing table get forwarded to peers.
By default, BGP assumes that eBGP peers are a maximum of one hop away. This restriction can be bypassed using ebgp-multihop option in neighbour commands.
Administrative Distance for the routes learned for **iBGP is 20** and for **eBGP is 200**

4. ## BGP Peers Messages:
BGP forms its peer relationships through a series of messages. First, an **OPEN** message is sent between peers to initiate the session. The OPEN message contains several parameters:
* BGP Version – must be the same between BGP peers
* Local AS Number
* BGP Router ID
**KEEPALIVE** messages are sent periodically (**every 60 seconds by default**) to ensure that the remote peer is still available. If a router does not receive a KEEPALIVE from a peer for a Hold-time period (**by default, 180 seconds**),the router declares that peer dead.
**UPDATE** messages are used to exchange routes between peers.Finally, **NOTIFICATION** messages are sent when there is a fatal error condition. If a NOTIFICATION message is sent, the BGP peer session is torn down and reset.

As a BGP peer session is forming, it will pass through several states. This process is known as the BGP **Finite-State Machine (FSM):**
* **Idle** – the initial BGP state
* **Connect** - BGP waits for a TCP connection with the remote peer. If successful, an OPEN message is sent. If unsuccessful, the session is placed in an Active state.
* **Active** – BGP attempts to initiate a TCP connection with the remote peer. If successful, an OPEN message is sent. If unsuccessful, BGP will wait for a ConnectRetry timer to expire, and place the session back in a Connect State.
* **OpenSent** – BGP has both established the TCP connection and sent an OPEN Message, and is awaiting a reply OPEN Message. Once it receives a reply OPEN Message, the BGP peer will send a KEEPALIVE message.
* **OpenConfirm** – BGP listens for a reply KEEPALIVE message.
* **Established** – the BGP peer session is fully established. UPDATE messages containing routing information will now be sent.
 
5. ## BGP configuration:
![Screenshot 2024-08-19 115817](https://github.com/user-attachments/assets/5d529d70-259a-4b2b-bbd0-38537e7b122f)   
**Configure BGP neighbours:**
The first step in configuring BGP is to enable the BGP process, and specify the router’s Autonomous System (AS):  
> `RouterB(config)# router bgp 100`

RouterB is now a member of AS 100. Next, neighbor relationships must beestablished. To configure a neighbor relationship with a router in the same AS (iBGP Peer):  
> `RouterB(config)# router bgp 100`   
> `RouterB(config-router)# neighbor 10.1.1.1 remote-as 100`

To configure a neighbor relationship with a router in a separate AS (eBGPPeer):  
> `RouterB(config)# router bgp 100`   
> `RouterB(config-router)# neighbor 172.16.1.2 remote-as 900`

Notice that the syntax is the same, and that the remote-as argument is always used, regardless if the peering is iBGP or eBGP.
For stability purposes, the source interface used to generate updates to a particular neighbor can be specified:  
> `RouterB(config)# router bgp 100`   
> `RouterB(config-router)# neighbor 172.16.1.2 update-source lo0`  

RouterC must then point to RouterB’s loopback (assume the address is1.1.1.1/24) in its neighbor statement:    
> `RouterC(config)# router bgp 900`
> `RouterC(config-router)# neighbor 1.1.1.1 remote-as 100`

Remember though: by default, BGP assumes that external peers are exactly,one hop away. Using the loopback as a source interface puts RouterB two hops away from RouterC. Thus, the ebgp-multihop feature must be enabled:  
> `RouterC(config)# router bgp 900  `
> `RouterC(config-router)# neighbor 1.1.1.1 ebgp-multihop 2`  
The 2 indicates the number of hops to the eBGP peer. If left blank, the default is 255.  
 
To authenticate updates between two BGP peers:  
> `RouterB(config)# router bgp 100`  
> `RouterB(config-router)# neighbor 172.16.1.2 password CISCO  `

**Configuring BGP Timers:**   
> To globally adjust the Keepalive and Hold-time timers for all neighbors:  
> > `RouterB(config)# router bgp 100`  
> > `RouterB(config-router)# timers bgp 30 90`  
> The above command sets the Keepalive timer to 30 seconds, and the Holdtime timer to 90 seconds. If the configured Hold-time timers between two peers are different, the peer session will still be established, and the smallest timer value will be used.To adjust the timers for a specific neighbor (which overrides the global timer configuration):   
> > `RouterB(config)# router bgp 100 `  
> > `RouterB(config-router)# neighbor 172.16.1.2 timers 30 90` 

**Viewing BGP neighbours:**  
> To view the status of all BGP neighbors:  
> ![Screenshot 2024-08-19 124610](https://github.com/user-attachments/assets/1d5a32a0-c7e7-4e1a-b17b-a1b9e3d3086d)  
> To view the status of a specific BGP neighbor:  
> > `RouterB# show ip bgp neighbors 172.16.1.2`

**BGP Synchronisation:**  
> ![Screenshot 2024-08-19 133030](https://github.com/user-attachments/assets/33defba3-7b56-4b71-94e2-218931212e0c)  
> Synchronisation feature enables to learn the external BGP routes by non-BGP routers(likely OSPF, EIGRP) and make sure that all routes learnt then only allow to forward to the route to RouterE(eBGP router) by RouterD sothat same route get advertise to external AS BGP routers like RouterE.  
> By default it is disabled.  
> To disable BGP synchronization:  
> > `RouterD(config)# router bgp 200  `
> > `RouterD(config-router)# no synchronization `  

**Originating prefixes in BGP:**  
> * By using network command  
> `> > RouterB(config)# router bgp 100  `  
> `> > RouterB(config-router)# neighbor 172.16.1.2 remote-as 900  `  
> `> > RouterB(config-router)# network 10.5.0.0 mask 255.255.0.0`  
> ![Screenshot 2024-08-19 135220](https://github.com/user-attachments/assets/a829bf99-b17c-4bc9-83ca-4206e0747190)  
> ![Screenshot 2024-08-19 135327](https://github.com/user-attachments/assets/ea424c06-7ed4-4730-afe1-243fa5dadd3f)  
> * By using aggregate-address statements  
> * By redistributing an IGP into BGP  

**BGP Route Reflector**  
> BGP require iBGP peers are fully meshed, Route reflector bypass this rule, sothat yield to fewer neighbours and less cpu usage and bandwidth.  
> ![Screenshot 2024-08-19 140002](https://github.com/user-attachments/assets/4f56b858-e33c-4628-8d69-c1e08d51403a)

**BGP Confederation**  
> Divide the large As into sub AS's.  
> ![Screenshot 2024-08-19 142049](https://github.com/user-attachments/assets/043fa17a-5dac-489f-882d-654406033bf5)  
> Configuration is simple:  
> > `RouterB(config)# router bgp 888`  
> > `RouterB(config-router)# bgp confederation identifier 300`  
> > `RouterB(config-router)# bgp confederation peer 777`  
> > `RouterB(config-router)# neighbor 10.1.1.1 remote-as 777`  
> > `RouterB(config-router)# neighbor 172.16.1.2 remote-as 500`  


