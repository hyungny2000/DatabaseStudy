---
source: https://mariadb.com/kb/en/library/metadata_lock_info/
---
##### MariaDB starting with [10.0.7](https://mariadb.com/kb/en/mariadb-1007-release-notes/)

The metadata_lock_info plugin was added in [MariaDB 10.0.7](https://mariadb.com/kb/en/mariadb-1007-release-notes/).

### Contents

1. [About](https://mariadb.com/kb/en/library/metadata_lock_info/#about)

- [Versions](https://mariadb.com/kb/en/library/metadata_lock_info/#versions)
- [Installation](https://mariadb.com/kb/en/library/metadata_lock_info/#installation)
- [Example](https://mariadb.com/kb/en/library/metadata_lock_info/#example)

## About

This plugin implements a new table, [INFORMATION_SCHEMA.METADATA_LOCK_INFO](https://mariadb.com/kb/en/information-schema-metadata_lock_info-table/). This table shows active [metadata locks](https://mariadb.com/kb/en/metadata-locking/). The table will be empty if there are no active metadata locks.

## Versions

| Version | Status | Introduced |
| --- | --- | --- |
| 0.1 | Stable | [MariaDB 10.1.13](https://mariadb.com/kb/en/mariadb-10113-release-notes/) |
| 0.1 | Gamma | [MariaDB 10.1.2](https://mariadb.com/kb/en/mariadb-1012-release-notes/) |

## Installation

To install this plugin, use the [INSTALL SONAME](https://mariadb.com/kb/en/install-soname/) or [INSTALL PLUGIN](https://mariadb.com/kb/en/install-plugin/) commands. For example:

INSTALL SONAME 'metadata_lock_info';

## Example

**SELECT** \* **FROM** information_schema.metadata_lock_info;  
+_\-----------+--------------------------+---------------+----------------------+-----------------+-------------+_
| THREAD_ID | LOCK_MODE                | LOCK_DURATION | LOCK_TYPE            | TABLE_SCHEMA    | **TABLE_NAME**  |  
+_\-----------+--------------------------+---------------+----------------------+-----------------+-------------+_
|        31 | MDL_INTENTION_EXCLUSIVE  | MDL_EXPLICIT  | **Global** **read** **lock**     |                 |             |  
|        31 | MDL_INTENTION_EXCLUSIVE  | MDL_EXPLICIT  | **Commit** **lock**          |                 |             |
|        31 | MDL_INTENTION_EXCLUSIVE  | MDL_EXPLICIT  | **Schema** metadata **lock** | dbname          |             |
|        31 | MDL_SHARED_NO_READ_WRITE | MDL_EXPLICIT  | **Table** metadata **lock**  | dbname          | exotics     |
+_\-----------+--------------------------+---------------+----------------------+-----------------+-------------+_
4 **rows** **in** **set** (0.00 sec)

MariaDB \[test\]\> **SELECT** 
CONCAT('Thread ',P.ID,' executing "',P.INFO,'" IS LOCKED BY Thread ',
M.THREAD_ID) WhoLocksWho 
**FROM** INFORMATION_SCHEMA.PROCESSLIST P,
INFORMATION_SCHEMA.METADATA_LOCK_INFO M 
**WHERE** LOCATE(lcase(LOCK_TYPE), lcase(**STATE**))\>0;
+_\-----------------------------------------------------------------------------------+_
| WhoLocksWho                                                                       |
+_\-----------------------------------------------------------------------------------+_
| Thread 3 executing "INSERT INTO foo ( b ) VALUES ( 'FOO' )" **IS** LOCKED **BY** Thread 2 |
+_\-----------------------------------------------------------------------------------+_
1 **row** **in** **set** (0.00 sec)

MariaDB \[test\]\> **SHOW** PROCESSLIST;
+_\----+------+-----------+------+---------+------+------------------------------+----------------------------------------+----------+_
| Id | **User** | **Host**      | db   | Command | Time | **State**                        | Info                                   | Progress |
+_\----+------+-----------+------+---------+------+------------------------------+----------------------------------------+----------+_
|  2 | root | localhost | test | Sleep   |  123 |                              | **NULL**                                   |    0.000 |
|  3 | root | localhost | test | Query   |  103 | Waiting **for** **global** **read** **lock** | **INSERT** **INTO** foo ( b ) **VALUES** ( 'FOO' ) |    0.000 |
|  4 | root | localhost | test | Query   |    0 | init                         | **SHOW** PROCESSLIST                       |    0.000 |
+_\----+------+-----------+------+---------+------+------------------------------+----------------------------------------+----------+_
3 **rows** **in** **set** (0.00 sec)

MariaDB \[test\]\> 

See [INFORMATION_SCHEMA.METADATA_LOCK_INFO](https://mariadb.com/kb/en/information-schema-metadata_lock_info-table/) for information on the table structure.
