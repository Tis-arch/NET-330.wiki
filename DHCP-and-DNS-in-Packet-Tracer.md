## Creating DHCP Pools

To use DHCP, we need to go into a server that we want as DHCP, and enable DHCP in services. We get a bunch of options inside. We should set the server pool names corresponding to our VLAN names. We should set our gateways to the network address of our vlans (so something like 10.x.x.1, x changes depending on subnet, and it may not always end with 1.) As well, our starting address for our pool should have something like 20 or 50 in the subnet (whichever gives you more space.) As well, we want our hosts to be a number slightly less than the max host range, i.e. if we have 256 allowed hosts in the range, we should lowball to something like 236 needed.
**serverPool will always exist, so use it for our default vlan (1) that also will always exist.**

## IP Helper Address

The IP helper address is the address of your DHCP server. We need to direct traffic to and from it. DHCP assignment works fine across switches with vlans in the database, but we'll need to cross routers. DHCP is a broadcast, so we need to direct the router to the DHCP server on each VLAN so that our computers and servers can reach it, and so it can assign IP addresses. On your server, do the following.

`Switch(config)#interface vlan 100 #we switch to a vlan interface to edit it`

`Switch(config-if)#ip helper-address 10.7.7.2 #we direct the router to our DHCP server`

## DNS

On a server that we want to use DNS with, we can navigate to Services and select DNS. Make sure to give it proper IP info, like I didn't. So far, we've done A records. All they need is a name, such as dns.seven.com (it was my dns server and I like the number 7) and the IP address to correlate the name to.