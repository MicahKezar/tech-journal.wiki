## Commands to navigate through modes on Cisco
`enable` puts you into enable mode, which can also be viewed as exec mode.

`configure / config` puts you into configuration mode, where you're allowed to make changed to the Cisco device.

`copy run start` will copy the running configuration file to the startup configuration file, meaning any changes you made on the running device will be saved for next startup.

`interface FastEthernet 0/x` allows you to configure a specific port on the switch. To configure a range of ports, you can do `interface range FastEthernet 0/x-y`

`switchport access vlan` sets the VLAN for the interface you're on.





