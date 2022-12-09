# Configuring OSPF (With MD5 Encryption)

## Router Configuration
To configure OSPF with MD5, you first must enter these commands on every single router:


`ip routing`

`router ospf 1`

`area 0 authentication message-digest`

## Adding your networks
To add your other networks, you must run this command:

`network x.x.x.0 0.0.0.x area 0`

where x.x.x.0 is your Network Address, and 0.0.0.x is your Wildcard Mask.

## Interface / Vlan Configuration
Next, you want to run these next commands on the Interfaces or VLAN's you want to have OSPF on:


`ip ospf message-digest-key 1 md5 your_password`

`ip ospf authentication message-digest`

Now that you have all of this done, OSPF should now be working properly.