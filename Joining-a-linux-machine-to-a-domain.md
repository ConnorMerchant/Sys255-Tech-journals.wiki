This process is all done in CLI and needs to have an internet connection in order to download things unless you have a usb or another way to deliver the files.

step 1 download realmd with the following lines

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

step 2 joining the actual network 

realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list
It will ask for your password as well 