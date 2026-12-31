---
source: https://mariadb.com/kb/en/library/mysql_secure_installation/
---
### Contents

1. [Description](https://mariadb.com/kb/en/library/mysql_secure_installation/#description)

1. [Options](https://mariadb.com/kb/en/library/mysql_secure_installation/#options)

- [Use With Galera Cluster](https://mariadb.com/kb/en/library/mysql_secure_installation/#use-with-galera-cluster)

## Description

This program is a shell script available on Unix systems, and enables you to improve the security of your MariaDB installation in the following ways:

- You can set a password for root accounts.

- You can remove root accounts that are accessible from outside the local host.
- You can remove anonymous-user accounts.
- You can remove the test database, which by default can be accessed by anonymous users.

`mysql_secure_installation` can be invoked without arguments:

shell> mysql_secure_installation

The script will prompt you to determine which actions to perform.

Example:
localhost:# mysql_secure_installation 

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none): 
OK, successfully used password, moving on...

Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

You already have a root password set, so you can safely answer 'n'.

Change the root password? \[Y/n\] n
 ... skipping.

By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? \[Y/n\] y
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? \[Y/n\] y
 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? \[Y/n\] y
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? \[Y/n\] y
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!

### Options

`mysql_secure_installation` accepts some options:

| Option | Description |
| --- | --- |
| basedir=dir | Base directory. |
| defaults-extra-file=file | Additional option file. |
| defaults-file=file | Option file. |
| no-defaults | Don't read any option files. |

Other unrecognized options will be passed on to the server.

### Use With Galera Cluster

This script is not 100% safe for use with [Galera Cluster](https://mariadb.com/kb/en/galera/) as it directly manipulates the [mysql.user Table](https://mariadb.com/kb/en/mysqluser-table/) which is not transported by Galera to the other nodes.

You should run this script on the first node in the cluster before adding more nodes.

If you want to run this after the cluster is up and running you should find alternative ways.

Anyone can vote for this to be fixed at <https://jira.mariadb.org/browse/MDEV-10112>.

[Login](https://mariadb.com/kb/user/login/?next=/kb/en/library/mysql_secure_installation/) or [signup](https://www.mariadb.com/user/register?next=/kb/en/library/mysql_secure_installation/) to receive notifications when this page changes.

- [← MySQL Sandbox](https://mariadb.com/kb/en/mysql-sandbox/)

- [↑ Clients & Utilities ↑](https://mariadb.com/kb/en/clients-utilities/)
- [mysql_setpermission →](https://mariadb.com/kb/en/mysql_setpermission/)

## Comments

 
**Include Archived**

_11 months, 1 week ago_ [Josh Morel](https://mariadb.com/kb/user/id/4894)
[Re: mysql_secure_installation](https://mariadb.com/kb/en/library/mysql_secure_installation/#comment_2684)

As of Ubuntu 15.10, the root user is authenticated using the unix_socket and it seems that the other steps in this script are completed during installation.

So is the ALLCAPS disclaimer no longer true for Ubuntu 15.10+?

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB SERVERS IN PRODUCTION USE! PLEASE READ EACH STEP CAREFULLY!

 
[](https://mariadb.com/kb/en/library/mysql_secure_installation/+comments/2684/flag)

_2 years, 6 months ago_ [John King](https://mariadb.com/kb/user/id/2707)
[Re: mysql_secure_installation initial password](https://mariadb.com/kb/en/library/mysql_secure_installation/#comment_1549)

On arch I followed these these steps

sudo zfs create -o recordsize=8k -o primarycache=metadata -o mountpoint=/srv/data zdata/data sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/srv/data sudo systemctl start mysqld sudo mysql_secure_installation

The last command asks for the current password. Dispite it saying that the password should be empty, this does not work:

Enter current password for root (enter for none): ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO)

Please update this description and correct the error.

Thanks!

 
[](https://mariadb.com/kb/en/library/mysql_secure_installation/+comments/1549/flag)

_3 days, 15 hours ago_ [Orlando Palencia](https://mariadb.com/kb/user/id/5666)
[Re: mysql_secure_installation initial password](https://mariadb.com/kb/en/library/mysql_secure_installation/#comment_3137)

In Linux Mint you have to add sudo before run this script: $ sudo mysql_secure_installation

ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO) this will show you if you do not add sudo.

I have used mysql in Ubuntu and no need to add sudo to use it.

For example: Ubuntu: $ mysql -u root -p, this work fine. Linux Mint: $ sudo mysql -u root -p

 
[](https://mariadb.com/kb/en/library/mysql_secure_installation/+comments/3137/flag)

_11 months, 1 week ago_ [Ian Gilfillan](https://mariadb.com/kb/user/id/1368)
[Re: mysql_secure_installation initial password](https://mariadb.com/kb/en/library/mysql_secure_installation/#comment_2676)

This seems normal. If there's a root password it needs to be specified. Only if there is none does simply pressing enter work.

 
[](https://mariadb.com/kb/en/library/mysql_secure_installation/+comments/2676/flag)
