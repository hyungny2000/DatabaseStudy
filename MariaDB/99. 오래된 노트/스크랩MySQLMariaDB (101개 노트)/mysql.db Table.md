---
source: https://mariadb.com/kb/en/library/mysqldb-table/
---
The `mysql.db` table contains information about database-level privileges. The table can be queried and although it is possible to directly update it, it is best to use [GRANT](https://mariadb.com/kb/en/grant/) for setting privileges.

Note that the MariaDB privileges occur at many levels. A user may not be granted a privilege at the database level, but may still have permission on a table level, for example. See [privileges](https://mariadb.com/kb/en/grant/) for a more complete view of the MariaDB privilege system.

The `mysql.db` table contains the following fields:

| Field | Type | Null | Key | Default | Description | Introduced |
| --- | --- | --- | --- | --- | --- | --- |
| Host | char(60) | NO  | PRI |     | Host (together with `User` and `Db` makes up the unique identifier for this record. |     |
| Db  | char(64) | NO  | PRI |     | Database (together with `User` and `Host` makes up the unique identifier for this record. |     |
| User | char(80) | NO  | PRI |     | User (together with `Host` and `Db` makes up the unique identifier for this record. |     |
| Select_priv | enum('N','Y') | NO  |     | N   | Can perform [SELECT](https://mariadb.com/kb/en/select/) statements. |     |
| Insert_priv | enum('N','Y') | NO  |     | N   | Can perform [INSERT](https://mariadb.com/kb/en/insert/) statements. |     |
| Update_priv | enum('N','Y') | NO  |     | N   | Can perform [UPDATE](https://mariadb.com/kb/en/update/) statements. |     |
| Delete_priv | enum('N','Y') | NO  |     | N   | Can perform [DELETE](https://mariadb.com/kb/en/delete/) statements. |     |
| Create_priv | enum('N','Y') | NO  |     | N   | Can [CREATE TABLE's](https://mariadb.com/kb/en/create-table/). |     |
| Drop_priv | enum('N','Y') | NO  |     | N   | Can [DROP DATABASE's](https://mariadb.com/kb/en/drop-database/) or [DROP TABLE's](https://mariadb.com/kb/en/drop-table/). |     |
| Grant_priv | enum('N','Y') | NO  |     | N   | User can [grant](https://mariadb.com/kb/en/grant/) privileges they possess. |     |
| References_priv | enum('N','Y') | NO  |     | N   | Unused |     |
| Index_priv | enum('N','Y') | NO  |     | N   | Can create an index on a table using the [CREATE INDEX](https://mariadb.com/kb/en/create-index/) statement. Without the `INDEX` privilege, user can still create indexes when creating a table using the [CREATE TABLE](https://mariadb.com/kb/en/create-table/) statement if the user has have the `CREATE` privilege, and user can create indexes using the [ALTER TABLE](https://mariadb.com/kb/en/alter-table/) statement if they have the `ALTER` privilege. |     |
| Alter_priv | enum('N','Y') | NO  |     | N   | Can perform [ALTER TABLE](https://mariadb.com/kb/en/alter-table/) statements. |     |
| Create_tmp_table_priv | enum('N','Y') | NO  |     | N   | Can create temporary tables with the [CREATE TEMPORARY TABLE](https://mariadb.com/kb/en/create-table/) statement. |     |
| Lock_tables_priv | enum('N','Y') | NO  |     | N   | Acquire explicit locks using the [LOCK TABLES](https://mariadb.com/kb/en/transactions-lock/) statement; user also needs to have the `SELECT` privilege on a table in order to lock it. |     |
| Create_view_priv | enum('N','Y') | NO  |     | N   | Can create a view using the [CREATE_VIEW](https://mariadb.com/kb/en/create-view/) statement. |     |
| Show_view_priv | enum('N','Y') | NO  |     | N   | Can show the [CREATE VIEW](https://mariadb.com/kb/en/create-view/) statement to create a view using the [SHOW CREATE VIEW](https://mariadb.com/kb/en/show-create-view/) statement. |     |
| Create_routine_priv | enum('N','Y') | NO  |     | N   | Can create stored programs using the [CREATE PROCEDURE](https://mariadb.com/kb/en/create-procedure/) and [CREATE FUNCTION](https://mariadb.com/kb/en/create-function/) statements. |     |
| Alter_routine_priv | enum('N','Y') | NO  |     | N   | Can change the characteristics of a stored function using the [ALTER FUNCTION](https://mariadb.com/kb/en/alter-function/) statement. |     |
| Execute_priv | enum('N','Y') | NO  |     | N   | Can execute [stored procedure](https://mariadb.com/kb/en/stored-procedures/) or functions. |     |
| Event_priv | enum('N','Y') | NO  |     | N   | Create, drop and alter [events](https://mariadb.com/kb/en/stored-programs-and-views-events/). |     |
| Trigger_priv | enum('N','Y') | NO  |     | N   | Can execute [triggers](https://mariadb.com/kb/en/triggers/) associated with tables the user updates, execute the [CREATE TRIGGER](https://mariadb.com/kb/en/create-trigger/) and [DROP TRIGGER](https://mariadb.com/kb/en/drop-trigger/) statements. |     |

The [Acl_database_grants](https://mariadb.com/kb/en/server-status-variables/#acl_database_grants) status variable, added in [MariaDB 10.1.4](https://mariadb.com/kb/en/mariadb-1014-release-notes/), indicates how many rows the `mysql.db` table contains.
