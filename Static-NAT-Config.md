## Inside and Outside

We need to define both inside and outside NAT sources to properly resolve IP addresses in our network. We want to make an inside interface one that connects to the server we host on, and the outside one connect to another router. We can set these with `ip nat inside`  and `ip nat outside` respectively.

## Static Routing
We set the options, but we still need to set the route for our routers to properly resolve our servers. We can use non-static sources, but if we only need to resolve a few addresses, static routes are easier to add. `ip nat inside source static 10.0.0.2 50.0.0.1` is something I did for this, on a router that linked the router I used `outside` on and the server I used. 10.0.0.2 was my server, and 50.0.0.1 is the packet tracer 5.0 home page, which I wanted my computers to resolve to.