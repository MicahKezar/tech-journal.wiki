# Configuring BGP

## Border Router

### Route the border to the ISP
On the border router, you must first make sure that the default route to the ISP is set. This is done with this command:

`Set default route 0.0.0.0 0.0.0.0 to x.x.x.x`

The x.x.x.x would be the IP Address of the ISP router.

### Send Default Route to Other Routers in the area
You must also send the default route to other routers within the OSPF configuration. This can be done by

`conf t`
`router ospf x`
`default-information originate`

### Redistribute OSPF in BGP config
to redistribute your OSPF through BGP, you must run this command within the BGP config:

`router bgp x`
`redistribute ospf 1`

## Configuring BGP
Now that everything else is done, we can get started.

### Defining Router Instance
This can be done by running `router bgp x` with X being the number you have for the router.

### Identifying Peers
Identifying peers can be done with running `neighbor peer_ip remote-as as_peer_number`

Within that AS, you now have to advertise the networks using the `network` command.