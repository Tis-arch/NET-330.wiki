## Off of the Heels of NAT
Basically immediately after what we did for NAT, we have to create a NAT pool, on our router that we configured the inside and outside interfaces on.

`ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

Now the range here (30.0.0.120-30.0.0.120, 1 IP here) can be any number, but what we're doing is spoofing an IP range, since there aren't enough IP's to go around anymore (for IPv4, at least.) This, is PAT.

Next, we must permit some of our IPs to use it. In this case, I was using 7 or so ips on the range of 192.168.0.1/24. Enter the network address, and the remaining bits of the netmask (/24 here is 255.255.255.0, so we fill it in with 0.0.0.255)  

`access-list 1 permit 192.168.0.0 0.0.0.255`

Finally, we need to make a rule.

`ip nat inside source list 1 pool test overload`

What is this? Well we're giving our list (the 192.168.0.0 IPs) the ability to be translated through the inside interface, to the addresses allowed by the test pool we established in the first line here. `overload` tells the router that these IP's can use this single IP, up to 64,000 clients. We're good from here, but we should test our interface. Ping an end user/server from the pool of end users we allowed to use the interface. Then, we can use `show ip nat translations` OUTSIDE OF CONFIG MODE to show our translations. If the command shows nothing, then the problem is likely an interface one.