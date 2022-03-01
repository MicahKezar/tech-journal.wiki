# Automation with Ansible Lab

## Setup

For the setup, we were given 3 new VM boxes to work with. Controller01, Ansible01, and Ansible02. These were the IP's assigned:
Controller01 = 10.0.5.90
Ansible01 = 10.0.5.91
Ansible02 = 10.0.5.92

We had to set their gateway to our firewall (10.0.5.2), and DNS to our DNS server (10.0.5.5). We then had to join all 3 boxes to our local domain. Lastly, I had to make sure we had a DNS record for all three boxes on mgmt01.

Once this was done, it was time to create Linux accounts for the boxes.
On Controller01, I made two sudo users. One named our name, and the other named "deployer."
On Ansible01 & 02, I made just 1 sudo user named "deployer."

## Installing Ansible

For this next part of the lab, I had to install Ansible, using the command `sudo apt install ansible sshpass python3-paramiko`

On all 3 linux boxes, I had to create the directory /etc/sudoers.d/sys265
Within the file, we had to specify the following parameters: `deployer       ALL=(ALL)        NOPASSWD: ALL`

## Creating RSA Keypair
On controller, I had to create an RSA keypair. Using ssh-copy-id, I had to add the public key from controller to both of the ansible boxes. The commands I used were:
`ssh-keygen rsa`
`ssh-copy-id -i /home/deployer/.ssh/id_rsa deployer@ansible01-micah`
`ssh-copy-id -i /home/deployer/.ssh/id_rsa deployer@ansible02-micah`

## Testing Out Ansible

To test out Ansible, I created a directory hierarchy and inventory file on my controller box. Inside the inventory.txt was just `ansible01-micah` and `ansible02-micah`.

I then ran the command `ansible all -m ping -i inventory.txt`
This command pinged all of the devices within the inventory.txt file.

In the inventory.txt file, we separated the ansible boxes with a tag called [webmin]. This allows us to organize our txt file a bit more and have different machines assigned to different groups. So ansible02 was assigned to webmin while ansible01 was not. We re-ran the `ansible all -m ping -i inventory.txt` command. But instead of using "all", we used "webmin" (the new group we made.) 
This provided the ping only going to ansible02.

## Webmin playbook installation

I installed semuadmin.webmin using the command `ansible-galaxy install semuadmin.webmin -p roles/`

We created a script called webmin.yml that created a webmin webpage on ansible02's box. Once we ran the playbook, we were able to access the Webmin webpage using port 10000.

This entire step wasn't as easy said as done, as there was a major error I ran into when trying to get everything installed onto ansible02. It turns out that deep in the webmin configs, there was a setting to check if the operating system was RedHat. In this case, our operating system was Rocky, so I had to change the small setting.

## Ansible Galaxy

In Ansible Galaxy, I decided to download Docker, and deploy Docker with a playbook to my Ansible machines. I was able to test the success of this playbook by running `docker run hello-world` on ansible01.

## Windows Automation

For windows automation, I made sure OpenSSH was installed on both mgmt01 and wks01. For both windows devices, I had to run several Powershell commands to make it the default shell for SSH. Those commands were, 
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`.

After that, I went into the inventory.txt file on controller01, and added both of the windows boxes using the group [windows].

## Chocolatey

Chocolatey was definitely a pain to work with. I created a new playbook within the roles directory called windows_software.yml. Inside was a script to install Firefox and 7zip using chocolatey. The playbook didn't work as Chocolatey originally didn’t install. So I had to go into both mgmt and wks, go to file explorer, C:/ProgramData/chocolatey and delete chocolatey. After that, I had to go into powershell on both devices, and run:
`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`
This fixed my error, and the playbook was able to run successfully.

I tacked on to the playbook the lines to install Notepad++ too. Everything worked beautifully.
