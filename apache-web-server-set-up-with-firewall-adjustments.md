first thing is using yum, install the httpd package
using the following cmds
$ sudo yum -y install httpd
$ sudo systemctl enable httpd.service
$ sudo systemctl start httpd.service

then you need to open up your firewall port80/tcp and 443/tcp 
following commands will help with that
firewall-cmd --permanent --zone=public --add-port=80/tcp

then use systemctl to enable and start httpd

make sure to active and reload after changing things 
both of these links will help with more in depth aspects 
https://firewalld.org/documentation/howto/open-a-port-or-service.html
https://www.linux.com/training-tutorials/apache-centos-linux-beginners/ 