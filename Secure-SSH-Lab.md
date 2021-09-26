# Secure SSH Lab

I went in to the /etc/ssh/sshd_config file, and edited it via the "vi" command. I then changed the line: "#PermitRootLogin" from yes, to no, removed the hashtag, and saved.

By doing this, we removed the ability for root to log in to SSH. This adds an extra layer of security in case someone trying to get in was trying default root passwords.
