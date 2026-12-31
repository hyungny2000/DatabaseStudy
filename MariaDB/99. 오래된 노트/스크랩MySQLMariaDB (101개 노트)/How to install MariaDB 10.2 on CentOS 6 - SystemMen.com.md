---
source: https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html
---
28/03/2018

[Home](https://www.systemmen.com/) » [Database](https://www.systemmen.com/database) » [MariaDB-MySQL](https://www.systemmen.com/database/mariadb-mysql) » **How to install MariaDB 10.2 on CentOS 6**

# How to install MariaDB 10.2 on CentOS 6

__28/03/2018 ____By [Danie Pham](https://www.systemmen.com/author/daniepham) ____[MariaDB-MySQL](https://www.systemmen.com/database/mariadb-mysql) ____ [0 Comments](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#respond)

Share this post to your friends !

- _
	1
	Share
	_

<https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#1><https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#2><https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#3><https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#4><https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#5>

5 (100%) 1 vote

[**SystemMen**](https://www.systemmen.com/) - In this article, I will show you how to install MariaDB 10.2 on CentOS 6.

## Server requirements

Here are the minimum requirements for the server, I have used a virtual server with such requirements.

Related Posts

- [How to create read-only user in MySQL](https://www.systemmen.com/database/mariadb-mysql/how-to-create-read-only-user-in-mysql-264.html)

- [How to install latest Nginx in CentOS 6](https://www.systemmen.com/web-server/nginx/how-to-install-latest-nginx-in-centos-6-111.html)
- [How to install MariaDB 10.3 in Debian 8](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-3-in-debian-8-113.html)
	- OS: CentOS 6.9 (Final) 64 bit
	- RAM: minimum 1GB memory
	- HDD: over 5GB free space. Maybe you need more for store databases
	- User: root
	- IP: set static ip, ex: 192.168.56.3

## Added MariaDB repository

The first step is to add MariaDB repository to CentOS 6 server.

You can find more information on how to add a repository [here](https://downloads.mariadb.org/mariadb/repositories/#mirror=tuna&distro=CentOS&distro_release=centos6-amd64--centos6&version=10.2).

Please copy and paste the code below into your terminal. Note that there are no spaces at the beginning of the lines between EOF characters

1cat > /etc/yum.repos.d/MariaDB.repo <<"EOF"
2\# MariaDB 10.2 CentOS repository list - created 2018-03-28 06:30 UTC
3\# http://downloads.mariadb.org/mariadb/repositories/
4\[mariadb\]
5name = MariaDB
6baseurl = http://yum.mariadb.org/10.2/centos6-amd64
7gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
8gpgcheck=1
9EOF

After adding the repository, you type below command to update new packages from MariaDB repository.

1yum update -y

## Install MariaDB in CentOS 6

To install MariaDB server on CentOS 6, type the following command.

1yum install MariaDB-server MariaDB-client -y

![[unknown_filename 5.png|622]]
Install MariaDB 10.2 on CentOS 6.

You wait a while for the installation to complete. Then, type the following two commands to enable the service when you reboot and start the service.

1chkconfig mysql on
2service mysql start

You can then type the following command to check the mysql service status.

1service mysql status

And you need to set up the initial security for the MariaDB server using the following command. You will answer some basic questions, set the root password (if not set).

1mysql_secure_installation

## Set rules in IPtables

If you only use MariaDB for the local host, you can skip this section.

If you want to open mysql port 3306 for other servers that can connect to and use the database, then type the following commands.

![[how-to-install-mariadb-10-2-on-centos-6-02-768x318.jpg|844]]
Set rules to open port 3306 in IPtables.

1iptables -I INPUT 1 -m tcp -p tcp --dport 3306 -j ACCEPT
2iptables-save > /etc/sysconfig/iptables

And to check the status of the IPtables rule table, you type the command below.

1iptables -L

## Check MariaDB run

Now on the terminal window, type the following command to login to the mysql service. Remember to type the root password you set.

![[unknown_filename 4.png|706]]
Login to mysql on CentOS 6.

1mysql -u root -p

If your logint succeeds as shown in the image above, you have successfully installed MariaDB 10.2 on CentOS 6. And now you can use the database server.

_If you liked this article, then please subscribe to our [YouTube Channel](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#) for more video tutorials. You can also find us on [Twitter](https://twitter.com/LearnLinuxFree) and [Facebook](https://www.facebook.com/learnlinuxsystem)._

Share this post to your friends !

- _
	1
	Share
	_

##### If you appreciate what we share in this blog, you can support us by:

1. Stay connected to: [__ Facebook](https://www.facebook.com/learnlinuxsystem) | [__ Twitter](https://twitter.com/LearnLinuxFree) | [__ Google Plus](https://plus.google.com/106312298891588109543) | [__ YouTube](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#)

- Subscribe email to recieve new posts from us: [Sign up now](https://www.systemmen.com/subscribe-email).
- Start your own [blog with SSD VPS - Free Let's Encrypt SSL](https://www.vultr.com/?ref=7173479) ($2.5/month).
- Become a Supporter - [Make a contribution via PayPal](https://www.writebash.com/donate-to-systemmen).
- Support us by [purchasing Ribbon Lite Child theme](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-on-centos-6-116.html#) being using on this website.

We are thankful for your support.

Tags: [centos 6](https://www.systemmen.com/tag/centos-6)[mariadb](https://www.systemmen.com/tag/mariadb)[mysql](https://www.systemmen.com/tag/mysql)
«« [Nginx redirect a location to another domain](https://www.systemmen.com/web-server/nginx/nginx-redirect-a-location-to-another-domain-117.html)[How to install rkhunter on CentOS 6](https://www.systemmen.com/security/antivirus-rootkit/how-to-install-rkhunter-on-centos-6-122.html) »»

### Related Posts

[![[unknown_filename 1.png|200]]

#### How to install MariaDB 10.3 in CentOS 6](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-3-in-centos-6-89.html)
[![[unknown_filename 2.png|200]]

#### How to install MariaDB 10.2 in Ubuntu 16](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-in-ubuntu-16-115.html)
[![[unknown_filename 3.png|200]]

#### How to install MariaDB 10.2 in CentOS 7](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-in-centos-7-101.html)

### More Posts

1. [1Install LAMP (PHP 7) on Ubuntu 16](https://www.systemmen.com/web-server/apache/install-lamp-php-7-on-ubuntu-16-82.html)

- [2How to convert SSL Nginx cert to IIS cert](https://www.systemmen.com/linux-tutorials/how-to-convert-ssl-nginx-cert-to-iis-cert-252.html)
- [3How to install MariaDB 10.2 in Ubuntu 16](https://www.systemmen.com/database/mariadb-mysql/how-to-install-mariadb-10-2-in-ubuntu-16-115.html)

![[5f1b969ae4debf8b1b086c07e0cd3fbb.jpeg|100]]

#### Written by [Danie Pham](https://www.danieblog.com/)

Hello, my name is Dũng. I am Vietnamese, you can call me Danie. I like technology very much and I want to share the things I learn with everyone, hopefully my articles are useful. [>> View all posts by Danie Pham](https://www.systemmen.com/author/daniepham)

- [](https://www.facebook.com/danie.pham91)

### Got something to say? Join the discussion

Please keep in mind that all comments are subject to our [Comment Policy](https://www.systemmen.com/comment-policy). Your email address will not be published.
This site uses Akismet to reduce spam. [Learn how your comment data is processed](https://automattic.com/privacy-notice).

Comment:

Name (\*) :

Email Address (\*) :

Website:

Save my name, email, and website in this browser for the next time I comment.
