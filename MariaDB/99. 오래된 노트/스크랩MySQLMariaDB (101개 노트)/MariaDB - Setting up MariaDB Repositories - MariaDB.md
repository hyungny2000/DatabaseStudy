---
source: https://downloads.mariadb.org/mariadb/repositories/#mirror=kaist&distro=CentOS&distro_release=centos7-amd64--centos7&version=10.2
---
[![[unknown_filename 46.png|100]]](http://mariadb.org/en/)

### MariaDB is free and open source software

The MariaDB database server is published as free and open source software under the General Public License version 2. You can download and use it as much as you want free of charge. _All use of the binaries from mariadb.org is at your own risk as stated in the GPLv2._ While we do our best to make the world’s best database software, the MariaDB Foundation does not provide any guarantees and cannot be hold liable for any issues you may encounter.

The MariaDB Foundation does not provide any help or support services if you run into troubles while using MariaDB. Support and guarantees are available on commercial terms from multiple [MariaDB vendors](https://mariadb.org/about/service-providers/). There are alse many resources you can use to [learn MariaDB](http://mariadb.org/learn/) and support yourself or get peer support online.

### Supported and certified binaries available from commercial vendors

There multiple MariaDB vendors that provide different kinds of guarantees based on the support contract you purchase from them. **If you are a customer of any of the MariaDB support providers, please use the certified binaries they have provided you.**

If you have a Red Hat or SUSE subscription and you install the MariaDB binaries from your Linux distribution vendor, then your current contract may also cover MariaDB.

If you run a mission critical database, please make sure you have some kind of support relationship with any of the [MariaDB support providers](http://mariadb.org/get-involved/service-providers/).

# Downloads Setting up MariaDB Repositories

To generate the entries select an item from each of the boxes below. Once an item is selected in each box, your customized repository configuration will appear below.

#### 1\. Choose a Distro

- openSUSE

- Arch Linux
- Mageia
- Fedora
- CentOS
- RedHat
- Mint
- Ubuntu
- Debian

#### 2\. Choose a Release

- CentOS 7 (x86_64)

- CentOS 6 (x86_64)
- CentOS 6 (x86)

#### 3\. Choose a Version

- 10.2 \[Stable\]

- 10.3 \[Alpha\]
- 10.1 \[Stable\]
- 10.0 \[Stable\]
- 5.5 \[Stable\]

Here is your custom MariaDB YUM repository entry for CentOS. Copy and paste it into a file under /etc/yum.repos.d/ (we suggest naming the file MariaDB.repo or something similar).

`#` MariaDB 10.2 CentOS repository list - created 2017-11-11 12:48 UTC
`#` <http://downloads.mariadb.org/mariadb/repositories/>
\[mariadb\]
name = MariaDB
baseurl = <http://yum.mariadb.org/10.2/centos7-amd64>
gpgkey=<https://yum.mariadb.org/RPM-GPG-KEY-MariaDB>
gpgcheck=1

After the file is in place, install MariaDB with:

sudo yum install MariaDB-server MariaDB-client

If you haven't already accepted the MariaDB GPG key, you will be prompted to do so. See "[Installing MariaDB with yum](https://mariadb.com/kb/en/yum/)" for detailed information.
