---
source: https://mariadb.com/kb/en/library/yum/
---
### Contents

1. [Adding the MariaDB YUM repository](https://mariadb.com/kb/en/library/yum/#adding-the-mariadb-yum-repository)

- [Installing MariaDB with YUM](https://mariadb.com/kb/en/library/yum/#installing-mariadb-with-yum)

1. [Installing TokuDB with YUM](https://mariadb.com/kb/en/library/yum/#installing-tokudb-with-yum)

- [Installing MariaDB Galera Cluster with YUM](https://mariadb.com/kb/en/library/yum/#installing-mariadb-galera-cluster-with-yum)
- [After installation](https://mariadb.com/kb/en/library/yum/#after-installation)
- [Manually Importing the MariaDB Signing Key](https://mariadb.com/kb/en/library/yum/#manually-importing-the-mariadb-signing-key)

For CentOS, RedHat, and Fedora, it is highly recommended to install from a repository using `yum`. This page walks you through the simple steps.

## Adding the MariaDB YUM repository

We have YUM repositories for several YUM-based Linux distributions. To easily generate the appropriate MariaDB.repo entry for your distribution, use our online [repository generator](https://downloads.mariadb.org/mariadb/repositories/).

We currently have YUM repositories for CentOS 5, CentOS 6, CentOS 7, RHEL 5, RHEL 6, RHEL 7, and Fedora 22, 23 and 24.

Once you have your MariaDB.repo entry, add it to a file under `/etc/yum.repos.d/`. (We suggest something like `/etc/yum.repos.d/MariaDB.repo`.)

An example `MariaDB.repo` file for CentOS 7 is:

**\[mariadb\]**
name \= MariaDB
baseurl \= http://yum.mariadb.org/10.1/centos7-amd64
gpgkey\=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck\=1

The example file above includes a `gpgkey` line to automatically fetch the GPG key we use to sign the repositories. This key enables `yum` and `rpm` to verify the integrity of the packages it downloads.

The id of our signing key is `0xcbcb082a1bb943db`. The short form of the id is `0x1BB943DB` and the full key fingerprint is:

1993 69E5 404B D5FC 7D2F E43B CBCB 082A 1BB9 43DB

If you wish to fix the version to an older version, or do a `yum downgrade`, you can create a yum repo definition with a baseurl set to a specific version. `yum clean metadata` is needed if you change an existing repo definition:

**\[mariadb\]**
name \= MariaDB-5.5.39
baseurl\=https://downloads.mariadb.com/files/MariaDB/mariadb-5.5.39/yum/rhel6-amd64/
_\# alternative: baseurl=http://archive.mariadb.org/mariadb-5.5.39/yum/rhel6-amd64/_
gpgkey\=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck\=1

## Installing MariaDB with YUM

With the repo file in place you can now install MariaDB like so:

sudo yum install MariaDB-server MariaDB-client

If you don't have the MariaDB GPG Signing key installed, YUM will prompt you to install it after downloading the packages (but before installing them).

If the server already has the MariaDB-Galera-server package installed, you might need to remove it prior to installing MariaDB-server (with '`sudo yum remove MariaDB-Galera-server`'). No databases are removed when the MariaDB-Galera-server rpm package is removed, but as with any upgrade, it is best to have backups.

### Installing TokuDB with YUM

Instructions for installing TokuDB are on the [How to Enable TokuDB in MariaDB](https://mariadb.com/kb/en/how-to-enable-tokudb-in-mariadb/) page.

## Installing MariaDB Galera Cluster with YUM

##### MariaDB until [10.0](https://mariadb.com/kb/en/what-is-mariadb-100/)

Galera Cluster is included in the default MariaDB packages from 10.1, so the instructions in this section are only required for [MariaDB 10.0](https://mariadb.com/kb/en/what-is-mariadb-100/) and [MariaDB 5.5](https://mariadb.com/kb/en/what-is-mariadb-55/).

The instructions for installing MariaDB Galera Cluster are virtually the same as for installing MariaDB. The setup of the repo file is the same. The only difference is in the install step. Instead of installing the MariaDB-server package, you install the MariaDB-Galera-server and galera packages, like so:

sudo yum install MariaDB-Galera-server MariaDB-client galera

As with MariaDB-server, if you don't have the MariaDB GPG Signing key installed, YUM will prompt you to install it after downloading the packages (but before installing them).

If the server already has the MariaDB-server package installed, you might need to remove it prior to installing MariaDB-Galera-server (with '`sudo yum remove MariaDB-server`'). No databases are removed when the MariaDB-server rpm package is removed, but as with any upgrade, it is best to have backups.

See the [Galera](https://mariadb.com/kb/en/galera/) section of the Knowledgebase for more information on MariaDB Galera Cluster.

## After installation

After the installation completes, start MariaDB with:

sudo systemctl start mariadb

or if your system is not using `systemctl`:

sudo /etc/init.d/mysql start

## Manually Importing the MariaDB Signing Key

If you like, you can manually install the GPG key using the `rpm` application like so:

sudo rpm --import https://yum.mariadb.org/RPM-GPG-KEY-MariaDB

[Login](https://mariadb.com/kb/user/login/?next=/kb/en/library/yum/) or [signup](https://www.mariadb.com/user/register?next=/kb/en/library/yum/) to receive notifications when this page changes.

- [← About the MariaDB RPM Files](https://mariadb.com/kb/en/about-the-mariadb-rpm-files/)

- [↑ Installing MariaDB RPM Files ↑](https://mariadb.com/kb/en/rpm/)
- [Installing MariaDB With the rpm Tool →](https://mariadb.com/kb/en/installing-mariadb-with-the-rpm-tool/)

## Comments

 
**Include Archived**

_10 months, 2 weeks ago_ [Harris Marfel](https://mariadb.com/kb/user/id/4937)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_2712)

<http://yum.mariadb.org/10.1/centos7-amd64/rpms/MariaDB-10.1.21-centos7-x86_64-client.rpm>: \[Errno 12\] Timeout on <http://yum.mariadb.org/10.1/centos7-amd64/rpms/MariaDB-10.1.21-centos7-x86_64-client.rpm>: (28, 'Operation too slow. Less than 1000 bytes/sec transferred the last 30 seconds') Trying other mirror. <http://yum.mariadb.org/10.1/centos7-amd64/rpms/MariaDB-10.1.21-centos7-x86_64-server.rpm>: \[Errno 14\] curl#56 - "Recv failure: Connection reset by peer" Trying other mirror.

Error downloading packages: MariaDB-server-10.1.21-1.el7.centos.x86_64: \[Errno 256\] No more mirrors to try.

Is there a fastest mirror for Asia? or Indonesia?

i have try many times, and always got those result

 
[](https://mariadb.com/kb/en/library/yum/+comments/2712/flag)

_10 months, 2 weeks ago_ [Daniel Bartholomew](https://mariadb.com/kb/user/id/2)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_2715)

yum.mariadb.org is hosted in Canada at OVH, so there must be some sort of routing issue between your ISP and OVH.

That said, we do have some mirrors in Indonesia that have the yum repository mirrored. Change the baseurl line in your MariaDB yum repo configuration file from:

baseurl = http://yum.mariadb.org/10.1/centos7-amd64

...to one of the following:

baseurl = http://suro.ubaya.ac.id/mariadb/yum/10.1/centos7-amd64/
baseurl = http://kodeterbuka.beritagar.id/mariadb/yum/10.1/centos7-amd64/
baseurl = http://mariadb.biz.net.id/yum/10.1/centos7-amd64/

 
[](https://mariadb.com/kb/en/library/yum/+comments/2715/flag)

_2 years, 6 months ago_ [bigg thed](https://mariadb.com/kb/user/id/2708)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_1551)

I receive an error when instaling on RHEL6

yum install MariaDB-Galera-server MariaDB-client galera

Error: Package: galera-25.3.9-1.rhel6.el6.x86_64 (mariadb) Requires: nc

I have /usr/bin/nc installed. Is there a reason this is happening?

 
[](https://mariadb.com/kb/en/library/yum/+comments/1551/flag)

_2 years, 7 months ago_ [Marty Bens](https://mariadb.com/kb/user/id/2675)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_1524)

running

yum install MariaDB-Galera-server MariaDB-client galera

\[mariadb\]
name = MariaDB
baseurl = http://yum.mariadb.org/10.0/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1

It's not finding the server package:

No package MariaDB-Galera-server available.

 
[](https://mariadb.com/kb/en/library/yum/+comments/1524/flag)

_2 years, 7 months ago_ [Daniel Bartholomew](https://mariadb.com/kb/user/id/2)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_1526)

I just tried running the yum command and using the MariaDB.repo file you have on a new CentOS 7 VM and it worked. You might try issuing a `yum clean all` to force yum to redownload the repository metadata.

 
[](https://mariadb.com/kb/en/library/yum/+comments/1526/flag)

_3 years, 2 months ago_ [Roberto Cazzato](https://mariadb.com/kb/user/id/2447)
[Re: Installing MariaDB with yum priority](https://mariadb.com/kb/en/library/yum/#comment_1322)

With yum priority plug-in activated (is also a good practice), we get:

\--> MariaDB-Galera-server-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-client-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-compat-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-devel-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-server-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-shared-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-test-5.5.39-1.el6.x86_64 from mariadb excluded (priority) --> MariaDB-Galera-test-5.5.39-1.el6.x86_64 from mariadb excluded (priority) 8 packages excluded due to repository priority protections

A conflict was found for mysql-libs.x86_64 (5.1.73-3.el6_5), probably resolved forcing removal of this libs, replaced with mariadb version, but can you tell us how correct priority and mysql-libs issue ?

Thank you

 
[](https://mariadb.com/kb/en/library/yum/+comments/1322/flag)

_3 years, 9 months ago_ [Ping Pong](https://mariadb.com/kb/user/id/2103)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_1057)

I installed MariaDB 10 on CentOS 6.5 64 bit.

\[mariadb\]
name = MariaDB
baseurl = http://yum.mariadb.org/10.0/centos6-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1

It successfully installed. But the installation process didn't let me configure user name, password, database instance name, and port.

What should I do that after installation? How to check that on CentOS?

Thanks in advance.

 
[](https://mariadb.com/kb/en/library/yum/+comments/1057/flag)

_2 years, 7 months ago_ [Daniel Bartholomew](https://mariadb.com/kb/user/id/2)
[Re: Installing MariaDB with yum](https://mariadb.com/kb/en/library/yum/#comment_1527)

On yum-based distributions, the only MariaDB user set up is root, and there is no password. You can use the mysql_secure_installation script to set the root password.

For compatibility, the service name and port are by default the same as MySQL: mysql and 3306. Binaries are also named the same: mysqld for the server and mysql for the client.

After installation you can start MariaDB with `sudo /etc/init.d/mysql start` or `sudo service mysql start`

 
[](https://mariadb.com/kb/en/library/yum/+comments/1527/flag)
