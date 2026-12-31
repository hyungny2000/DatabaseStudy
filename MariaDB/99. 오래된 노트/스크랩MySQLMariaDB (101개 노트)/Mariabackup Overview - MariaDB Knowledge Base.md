---
source: https://mariadb.com/kb/en/library/mariabackup-overview/
---
# Mariabackup Overview

##### MariaDB starting with [10.1.23](https://mariadb.com/kb/en/mariadb-10123-release-notes/)

Mariabackup was first released in [MariaDB 10.1.23](https://mariadb.com/kb/en/mariadb-10123-release-notes/) and [MariaDB 10.2.7](https://mariadb.com/kb/en/mariadb-1027-release-notes/). It was first released as GA in [MariaDB 10.1.26](https://mariadb.com/kb/en/mariadb-10126-release-notes/) and [MariaDB 10.2.10](https://mariadb.com/kb/en/mariadb-10210-release-notes/).

**Mariabackup** is an open source tool provided by MariaDB for performing physical online backups of [InnoDB](https://mariadb.com/kb/en/innodb/), [Aria](https://mariadb.com/kb/en/aria/) and [MyISAM](https://mariadb.com/kb/en/myisam/) tables. For InnoDB, “hot online” backups are possible. It was originally forked from [Percona XtraBackup](https://mariadb.com/kb/en/backup-restore-and-import-clients-percona-xtrabackup/) 2.3.8. It is available on Linux and Windows.

### Contents

1. [Backup Support for MariaDB-Exclusive Features](https://mariadb.com/kb/en/library/mariabackup-overview/#backup-support-for-mariadb-exclusive-features)

1. [Supported Features](https://mariadb.com/kb/en/library/mariabackup-overview/#supported-features)

1. [Supported Features in MariaDB Enterprise Backup](https://mariadb.com/kb/en/library/mariabackup-overview/#supported-features-in-mariadb-enterprise-backup)

- [Differences Compared to Percona XtraBackup](https://mariadb.com/kb/en/library/mariabackup-overview/#differences-compared-to-percona-xtrabackup)

1. [Difference in Versioning Schemes](https://mariadb.com/kb/en/library/mariabackup-overview/#difference-in-versioning-schemes)

- [Compatibility of Mariabackup Releases with MariaDB Server Releases](https://mariadb.com/kb/en/library/mariabackup-overview/#compatibility-of-mariabackup-releases-with-mariadb-server-releases)
- [Installing Mariabackup](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-mariabackup)

1. [Installing on Linux](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-on-linux)

1. [Installing with a Package Manager](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-with-a-package-manager)

1. [Installing with yum/dnf](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-with-yumdnf)

- [Installing with apt-get](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-with-apt-get)
- [Installing with zypper](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-with-zypper)
- [Installing on Windows](https://mariadb.com/kb/en/library/mariabackup-overview/#installing-on-windows)
- [Using Mariabackup](https://mariadb.com/kb/en/library/mariabackup-overview/#using-mariabackup)
	1. [Options](https://mariadb.com/kb/en/library/mariabackup-overview/#options)
	2. [Option Files](https://mariadb.com/kb/en/library/mariabackup-overview/#option-files)
		1. [Server Option Groups](https://mariadb.com/kb/en/library/mariabackup-overview/#server-option-groups)
		2. [Client Option Groups](https://mariadb.com/kb/en/library/mariabackup-overview/#client-option-groups)
	3. [Authentication and Privileges](https://mariadb.com/kb/en/library/mariabackup-overview/#authentication-and-privileges)
	4. [File System Permissions](https://mariadb.com/kb/en/library/mariabackup-overview/#file-system-permissions)
	5. [Using Mariabackup with Data-at-Rest Encryption](https://mariadb.com/kb/en/library/mariabackup-overview/#using-mariabackup-with-data-at-rest-encryption)
	6. [Using Mariabackup for Galera SSTs](https://mariadb.com/kb/en/library/mariabackup-overview/#using-mariabackup-for-galera-ssts)
- [Files Backed up by Mariabackup](https://mariadb.com/kb/en/library/mariabackup-overview/#files-backed-up-by-mariabackup)
- [Files Created by Mariabackup](https://mariadb.com/kb/en/library/mariabackup-overview/#files-created-by-mariabackup)
- [Known Issues](https://mariadb.com/kb/en/library/mariabackup-overview/#known-issues)
	1. [Unsupported Server Option Groups](https://mariadb.com/kb/en/library/mariabackup-overview/#unsupported-server-option-groups)
	2. [No Default Datadir](https://mariadb.com/kb/en/library/mariabackup-overview/#no-default-datadir)
	3. [Concurrent DDL and Backup Issues](https://mariadb.com/kb/en/library/mariabackup-overview/#concurrent-ddl-and-backup-issues)
	4. [Manual Restore with Pre-existing InnoDB Redo Log files](https://mariadb.com/kb/en/library/mariabackup-overview/#manual-restore-with-pre-existing-innodb-redo-log-files)
	5. [Too Many Open Files](https://mariadb.com/kb/en/library/mariabackup-overview/#too-many-open-files)
- [Versions](https://mariadb.com/kb/en/library/mariabackup-overview/#versions)
- [See Also](https://mariadb.com/kb/en/library/mariabackup-overview/#see-also)

## Backup Support for MariaDB-Exclusive Features

[MariaDB 10.1](https://mariadb.com/kb/en/what-is-mariadb-101/) introduced features that are exclusive to MariaDB, such as [InnoDB Page Compression](https://mariadb.com/kb/en/library/mariabackup-overview/InnoDB_compression) and [Data-at-Rest Encryption](https://mariadb.com/kb/en/data-at-rest-encryption/). These exclusive features have been very popular with MariaDB users. However, existing backup solutions from the MySQL ecosystem, such as [Percona XtraBackup](https://mariadb.com/kb/en/backup-restore-and-import-clients-percona-xtrabackup/), did not support full backup capability for these features.

To address the needs of our users, we decided to develop a backup solution that would fully support these popular MariaDB-exclusive features. We did this by creating Mariabackup, which is based on the well-known and commonly used backup tool called [Percona XtraBackup](https://mariadb.com/kb/en/backup-restore-and-import-clients-percona-xtrabackup/). Mariabackup was originally extended from version 2.3.8.

### Supported Features

Mariabackup supports all of the main features of [Percona XtraBackup](https://mariadb.com/kb/en/backup-restore-and-import-clients-percona-xtrabackup/) 2.3.8, plus:

- Backup/Restore of tables using [Data-at-Rest Encryption](https://mariadb.com/kb/en/data-at-rest-encryption/).
- Backup/Restore of tables using [InnoDB Page Compression](https://mariadb.com/kb/en/library/mariabackup-overview/InnoDB_compression).
- [mariabackup SST method](https://mariadb.com/kb/en/mariabackup-sst-method/) with Galera Cluster.
- Microsoft Windows support.
- Backup/Restore of tables using the [MyRocks](https://mariadb.com/kb/en/myrocks/) storage engine starting with [MariaDB 10.2.16](https://mariadb.com/kb/en/mariadb-10216-release-notes/) and [MariaDB 10.3.8](https://mariadb.com/kb/en/mariadb-1038-release-notes/). See [Files Backed up by Mariabackup: MyRocks Data Files](https://mariadb.com/kb/en/files-backed-up-by-mariabackup/#myrocks-data-files) for more information.

#### Supported Features in MariaDB Enterprise Backup

[MariaDB Enterprise Backup](https://mariadb.com/docs/usage/mariadb-enterprise-backup/) supports some additional features, such as:

- This relies on the usage of `[BACKUP STAGE](https://mariadb.com/kb/en/backup-stage/)` commands and DDL logging.
- This includes no locking during the copy phase of `[ALTER TABLE](https://mariadb.com/kb/en/alter-table/)` statements, which tends to be the longest phase of these statements.

- Provides optimal backup support for all storage engines that store things on local disk.

### Differences Compared to Percona XtraBackup

- Percona XtraBackup copies its [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) files to the file `xtrabackup_logfile`, while Mariabackup uses the file `[ib_logfile0](https://mariadb.com/kb/en/files-created-by-mariabackup/#ib_logfile0)`.

- Percona XtraBackup's [libgcrypt-based encryption of backups](https://www.percona.com/doc/percona-xtrabackup/2.3/backup_scenarios/encrypted_backup.html) is not supported by Mariabackup.

- There is no symbolic link from `mariabackup` to `[innobackupex](https://www.percona.com/doc/percona-xtrabackup/2.3/innobackupex/innobackupex_option_reference.html)`, as there is for `[xtrabackup](https://www.percona.com/doc/percona-xtrabackup/2.3/xtrabackup_bin/xbk_option_reference.html)`. Instead, `mariabackup` has the `[--innobackupex](https://mariadb.com/kb/en/mariabackup-options/#-innobackupex)` command-line option to enable innobackupex-compatible options.

- The `[--compact](https://www.percona.com/doc/percona-xtrabackup/2.3/xtrabackup_bin/xbk_option_reference.html#cmdoption-xtrabackup-compact)` and `[--rebuild_indexes](https://www.percona.com/doc/percona-xtrabackup/2.3/xtrabackup_bin/xbk_option_reference.html#cmdoption-xtrabackup-rebuild-indexes)` options are not supported.

- Support for `[--stream=tar](https://www.percona.com/doc/percona-xtrabackup/2.3/howtos/recipes_ibkx_stream.html)` was removed from Mariabackup in [MariaDB 10.1.24](https://mariadb.com/kb/en/mariadb-10124-release-notes/).

- The `[xbstream](https://www.percona.com/doc/percona-xtrabackup/2.3/xbstream/xbstream.html)` utility has been renamed to `mbstream`. However, to select this output format when creating a backup, Mariabackup's `[--stream](https://mariadb.com/kb/en/mariabackup-options/#-stream)` option still expects the `xbstream` value.

- Mariabackup does not support [lockless binlog](https://www.percona.com/doc/percona-xtrabackup/2.3/advanced/lockless_bin-log.html).

#### Difference in Versioning Schemes

Each Percona XtraBackup release has two version numbers--the Percona XtraBackup version number and the version number of the MySQL Server release that it is based on. For example:

xtrabackup version 2.2.8 based on MySQL server 5.6.22

Each Mariabackup release only has one version number, and it is the same as the version number of the MariaDB Server release that it is based on. For example:

mariabackup based on MariaDB server 10.2.15-MariaDB Linux (x86_64)

See [Compatibility of Mariabackup Releases with MariaDB Server Releases](https://mariadb.com/kb/en/library/mariabackup-overview/#compatibility-of-mariabackup-releases-with-mariadb-server-releases) for more information on Mariabackup versions.

## Compatibility of Mariabackup Releases with MariaDB Server Releases

A MariaDB Server version can often be backed up with most other Mariabackup releases in the same release series. For example, [MariaDB 10.2.21](https://mariadb.com/kb/en/mariadb-10221-release-notes/) and [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/) are both in the [MariaDB 10.2](https://mariadb.com/kb/en/what-is-mariadb-102/) release series, so MariaDB Server from [MariaDB 10.2.21](https://mariadb.com/kb/en/mariadb-10221-release-notes/) could be backed up by Mariabackup from [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), or vice versa.

However, occasionally, a MariaDB Server or Mariabackup release will include bug fixes that will break compatibility with previous releases. For example, the fix for [MDEV-13564](https://jira.mariadb.org/browse/MDEV-13564) changed the [InnoDB redo log](https://mariadb.com/kb/en/innodb-redo-log/) format in [MariaDB 10.2.19](https://mariadb.com/kb/en/mariadb-10219-release-notes/) which broke compatibility with previous releases. To be safest, a MariaDB Server release should generally be backed up with the Mariabackup release that has the same version number.

Mariabackup from [MariaDB 10.1](https://mariadb.com/kb/en/what-is-mariadb-101/) releases may also be able to back up MariaDB Server from [MariaDB 5.5](https://mariadb.com/kb/en/what-is-mariadb-55/) and [MariaDB 10.0](https://mariadb.com/kb/en/what-is-mariadb-100/) releases in many cases. However, this is not fully supported. See [MDEV-14936](https://jira.mariadb.org/browse/MDEV-14936) for more information.

## Installing Mariabackup

### Installing on Linux

The `mariabackup` executable is included in [binary tarballs](https://mariadb.com/kb/en/installing-mariadb-binary-tarballs/) on Linux.

#### Installing with a Package Manager

Mariabackup can also be installed via a package manager on Linux. In order to do so, your system needs to be configured to install from one of the MariaDB repositories.

You can configure your package manager to install it from MariaDB Corporation's MariaDB Package Repository by using the [MariaDB Package Repository setup script](https://mariadb.com/kb/en/mariadb-package-repository-setup-and-usage/).

You can also configure your package manager to install it from MariaDB Foundation's MariaDB Repository by using the [MariaDB Repository Configuration Tool](https://downloads.mariadb.org/mariadb/repositories/).

##### Installing with yum/dnf

On RHEL, CentOS, Fedora, and other similar Linux distributions, it is highly recommended to install the relevant [RPM package](https://mariadb.com/kb/en/rpm/) from MariaDB's repository using `[yum](https://mariadb.com/kb/en/yum/)` or `[dnf](https://en.wikipedia.org/wiki/DNF_(software))`. Starting with RHEL 8 and Fedora 22, `yum` has been replaced by `dnf`, which is the next major version of `yum`. However, `yum` commands still work on many systems that use `dnf`. For example:

sudo yum install MariaDB-backup

##### Installing with apt-get

On Debian, Ubuntu, and other similar Linux distributions, it is highly recommended to install the relevant [DEB package](https://mariadb.com/kb/en/installing-mariadb-deb-files/) from MariaDB's repository using `[apt-get](https://wiki.debian.org/apt-get)`. For example:

sudo apt-get install mariadb-backup

##### Installing with zypper

On SLES, OpenSUSE, and other similar Linux distributions, it is highly recommended to install the relevant [RPM package](https://mariadb.com/kb/en/rpm/) from MariaDB's repository using `[zypper](https://mariadb.com/kb/en/installing-mariadb-with-zypper/)`. For example:

sudo zypper install MariaDB-backup

### Installing on Windows

The `mariabackup` executable is included in [MSI](https://mariadb.com/kb/en/installing-mariadb-msi-packages-on-windows/) and [ZIP](https://mariadb.com/kb/en/installing-mariadb-windows-zip-packages/) packages on Windows.

When using the [Windows MSI installer](https://mariadb.com/kb/en/installing-mariadb-msi-packages-on-windows/), `mariabackup` can be installed by selecting _Backup utilities_:

![[unknown_filename.png|509]]

## Using Mariabackup

The command to use `mariabackup` and the general syntax is:

mariabackup <options>

For in-depth explanations on how to use Mariabackup, see:

- [Full Backup and Restore with Mariabackup](https://mariadb.com/kb/en/full-backup-and-restore-with-mariabackup/)
- [Incremental Backup and Restore with Mariabackup](https://mariadb.com/kb/en/incremental-backup-and-restore-with-mariabackup/)
- [Partial Backup and Restore with Mariabackup](https://mariadb.com/kb/en/partial-backup-and-restore-with-mariabackup/)
- [Restoring Individual Tables and Partitions with Mariabackup](https://mariadb.com/kb/en/restoring-individual-tables-and-partitions-with-mariabackup/)
- [Setting up a Replication Slave with Mariabackup](https://mariadb.com/kb/en/setting-up-a-replication-slave-with-mariabackup/)
- [Using Encryption and Compression Tools With Mariabackup](https://mariadb.com/kb/en/using-encryption-and-compression-tools-with-mariabackup/)

### Options

Options supported by Mariabackup can be found [here](https://mariadb.com/kb/en/mariabackup-options/).

`mariabackup` will currently silently ignore unknown command-line options, so be extra careful about accidentally including typos in options or accidentally using options from later `mariabackup` versions. The reason for this is that `mariabackup` currently treats command-line options and options from [option files](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/) equivalently. When it reads from these [option files](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/), it has to read a lot of options from the [server option groups](https://mariadb.com/kb/en/library/mariabackup-overview/#server-option-groups) read by `[mysqld](https://mariadb.com/kb/en/mysqld-options/)`. However, `mariabackup` does not know about many of the options that it normally reads in these option groups. If `mariabackup` raised an error or warning when it encountered an unknown option, then this process would generate a large amount of log messages under normal use. Therefore, `mariabackup` is designed to silently ignore the unknown options instead. See [MDEV-18215](https://jira.mariadb.org/browse/MDEV-18215) about that.

### Option Files

In addition to reading options from the command-line, Mariabackup can also read options from [option files](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/).

The following options relate to how MariaDB command-line tools handles option files. They must be given as the first argument on the command-line:

| Option | Description |
| --- | --- |
| `--print-defaults` | Print the program argument list and exit. |
| `--no-defaults` | Don't read default options from any option file. |
| `--defaults-file=#` | Only read default options from the given option file. |
| `--defaults-extra-file=#` | Read this file after the global files are read. |
| `--defaults-group-suffix=#` | In addition to the default option groups, also read option groups with this suffix. |

#### Server Option Groups

Mariabackup reads server options from the following [option groups](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/#option-groups) from [option files](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/):

| Group | Description |
| --- | --- |
| `[mariabackup]` | Options read by Mariabackup and [Percona XtraBackup](https://mariadb.com/kb/en/percona-xtrabackup-overview/). Available starting with [MariaDB 10.1.31](https://mariadb.com/kb/en/mariadb-10131-release-notes/) and [MariaDB 10.2.13](https://mariadb.com/kb/en/mariadb-10213-release-notes/). |
| `[xtrabackup]` | Options read by Mariabackup and [Percona XtraBackup](https://mariadb.com/kb/en/percona-xtrabackup-overview/). |
| `[server]` | Options read by MariaDB Server. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[mysqld]` | Options read by `mysqld`, which includes both MariaDB Server and MySQL Server. |
| `[mysqld-X.Y]` | Options read by a specific version of `mysqld`, which includes both MariaDB Server and MySQL Server. For example, `[mysqld-10.4]`. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[mariadb]` | Options read by MariaDB Server. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[mariadb-X.Y]` | Options read by a specific version of MariaDB Server. For example, `[mariadb-10.4]`. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[client-server]` | Options read by all MariaDB [client programs](https://mariadb.com/kb/en/clients-utilities/) and the MariaDB Server. This is useful for options like socket and port, which is common between the server and the clients. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[galera]` | Options read by MariaDB Server, but only if it is compiled with [Galera Cluster](https://mariadb.com/kb/en/galera/) support. In [MariaDB 10.1](https://mariadb.com/kb/en/what-is-mariadb-101/) and later, all builds on Linux are compiled with [Galera Cluster](https://mariadb.com/kb/en/galera/) support. When using one of these builds, options from this option group are read even if the [Galera Cluster](https://mariadb.com/kb/en/galera/) functionality is not enabled. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/) on systems compiled with [Galera Cluster](https://mariadb.com/kb/en/galera/) support. |

Mariabackup doesn't currently support the `[mariadbd]` and `[mariadbd-X.Y]` server option groups. See [MDEV-21298](https://jira.mariadb.org/browse/MDEV-21298) for more information.

Mariabackup doesn't currently support the `[mariadb-backup]` server option group. See [MDEV-21301](https://jira.mariadb.org/browse/MDEV-21301) for more information.

#### Client Option Groups

Mariabackup reads client options from the following [option groups](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/#option-groups) from [option files](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/):

| Group | Description |
| --- | --- |
| `[mariabackup]` | Options read by Mariabackup and [Percona XtraBackup](https://mariadb.com/kb/en/percona-xtrabackup-overview/). Available starting with [MariaDB 10.1.31](https://mariadb.com/kb/en/mariadb-10131-release-notes/) and [MariaDB 10.2.13](https://mariadb.com/kb/en/mariadb-10213-release-notes/). |
| `[xtrabackup]` | Options read by Mariabackup and [Percona XtraBackup](https://mariadb.com/kb/en/percona-xtrabackup-overview/). |
| `[client]` | Options read by all MariaDB and MySQL [client programs](https://mariadb.com/kb/en/clients-utilities/), which includes both MariaDB and MySQL clients. For example, `mysqldump`. |
| `[client-server]` | Options read by all MariaDB [client programs](https://mariadb.com/kb/en/clients-utilities/) and the MariaDB Server. This is useful for options like socket and port, which is common between the server and the clients. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[client-mariadb]` | Options read by all MariaDB [client programs](https://mariadb.com/kb/en/clients-utilities/). Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |

Mariabackup doesn't currently support the `[mariadb-backup]` client option group. See [MDEV-21301](https://jira.mariadb.org/browse/MDEV-21301) for more information.

### Authentication and Privileges

Mariabackup needs to authenticate with the database server when it performs a backup operation (i.e. when the `[--backup](https://mariadb.com/kb/en/mariabackup-options/#-backup)` option is specified). For most use cases, the user account that performs the backup needs to have the `RELOAD` , `PROCESS`, `LOCK TABLES` and `REPLICATION CLIENT` [global privileges](https://mariadb.com/kb/en/grant/#global-privileges) on the database server. For example:

**CREATE** **USER** 'mariabackup'@'localhost' IDENTIFIED **BY** 'mypassword';
**GRANT** RELOAD, PROCESS, **LOCK** TABLES, REPLICATION CLIENT **ON** \*.\* **TO** 'mariabackup'@'localhost';

If your database server is also using the [MyRocks](https://mariadb.com/kb/en/myrocks/) storage engine, then the user account that performs the backup will also need the `SUPER` [global privilege](https://mariadb.com/kb/en/grant/#global-privileges). This is because Mariabackup creates a checkpoint of this data by setting the `[rocksdb_create_checkpoint](https://mariadb.com/kb/en/myrocks-system-variables/#rocksdb_create_checkpoint)` system variable, which requires this privilege. See [MDEV-20577](https://jira.mariadb.org/browse/MDEV-20577) for more information.

To use the `[--history](https://mariadb.com/kb/en/mariabackup-options/#-history)` option, the backup user also needs to have the following privileges granted:

**GRANT** **CREATE** **ON** PERCONA_SCHEMA.\* **TO** 'mariabackup'@'localhost';
**GRANT** **INSERT** **ON** PERCONA_SCHEMA.\* **TO** 'mariabackup'@'localhost';

The user account information can be specified with the `[--user](https://mariadb.com/kb/en/mariabackup-options/#-user)` and `[--password](https://mariadb.com/kb/en/mariabackup-options/#-p-password)` command-line options. For example:

$ mariabackup --backup \\
   --target-dir=/var/mariadb/backup/ \\
   --user=mariabackup --password=mypassword

The user account information can also be specified in a supported [client option group](https://mariadb.com/kb/en/library/mariabackup-overview/#client-option-groups) in an [option file](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/). For example:

\[mariabackup\]
user=mariabackup
password=mypassword

Mariabackup does not need to authenticate with the database server when preparing or restoring a backup.

### File System Permissions

Mariabackup has to read MariaDB's files from the file system. Therefore, when you run Mariabackup as a specific operating system user, you should ensure that user account has sufficient permissions to read those files.

If you are using Linux and if you installed MariaDB with a package manager, then MariaDB's files will probably be owned by the `mysql` user and the `mysql` group.

### Using Mariabackup with Data-at-Rest Encryption

Mariabackup supports [Data-at-Rest Encryption](https://mariadb.com/kb/en/data-at-rest-encryption/).

Mariabackup will query the server to determine which [key management and encryption plugin](https://mariadb.com/kb/en/encryption-key-management/) is being used, and then it will load that plugin itself, which means that Mariabackup needs to be able to load the key management and encryption plugin's shared library.

Mariabackup will also query the server to determine which [encryption keys](https://mariadb.com/kb/en/encryption-key-management/#using-multiple-encryption-keys) it needs to use.

In other words, Mariabackup is able to figure out a lot of encryption-related information on its own, so normally one doesn't need to provide any extra options to backup or restore encrypted tables.

Mariabackup backs up encrypted and unencrypted tables as they are on the original server. If a table is encrypted, then the table will remain encrypted in the backup. Similarly, if a table is unencrypted, then the table will remain unencrypted in the backup.

The primary reason that Mariabackup needs to be able to encrypt and decrypt data is that it needs to apply [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) records to make the data consistent when the backup is prepared. As a consequence, Mariabackup does not perform many encryption or decryption operations when the backup is initially taken. MariaDB performs more encryption and decryption operations when the backup is prepared. This means that some encryption-related problems (such as using the wrong encryption keys) may not become apparent until the backup is prepared.

### Using Mariabackup for Galera SSTs

The `mariabackup` SST method uses the [Mariabackup](https://mariadb.com/kb/en/backup-restore-and-import-clients-mariadb-backup/) utility for performing SSTs. See [mariabackup SST method](https://mariadb.com/kb/en/mariabackup-sst-method/) for more information.

## Files Backed up by Mariabackup

Mariabackup backs up many different files in order to perform its backup operation. See [Files Backed up by Mariabackup](https://mariadb.com/kb/en/files-backed-up-by-mariabackup/) for a list of these files.

## Files Created by Mariabackup

Mariabackup creates several different types of files during the backup and prepare phases. See [Files Created by Mariabackup](https://mariadb.com/kb/en/files-created-by-mariabackup/) for a list of these files.

## Known Issues

### Unsupported Server Option Groups

Mariabackup doesn't currently support the `[mariadbd]` and `[mariadbd-X.Y]` server option groups. See [MDEV-21298](https://jira.mariadb.org/browse/MDEV-21298) for more information.

Mariabackup doesn't currently support the `[mariadb-backup]` server option group. See [MDEV-21301](https://jira.mariadb.org/browse/MDEV-21301) for more information.

Prior to [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/), Mariabackup doesn't read server options from all [option groups](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/#option-groups) supported by the server. In those versions, it only looks for server options in the following server option groups:

| Group | Description |
| --- | --- |
| `[xtrabackup]` | Options read by Percona XtraBackup and Mariabackup. |
| `[mariabackup]` | Options read by Percona XtraBackup and Mariabackup. Available starting with [MariaDB 10.1.31](https://mariadb.com/kb/en/mariadb-10131-release-notes/) and [MariaDB 10.2.13](https://mariadb.com/kb/en/mariadb-10213-release-notes/). |
| `[mysqld]` | Options read by `mysqld`, which includes both MariaDB Server and MySQL Server. |

Those versions do not read server options from the following option groups supported by the server:

| Group | Description |
| --- | --- |
| `[server]` | Options read by MariaDB Server. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[mysqld-X.Y]` | Options read by a specific version of `mysqld`, which includes both MariaDB Server and MySQL Server. For example, `[mysqld-5.5]` Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[mariadb]` | Options read by MariaDB Server. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[mariadb-X.Y]` | Options read by a specific version of MariaDB Server. For example, `[mariadb-10.3]` Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[client-server]` | Options read by all MariaDB [client programs](https://mariadb.com/kb/en/clients-utilities/) and the MariaDB Server. This is useful for options like socket and port, which is common between the server and the clients. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/). |
| `[galera]` | Options read by MariaDB Server, but only if it is compiled with [Galera Cluster](https://mariadb.com/kb/en/galera/) support. In [MariaDB 10.1](https://mariadb.com/kb/en/what-is-mariadb-101/) and later, all builds on Linux are compiled with [Galera Cluster](https://mariadb.com/kb/en/galera/) support. When using one of these builds, options from this option group are read even if the [Galera Cluster](https://mariadb.com/kb/en/galera/) functionality is not enabled. Available starting with [MariaDB 10.1.38](https://mariadb.com/kb/en/mariadb-10138-release-notes/), [MariaDB 10.2.22](https://mariadb.com/kb/en/mariadb-10222-release-notes/), and [MariaDB 10.3.13](https://mariadb.com/kb/en/mariadb-10313-release-notes/) on systems compiled with [Galera Cluster](https://mariadb.com/kb/en/galera/) support. |

See [MDEV-18347](https://jira.mariadb.org/browse/MDEV-18347) for more information.

### No Default Datadir

Prior to [MariaDB 10.1.36](https://mariadb.com/kb/en/mariadb-10136-release-notes/), [MariaDB 10.2.18](https://mariadb.com/kb/en/mariadb-10218-release-notes/), and [MariaDB 10.3.10](https://mariadb.com/kb/en/mariadb-10310-release-notes/), if you were performing a `[--copy-back](https://mariadb.com/kb/en/mariabackup-options/#-copy-back)` operation, and if you did not explicitly specify a value for the `[datadir](https://mariadb.com/kb/en/mariabackup-options/#datadir)` option either on the command line or one of the supported [server option groups](https://mariadb.com/kb/en/library/mariabackup-overview/#server-option-group) in an [option file](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/), then Mariabackup would not default to the server's default `datadir`. Instead, Mariabackup would fail with an error. For example:

Error: datadir must be specified.

The solution is to explicitly specify a value for the `[datadir](https://mariadb.com/kb/en/mariabackup-options/#datadir)` option either on the command line or in one of the supported [server option groups](https://mariadb.com/kb/en/library/mariabackup-overview/#server-option-groups) in an [option file](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/). For example:

\[mysqld\]
datadir=/var/lib/mysql

In [MariaDB 10.1.36](https://mariadb.com/kb/en/mariadb-10136-release-notes/), [MariaDB 10.2.18](https://mariadb.com/kb/en/mariadb-10218-release-notes/), and [MariaDB 10.3.10](https://mariadb.com/kb/en/mariadb-10310-release-notes/) and later, Mariabackup will default to the server's default `[datadir](https://mariadb.com/kb/en/server-system-variables/#datadir)` value.

See [MDEV-12956](https://jira.mariadb.org/browse/MDEV-12956) for more information.

### Concurrent DDL and Backup Issues

Prior to [MariaDB 10.2.19](https://mariadb.com/kb/en/mariadb-10219-release-notes/) and [MariaDB 10.3.10](https://mariadb.com/kb/en/mariadb-10310-release-notes/), if concurrent DDL was executed while the backup was taken, then that could cause various kinds of problems to occur.

One example is that if DDL caused any tablespace IDs to change (such as `[TRUNCATE TABLE](https://mariadb.com/kb/en/truncate-table/)` or `[RENAME TABLE](https://mariadb.com/kb/en/rename-table/)`), then that could cause the effected tables to be inconsistent in the backup. In this scenario, you might see errors about mismatched tablespace IDs when the backup is prepared.

For example, the errors might look like this:

2018-12-07 07:49:32 7f51b3184820  InnoDB: Error: table 'DB1/TAB_TEMP'
InnoDB: in InnoDB data dictionary has tablespace id 1355633,
InnoDB: but a tablespace with that id does not exist. There is
InnoDB: a tablespace of name DB1/TAB_TEMP and id 1354713, though. Have
InnoDB: you deleted or moved .ibd files?
InnoDB: Please refer to
InnoDB: http://dev.mysql.com/doc/refman/5.6/en/innodb-troubleshooting-datadict.html
InnoDB: for how to resolve the issue.

Or they might look like this:

2018-07-12 21:24:14 139666981324672 \[Note\] InnoDB: Ignoring data file 'db1/tab1.ibd' with space ID 200485, since the redo log references db1/tab1.ibd with space ID 200484.

Some of the problems related to concurrent DDL are described below.

Problems solved by setting `[--lock-ddl-per-table](https://mariadb.com/kb/en/mariabackup-options/#-lock-ddl-per-table)` (Mariabackup command-line option added in [MariaDB 10.2.9](https://mariadb.com/kb/en/mariadb-1029-release-notes/)):

- If a table is dropped during the backup, then it might still exists after the backup is prepared.
- If a table exists when the backup starts, but it is dropped before the backup copies it, then the tablespace file can't be copied, so the backup would fail.

Problems solved by setting `[innodb_log_optimize_ddl=OFF](https://mariadb.com/kb/en/innodb-system-variables/#innodb_log_optimize_ddl)` (MariaDB Server system variable added in [MariaDB 10.2.17](https://mariadb.com/kb/en/mariadb-10217-release-notes/):

- If the backup noticed concurrent DDL, then it might fail with "ALTER TABLE or OPTIMIZE TABLE was executed during backup".

Problems solved by `[innodb_safe_truncate=ON](https://mariadb.com/kb/en/innodb-system-variables/#innodb_safe_truncate)` (MariaDB Server system variable in [MariaDB 10.2.19](https://mariadb.com/kb/en/mariadb-10219-release-notes/)):

- If a table is created during the backup, then it might not exist in the backup after prepare.
- If a table is renamed during the backup after the tablespace file was copied, then the table may not exist after the backup is prepared.
- If a table is dropped and created under the same name during the backup after the tablespace file was copied, then the table will have the wrong tablespace ID when the backup is prepared.

Problems solved by other bug fixes:

- If `[--lock-ddl-per-table](https://mariadb.com/kb/en/mariabackup-options/#-lock-ddl-per-table)` is used and if a table is concurrently being dropped or renamed, then Mariabackup can fail to acquire the MDL lock.

These problems are only fixed in [MariaDB 10.2](https://mariadb.com/kb/en/what-is-mariadb-102/) and later, so it is not recommended to execute concurrent DDL when using Mariabackup with [MariaDB 10.1](https://mariadb.com/kb/en/what-is-mariadb-101/).

See [MDEV-13563](https://jira.mariadb.org/browse/MDEV-13563), [MDEV-13564](https://jira.mariadb.org/browse/MDEV-13564), [MDEV-16809](https://jira.mariadb.org/browse/MDEV-16809), and [MDEV-16791](https://jira.mariadb.org/browse/MDEV-16791) for more information.

### Manual Restore with Pre-existing InnoDB Redo Log files

Prior to [MariaDB 10.2.10](https://mariadb.com/kb/en/mariadb-10210-release-notes/), Mariabackup users could run into issues if they restored a backup by manually copying the files from the backup into the `[datadir](https://mariadb.com/kb/en/server-system-variables/#datadir)` while the directory still contained pre-existing [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) files. The backup itself did not contain [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) files with the traditional `ib_logfileN` file names, so the pre-existing log files would remain in the `[datadir](https://mariadb.com/kb/en/server-system-variables/#datadir)`. If the server were started with these pre-existing log files, then it could perform crash recovery with them, which could cause the database to become inconsistent or corrupt.

In these MariaDB versions, this problem could be avoided by not restoring the backup by manually copying the files and instead restoring the backup by using Mariabackup and providing the `[--copy-back](https://mariadb.com/kb/en/mariabackup-options/#-copy-back)` option, since Mariabackup deletes pre-existing [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) files from the `[datadir](https://mariadb.com/kb/en/server-system-variables/#datadir)` during the restore process.

In [MariaDB 10.2.10](https://mariadb.com/kb/en/mariadb-10210-release-notes/) and later, Mariabackup prevents this issue by creating an empty [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) file called `[ib_logfile0](https://mariadb.com/kb/en/files-created-by-mariabackup/#ib_logfile0)` as part of the `[--prepare](https://mariadb.com/kb/en/mariabackup-options/#-prepare)` stage. That way, if the backup is manually restored, any pre-existing [InnoDB redo log](https://mariadb.com/kb/en/xtradbinnodb-redo-log/) files would get overwritten by the empty one.

See [MDEV-13311](https://jira.mariadb.org/browse/MDEV-13311) for more information.

### Too Many Open Files

If Mariabackup uses more file descriptors than the system is configured to allow, then users can see errors like the following:

2019-02-12 09:48:38 7ffff7fdb820  InnoDB: Operating system error number 23 in a file operation.
InnoDB: Error number 23 means 'Too many open files in system'.
InnoDB: Some operating system error numbers are described at
InnoDB: http://dev.mysql.com/doc/refman/5.6/en/operating-system-error-codes.html
InnoDB: Error: could not open single-table tablespace file ./db1/tab1.ibd
InnoDB: We do not continue the crash recovery, because the table may become
InnoDB: corrupt if we cannot apply the log records in the InnoDB log to it.
InnoDB: To fix the problem and start mysqld:
InnoDB: 1) If there is a permission problem in the file and mysqld cannot
InnoDB: open the file, you should modify the permissions.
InnoDB: 2) If the table is not needed, or you can restore it from a backup,
InnoDB: then you can remove the .ibd file, and InnoDB will do a normal
InnoDB: crash recovery and ignore that table.
InnoDB: 3) If the file system or the disk is broken, and you cannot remove
InnoDB: the .ibd file, you can set innodb_force_recovery > 0 in my.cnf
InnoDB: and force InnoDB to continue crash recovery here.

Prior to [MariaDB 10.1.39](https://mariadb.com/kb/en/mariadb-10139-release-notes/), [MariaDB 10.2.24](https://mariadb.com/kb/en/mariadb-10224-release-notes/), and [MariaDB 10.3.14](https://mariadb.com/kb/en/mariadb-10314-release-notes/), Mariabackup would actually ignore the error and continue the backup. In some of those cases, Mariabackup would even report a successful completion of the backup to the user. In later versions, Mariabackup will properly throw an error and abort when this error is encountered. See [MDEV-19060](https://jira.mariadb.org/browse/MDEV-19060) for more information.

When this error is encountered, one solution is to explicitly specify a value for the `[open-files-limit](https://mariadb.com/kb/en/mariabackup-options/#-open-files-limit)` option either on the command line or in one of the supported [server option groups](https://mariadb.com/kb/en/library/mariabackup-overview/#server-option-groups) in an [option file](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/). For example:

\[mariabackup\]
open_files_limit=65535

An alternative solution is to set the soft and hard limits for the user account that runs Mariabackup by adding new limits to `[/etc/security/limits.conf](https://linux.die.net/man/5/limits.conf)`. For example, if Mariabackup is run by the `mysql` user, then you could add lines like the following:

mysql soft nofile 65535
mysql hard nofile 65535

After the system is rebooted, the above configuration should set new open file limits for the `mysql` user, and the user's `ulimit` output should look like the following:

$ ulimit -Sn
65535
$ ulimit -Hn
65535

## Versions

| Mariabackup/Server Version | Maturity |
| --- | --- |
| [MariaDB 10.2.10](https://mariadb.com/kb/en/mariadb-10210-release-notes/)+, [MariaDB 10.1.26](https://mariadb.com/kb/en/mariadb-10126-release-notes/)+ | Stable |
| [MariaDB 10.2.7](https://mariadb.com/kb/en/mariadb-1027-release-notes/)+, [MariaDB 10.1.25](https://mariadb.com/kb/en/mariadb-10125-release-notes/) | Beta |
| [MariaDB 10.1.23](https://mariadb.com/kb/en/mariadb-10123-release-notes/) | Alpha |

## See Also

- [mysqldump](https://mariadb.com/kb/en/mysqldump/)
- [MariaDB Enterprise backup](https://mariadb.com/docs/usage/mariadb-enterprise-backup/). An updated version of mariabackup.
- [Percona Xtrabackup 2.3 documentation](https://www.percona.com/doc/percona-xtrabackup/2.3/index.html/)

- [↑ Mariabackup ↑](https://mariadb.com/kb/en/mariadb-backup/)

- [Mariabackup Options →](https://mariadb.com/kb/en/mariabackup-options/)

## Comments

 
**Include Archived**

_5 days, 3 hours ago_ [SangJea Park](https://mariadb.com/kb/user/id/7877)
[Re: Mariabackup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_4314)

Is there a way to back up the binary log file and position when using the slave-info option?

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/4314/flag)

_1 year, 2 months ago_ [brian ryberg](https://mariadb.com/kb/user/id/6533)
[Re: Mariabackup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3578)

Would it be an idea to include information here: <https://mariadb.com/kb/en/library/mariabackup-overview/#installing-on-linux>

\- about the apparent fact that database needs to be restarted in order for it to re-read the information about mariabackup (does it also load libraries/plugins/mudules?) before it will work in any way?

( and maybe upgrade version informations? , there's a 10.2 now )

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3578/flag)

_1 year, 2 months ago_ [Vladislav Vaintroub](https://mariadb.com/kb/user/id/3528)
[Re: Mariabackup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3579)

Why would database need a restart? I can't find a compelling reason. Server is unaware about mariabackup, it can not detect its presence even.

As for upgrade information, mariabackup should match the version of the mysqld, ideally 100% . I hope it is automated by DEB and RPMs.

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3579/flag)

_1 year, 2 months ago_ [brian ryberg](https://mariadb.com/kb/user/id/6533)
[Re: Mariabackup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3580)

Well, I've just tried it. Installing mariabackup on a galera cluster to switch from rsync to mariabackup for non-blocking SST. (Ubuntu , [MariaDB 10.2.18](https://mariadb.com/kb/en/mariadb-10218-release-notes/)) node1 running mariadb node2 running mariadb node3 running mariadb Galera working fine.

Then stop node2 and node3

Install mariadb on all 3 nodes, while node1 is running. (Incl changing my.cnf and the required wsrep_sst_method/ ...\_auth on all 3 nodes) Try to start node2, and see SST fail miserably. Node1 is unable to read swrep_sst_auth and sst_method is still set to rsync. It doesn't help changing wsrep_sst_method online on node1, SST still fails.

Restart of node1, makes it aware of mariabackup sst settings and SST succeeds.

That's why I claim it requires restart,but I'd love to hear where I might assume wrong or forget an important detail ;) ?

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3580/flag)

_1 year, 2 months ago_ [brian ryberg](https://mariadb.com/kb/user/id/6533)
[Re: Mariabackup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3587)

I am wrong. It WILL work also with Galera, aithout restarting any online databases.

My error was that I overlooked the simple task of setting \*both\* wsrep_auth AND wsrep_method on the DONOR (And on JOINER I guess, in config file(s))

So: DONOR-MYSQL> SET GLOBAL WSREP_AUTH="username:password" DONOR-MYSQL> SET GLOBAL WSREP_METHOD="maribackup"

Start mariadb on the JOINER node that needs SST running non-blocking. It works fine.

My bad!

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3587/flag)

_1 year, 2 months ago_ [Vladislav Vaintroub](https://mariadb.com/kb/user/id/3528)
[Re: Mariabackup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3581)

I'm talking in terms of general backup, you're talking about Galera, nodes, SST , which I do not know at all. Sorry.

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3581/flag)

_2 years, 1 month ago_ [nullart](https://mariadb.com/kb/user/id/5459)
[Re: MariaDB Backup Overview](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3084)

Hi,

I created a mariabackup scripts based on xtrabackup since I couldn't find any backup scripts specific to mariadb.

<https://github.com/nullart/debian-ubuntu-mariadb-backup>

cheers!

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3084/flag)

_2 years, 4 months ago_ [JF D](https://mariadb.com/kb/user/id/5345)
[mbstream](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_2969)

MariaDB includes a binary named mbstream which is a copy of Percona XtraBackup xbstream that can be used to extract backup that were created using the --stream=xbstream option.

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/2969/flag)

_11 months, 3 weeks ago_ [Wagner Bianchi](https://mariadb.com/kb/user/id/5026)
[Re: mbstream](https://mariadb.com/kb/en/library/mariabackup-overview/#comment_3722)

Most of the time you are going to use it to provision/rebuild new/existing slaves/replicas. The same command you run with Xtrabackup can be utilized with MariaBackup, changing the xbstream part by mbstream - works like a charm and it's part of a daily basis DBOps.

 
[](https://mariadb.com/kb/en/library/mariabackup-overview/+comments/3722/flag)

Content reproduced on this site is the property of its respective owners, and this content is not reviewed in advance by MariaDB. The views, information and opinions expressed by this content do not necessarily represent those of MariaDB or any other party.
