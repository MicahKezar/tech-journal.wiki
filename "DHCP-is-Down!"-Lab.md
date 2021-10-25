Here are the steps I took to get a new DHCP server to work.

* I logged in to my AD Server, went to server manager, and installed DHCP to FS01.

* I went to the newly installed DHCP application and created a scope from 10.0.5.100-150.

* I went to my workstation and set my interface to DHCP.

It worked!