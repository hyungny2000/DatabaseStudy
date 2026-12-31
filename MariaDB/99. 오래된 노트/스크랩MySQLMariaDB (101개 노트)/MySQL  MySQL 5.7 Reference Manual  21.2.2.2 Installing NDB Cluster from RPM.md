---
source: https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-linux-rpm.html
---
#### 21.2.2.2 Installing NDB Cluster from RPM

This section covers the steps necessary to install the correct executables for each type of NDB Cluster node using RPM packages supplied by Oracle beginning with NDB 7.5.4. For information about RPMs for previous versions of NDB Cluster, see [Installation using old-style RPMs (NDB 7.5.3 and earlier)](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-linux-rpm.html#mysql-cluster-install-linux-rpm-old).

As an alternative to the method described in this section, Oracle provides MySQL Repositories for NDB Cluster 7.5.6 and later that are compatible with many common Linux distributions. Two repostories, listed here, are available for RPM-based distributions:

		For distributions using **yum** or **dnf**, you can use the MySQL Yum Repository for NDB Cluster. See [_Installing MySQL NDB Cluster Using the Yum Repository_](https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/#repo-qg-yum-fresh-cluster-install), for instructions and additional information.
	

		For SLES, you can use the MySQL SLES Repository for NDB Cluster. See [_Installing MySQL NDB Cluster Using the SLES Repository_](https://dev.mysql.com/doc/mysql-sles-repo-quick-guide/en/#repo-qg-sles-fresh-cluster-install), for instructions and additional information.
	

RPMs are available for both 32-bit and 64-bit Linux platforms. The filenames for these RPMs use the following pattern:

    mysql-cluster-license-component-ver-rev.distro.arch.rpm
      
        license:= {commercial | community}
        
        component: {management-server | data-node | server | client | other—see text}
        
        ver: major.minor.release
        
        rev: major.minor
        
        distro: {el5 | el6 | el7 | sles12}
        
        arch: {i686 | x86_64}2468101214161820222426

_`license`_ indicates whether the RPM is part of a Commercial or Community release of NDB Cluster. In the remainder of this section, we assume for the examples that you are installing a Community release.

Possible values for _`component`_, with descriptions, can be found in the following table:

| Component | Description |
| --- | --- |
| `auto-installer` | NDB Cluster Auto Installer program; see [Section 21.2.1, “The NDB Cluster Auto-Installer”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-auto.html), for usage |
| `client` | MySQL and `NDB` client programs; includes [**mysql**](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) client, [**ndb_mgm**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgm.html) client, and other client tools |
| `common` | Character set and error message information needed by the MySQL server |
| `data-node` | [**ndbd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndbd.html) and [**ndbmtd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndbmtd.html) data node binaries |
| `devel` | Headers and library files needed for MySQL client development |
| `embedded` | Embedded MySQL server |
| `embedded-compat` | Backwards-compatible embedded MySQL server |
| `embedded-devel` | Header and library files for developing applications for embedded MySQL |
| `java` | JAR files needed for support of ClusterJ applications |
| `libs` | MySQL client libraries |
| `libs-compat` | Backwards-compatible MySQL client libraries |
| `management-server` | The NDB Cluster management server ([**ndb_mgmd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgmd.html)) |
| `memcached` | Files needed to support `ndbmemcache` |
| `ndbclient` | `NDB` client library for running NDB API and MGM API applications (`libndbclient`) |
| `ndbclient-devel` | Header and other files needed for developing NDB API and MGM API applications |
| `nodejs` | Files needed to set up Node.JS support for NDB Cluster |
| `server` | The MySQL server ([**mysqld**](https://dev.mysql.com/doc/refman/5.7/en/mysqld.html)) with `NDB` storage engine support included, and associated MySQL server programs |
| `test` | **mysqltest**, other MySQL test programs, and support files |

A single bundle (`.tar` file) of all NDB Cluster RPMs for a given platform and architecture is also available. The name of this file follows the pattern shown here:

    mysql-cluster-license-ver-rev.distro.arch.rpm-tar2

You can extract the individual RPM files from this file using **tar** or your preferred tool for extracting archives.

The components required to install the three major types of NDB Cluster nodes are given in the following list:

		_Management node_: `management-server`
	

		_Data node_: `data-node`
	
		_SQL node_: `server` and `common`
	

In addition, the `client` RPM should be installed to provide the [**ndb_mgm**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgm.html) management client on at least one management node. You may also wish to install it on SQL nodes, to have [**mysql**](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) and other MySQL client programs available on these. We discuss installation of nodes by type later in this section.

_`ver`_ represents the three-part `NDB` storage engine version number in 7.5._`x`_ format, shown as `7.5.9` in the examples. `rev` provides the RPM revision number in _`major`_._`minor`_ format. In the examples shown in this section, we use `1.1` for this value.

The _`distro`_ (Linux distribution) is one of `rhel5` (Oracle Linux 5, Red Hat Enterprise Linux 4 and 5), `el6` (Oracle Linux 6, Red Hat Enterprise Linux 6), `el7` (Oracle Linux 7, Red Hat Enterprise Linux 7), or `sles12` (SUSE Enterprise Linux 12). For the examples in this section, we assume that the host runs Oracle Linux 7, Red Hat Enterprise Linux 7, or the equivalent (`el7`).

_`arch`_ is `i686` for 32-bit RPMs and `x86_64` for 64-bit versions. In the examples shown here, we assume a 64-bit platform.

The NDB Cluster version number in the RPM file names (shown here as `7.5.9`) can vary according to the version which you are actually using. _It is very important that all of the Cluster RPMs to be installed have the same version number_. The architecture should also be appropriate to the machine on which the RPM is to be installed; in particular, you should keep in mind that 64-bit RPMs (`x86_64`) cannot be used with 32-bit operating systems (use `i686` for the latter).

**Data nodes.**  On a computer that is to host an NDB Cluster data node it is necessary to install only the `data-node` RPM. To do so, copy this RPM to the data node host, and run the following command as the system root user, replacing the name shown for the RPM as necessary to match that of the RPM downloaded from the MySQL web site:

    shell> rpm -Uhv mysql-cluster-community-data-node-7.5.9-1.1.el7.x86_64.rpm2

This installs the [**ndbd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndbd.html) and [**ndbmtd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndbmtd.html) data node binaries in `/usr/sbin`. Either of these can be used to run a data node process on this host.

**SQL nodes.**  Copy the `server` and `common` RPMs to each machine to be used for hosting an NDB Cluster SQL node (`server` requires `common`). Install the `server` RPM by executing the following command as the system root user, replacing the name shown for the RPM as necessary to match the name of the RPM downloaded from the MySQL web site:

    shell> rpm -Uhv mysql-cluster-community-server-7.5.9-1.1.el7.x86_64.rpm2

This installs the MySQL server binary ([**mysqld**](https://dev.mysql.com/doc/refman/5.7/en/mysqld.html)), with `NDB` storage engine support, in the `/usr/sbin` directory. It also installs all needed MySQL Server support files and useful MySQL server programs, including the [**mysql.server**](https://dev.mysql.com/doc/refman/5.7/en/mysql-server.html) and [**mysqld_safe**](https://dev.mysql.com/doc/refman/5.7/en/mysqld-safe.html) startup scripts (in `/usr/share/mysql` and `/usr/bin`, respectively). The RPM installer should take care of general configuration issues (such as creating the `mysql` user and group, if needed) automatically.

Important

You must use the versions of these RPMs released for NDB Cluster ; those released for the standard MySQL server do not provide support for the `NDB` storage engine.

To administer the SQL node (MySQL server), you should also install the `client` RPM, as shown here:

    shell> rpm -Uhv mysql-cluster-community-client-7.5.9-1.1.el7.x86_64.rpm2

This installs the [**mysql**](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) client and other MySQL client programs, such as [**mysqladmin**](https://dev.mysql.com/doc/refman/5.7/en/mysqladmin.html) and [**mysqldump**](https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html), to `/usr/bin`.

**Management nodes.**  To install the NDB Cluster management server, it is necessary only to use the `management-server` RPM. Copy this RPM to the computer intended to host the management node, and then install it by running the following command as the system root user (replace the name shown for the RPM as necessary to match that of the `management-server` RPM downloaded from the MySQL web site):

    shell> rpm -Uhv mysql-cluster-commercial-management-server-7.5.9-1.1.el7.x86_64.rpm2

This RPM installs the management server binary [**ndb_mgmd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgmd.html) in the `/usr/sbin` directory. While this is the only program actually required for running a management node, it is also a good idea to have the [**ndb_mgm**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgm.html) NDB Cluster management client available as well. You can obtain this program, as well as other `NDB` client programs such as [**ndb_desc**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-desc.html) and [**ndb_config**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-config.html), by installing the `client` RPM as described previously.

Note

Previously, [**ndb_mgm**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgm.html) was installed by the same RPM used to install the management server. In NDB 7.5.4 and later, all `NDB` client programs are obtained from the same `client` RPM that installs [**mysql**](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) and other MySQL clients.

See [Section 2.5.5, “Installing MySQL on Linux Using RPM Packages from Oracle”](https://dev.mysql.com/doc/refman/5.7/en/linux-installation-rpm.html), for general information about installing MySQL using RPMs supplied by Oracle.

After installing from RPM, you still need to configure the cluster; see [Section 21.2.4, “Initial Configuration of NDB Cluster”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-configuration.html), for the relevant information.

**Installation using old-style RPMs (NDB 7.5.3 and earlier).**  _The information in the remainder of this section applies only to NDB 7.5.3 and earlier_, and provides the steps necessary to install the correct executables for each type of NDB Cluster node using “old-style” RPM packages as supplied by Oracle prior to NDB 7.5.4. The filenames for these “old-style” RPMs use the following pattern:

    MySQL-Cluster-component-producttype-ndbversion-revision.distribution.architecture.rpm
    
    component:= {server | client [| other]}
    
    producttype:= {gpl | advanced}
    
    ndbversion:= major.minor.release
    
    distribution:= {sles11 | rhel5 | el6}
    
    architecture:= {i386 | x86_64}246810121416182022

The _`component`_ can be `server` or `client`. (Other values are possible, but since only the `server` and `client` components are required for a working NDB Cluster installation, we do not discuss them here.) The _`producttype`_ for Community RPMs downloaded from <http://dev.mysql.com/downloads/cluster/> is always `gpl`; `advanced` is used to indicate commercial releases. _`ndbversion`_ represents the three-part `NDB` storage engine version number in 7.5._`x`_ format; we use `7.5.3` throughout the rest of this section. The RPM _`revision`_ is shown as `1` in the examples following. The _`distribution`_ can be one of `sles11` (SUSE Enterprise Linux 11), `rhel5` (Oracle Linux 5, Red Hat Enterprise Linux 4 and 5), or `el6` (Oracle Linux 6, Red Hat Enterprise Linux 6). The _`architecture`_ is `i386` for 32-bit RPMs and `x86_64` for 64-bit versions.

For an NDB Cluster, one and possibly two RPMs are required:

		The `server` RPM (for example, `MySQL-Cluster-server-gpl-7.5.3-1.sles11.i386.rpm`), which supplies the core files needed to run a MySQL Server with [`NDBCLUSTER`](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster.html) storage engine support (that is, as an NDB Cluster SQL node) as well as all NDB Cluster executables, including the management node, data node, and [**ndb_mgm**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgm.html) client binaries. This RPM is always required for installing NDB Cluster.
	

		If you do not have your own client application capable of administering a MySQL server, you should also obtain and install the `client` RPM (for example, `MySQL-Cluster-client-gpl-7.5.3-1.sles11.i386.rpm`), which supplies the [**mysql**](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) client
	

_It is very important that all of the Cluster RPMs to be installed have the same version number_. The _`architecture`_ designation should also be appropriate to the machine on which the RPM is to be installed; in particular, you should keep in mind that 64-bit RPMs cannot be used with 32-bit operating systems.

**Data nodes.**  On a computer that is to host a cluster data node it is necessary to install only the `server` RPM. To do so, copy this RPM to the data node host, and run the following command as the system root user, replacing the name shown for the RPM as necessary to match that of the RPM downloaded from the MySQL web site:

    shell> rpm -Uhv MySQL-Cluster-server-gpl-7.3.20-1.sles11.i386.rpm2

Although this installs all NDB Cluster binaries, only the program [**ndbd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndbd.html) or [**ndbmtd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndbmtd.html) (both in `/usr/sbin`) is actually needed to run an NDB Cluster data node.

**SQL nodes.**  On each machine to be used for hosting a cluster SQL node, install the `server` RPM by executing the following command as the system root user, replacing the name shown for the RPM as necessary to match the name of the RPM downloaded from the MySQL web site:

    shell> rpm -Uhv MySQL-Cluster-server-gpl-7.3.20-1.sles11.i386.rpm2

This installs the MySQL server binary ([**mysqld**](https://dev.mysql.com/doc/refman/5.7/en/mysqld.html)) with [`NDB`](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster.html) storage engine support in the `/usr/sbin` directory, as well as all needed MySQL Server support files. It also installs the [**mysql.server**](https://dev.mysql.com/doc/refman/5.7/en/mysql-server.html) and [**mysqld_safe**](https://dev.mysql.com/doc/refman/5.7/en/mysqld-safe.html) startup scripts (in `/usr/share/mysql` and `/usr/bin`, respectively). The RPM installer should take care of general configuration issues (such as creating the `mysql` user and group, if needed) automatically.

To administer the SQL node (MySQL server), you should also install the `client` RPM, as shown here:

    shell> rpm -Uhv MySQL-Cluster-client-gpl-7.5.3-1.sles11.i386.rpm2

This installs the [**mysql**](https://dev.mysql.com/doc/refman/5.7/en/mysql.html) client program.

**Management nodes.**  To install the NDB Cluster management server, it is necessary only to use the `server` RPM. Copy this RPM to the computer intended to host the management node, and then install it by running the following command as the system root user (replace the name shown for the RPM as necessary to match that of the `server` RPM downloaded from the MySQL web site):

    shell> rpm -Uhv MySQL-Cluster-server-gpl-7.5.3-1.sles11.i386.rpm2

Although this RPM installs many other files, only the management server binary [**ndb_mgmd**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgmd.html) (in the `/usr/sbin` directory) is actually required for running a management node. The `server` RPM also installs [**ndb_mgm**](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-programs-ndb-mgm.html), the [`NDB`](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster.html) management client.

See [Section 2.5.5, “Installing MySQL on Linux Using RPM Packages from Oracle”](https://dev.mysql.com/doc/refman/5.7/en/linux-installation-rpm.html), for general information about installing MySQL using RPMs supplied by Oracle. See [Section 21.2.4, “Initial Configuration of NDB Cluster”](https://dev.mysql.com/doc/refman/5.7/en/mysql-cluster-install-configuration.html), for information about required post-installation configuration.
