## Before we start
We need to make sure our closed network can connect to the ISP. We can set the route with `ip route 0.0.0.0 0.0.0.0 (isp gateway)` in normal config mode. Next, we need to send this route to other routers in our area, which can be done in OSPF config with `default-information originate`. Finally, we need to advertise our routes. We can do this in BGP config with `redistribute ospf 1`.

## BGP Config
Configuring BGP is simple though it will take more time the more connections you have. These are some short and sweet commands to help.
```
router bgp (AS num)
neighbor (ip addr) remote-as (neighbor network AS num)
network (network addr) mask (netmask)
```
