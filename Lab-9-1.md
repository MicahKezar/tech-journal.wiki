**Imagine a larger internet network with 25 different network segments (subnets). What would the challenge be with using "static routes"? **
**Create entry for configuring static routes so that you can use it as a reference for future labs.**

Static networks are very difficult to implement with a big network, so the challenge of using static routes would just be because of how complex that would be to set up. You have to make sure each router has a link to each other, which would be very tough to do.

Configuring Static Routes: 

In your router, go to config and then config terminal.
enter ip route xxx.xxx.x.xxx 255.255.xxx.xxx xxx.xxx.x.xxx for each router, and then for the second router, you have to enter all three routers.
