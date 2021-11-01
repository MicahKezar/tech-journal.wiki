# Linux Domain Join
Joining Linux to the Domain was very easy. First, you had to install a few packages to your linux device. 

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Next, you have to actually join your computer to the domain. The command we used was:

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list`

Once you log in with your AD Credentials, you're done. 


# Apache Installation

To install Apache, you first have to install both HTTP and HTTPS onto your Linux Device. 

Next, you have to enable and start HTTPD.

Once you're done, you have the basic Apache HTTP Server installed. You can then make any changes you want to.