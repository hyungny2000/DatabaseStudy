---
source: https://dev.mysql.com/doc/refman/5.7/en/flush.html
---
[version 5.7 n](https://dev.mysql.com/doc/refman/5.7/en/flush.html)
[MySQL 5.7 Reference Manual](https://dev.mysql.com/doc/refman/5.7/en/)  /  [...](https://dev.mysql.com/doc/refman/5.7/en/flush.html)  /  FLUSH Syntax

#### 13.7.6.3 FLUSH Syntax

`FLUSH [NO_WRITE_TO_BINLOG | LOCAL] {     _flush_option_ [, _flush_option_] ...   | _tables_option_ }  _flush_option_: {     BINARY LOGS   | DES_KEY_FILE   | ENGINE LOGS   | ERROR LOGS   | GENERAL LOGS   | HOSTS   | LOGS   | PRIVILEGES   | OPTIMIZER_COSTS   | QUERY CACHE   | RELAY LOGS [FOR CHANNEL _channel_]   | SLOW LOGS   | STATUS   | USER_RESOURCES }  _tables_option_: {     TABLES   | TABLES _tbl_name_ [, _tbl_name_] ...   | TABLES WITH READ LOCK   | TABLES _tbl_name_ [, _tbl_name_] ... WITH READ LOCK   | TABLES _tbl_name_ [, _tbl_name_] ... FOR EXPORT }246810121416182022242628303234363840424446485052545658`

The [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement has several variant forms that clear or reload various internal caches, flush tables, or acquire locks. To execute [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html), you must have the [`RELOAD`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_reload) privilege. Specific flush options might require additional privileges, as described later.

Note

It is not possible to issue [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statements within stored functions or triggers. However, you may use [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) in stored procedures, so long as these are not called from stored functions or triggers. See [Section C.1, “Restrictions on Stored Programs”](https://dev.mysql.com/doc/refman/5.7/en/stored-program-restrictions.html).

By default, the server writes [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statements to the binary log so that they replicate to replication slaves. To suppress logging, specify the optional `NO_WRITE_TO_BINLOG` keyword or its alias `LOCAL`.

Note

[`FLUSH LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-logs), [`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock) (with or without a table list), and [``FLUSH TABLES _`tbl_name`_ ... FOR EXPORT``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-for-export-with-list) are not written to the binary log in any case because they would cause problems if replicated to a slave.

The [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement causes an implicit commit. See [Section 13.3.3, “Statements That Cause an Implicit Commit”](https://dev.mysql.com/doc/refman/5.7/en/implicit-commit.html).

The [**mysqladmin**](https://dev.mysql.com/doc/refman/5.7/en/mysqladmin.html) utility provides a command-line interface to some flush operations, using commands such as `flush-hosts`, `flush-logs`, `flush-privileges`, `flush-status`, and `flush-tables`. See [Section 4.5.2, “**mysqladmin** — Client for Administering a MySQL Server”](https://dev.mysql.com/doc/refman/5.7/en/mysqladmin.html).

Sending a `SIGHUP` signal to the server causes several flush operations to occur that are similar to various forms of the [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement. See [Section 5.1.11, “Server Response to Signals”](https://dev.mysql.com/doc/refman/5.7/en/server-signal-response.html).

The [`RESET`](https://dev.mysql.com/doc/refman/5.7/en/reset.html) statement is similar to [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html). See [Section 13.7.6.6, “RESET Syntax”](https://dev.mysql.com/doc/refman/5.7/en/reset.html), for information about using the [`RESET`](https://dev.mysql.com/doc/refman/5.7/en/reset.html) statement with replication.

The following list describes the permitted [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement _`flush_option`_ values. For descriptions of [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-variants) variants, see [FLUSH TABLES Syntax](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-variants).

		[`FLUSH BINARY LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-binary-logs)
	
	Closes and reopens any binary log file to which the server is writing. If binary logging is enabled, the sequence number of the binary log file is incremented by one relative to the previous file.
	

		[`FLUSH DES_KEY_FILE`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-des-key-file)
	
	Reloads the DES keys from the file that was specified with the [`--des-key-file`](https://dev.mysql.com/doc/refman/5.7/en/server-options.html#option_mysqld_des-key-file) option at server startup time.
	
	Note
	
	The [`DES_ENCRYPT()`](https://dev.mysql.com/doc/refman/5.7/en/encryption-functions.html#function_des-encrypt) and [`DES_DECRYPT()`](https://dev.mysql.com/doc/refman/5.7/en/encryption-functions.html#function_des-decrypt) functions are deprecated as of MySQL 5.7.6, will be removed in a future MySQL release, and should no longer be used. Consequently, [`--des-key-file`](https://dev.mysql.com/doc/refman/5.7/en/server-options.html#option_mysqld_des-key-file) and `DES_KEY_FILE` also are deprecated and will be removed.
	
		[`FLUSH ENGINE LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-engine-logs)
	
	Closes and reopens any flushable logs for installed storage engines. This causes `InnoDB` to flush its logs to disk.
	
		[`FLUSH ERROR LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-error-logs)
	
	Closes and reopens any error log file to which the server is writing.
	
		[`FLUSH GENERAL LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-general-logs)
	
	Closes and reopens any general query log file to which the server is writing.
	
		[`FLUSH HOSTS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-hosts)
	
	Empties the host cache. Flush the host cache if some of your hosts change IP address or if the error message ``Host '_`host_name`_' is blocked`` occurs for connections from legitimate hosts. (See [Section B.5.2.5, “Host 'host_name' is blocked”](https://dev.mysql.com/doc/refman/5.7/en/blocked-host.html).) When more than [`max_connect_errors`](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_max_connect_errors) errors occur successively for a given host while connecting to the MySQL server, MySQL assumes that something is wrong and blocks the host from further connection requests. Flushing the host cache enables further connection attempts from the host. The default value of [`max_connect_errors`](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_max_connect_errors) is 100. To avoid this error message, start the server with [`max_connect_errors`](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_max_connect_errors) set to a large value.
	
		[`FLUSH LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-logs)
	
	Closes and reopens any log file to which the server is writing. If binary logging is enabled, the sequence number of the binary log file is incremented by one relative to the previous file. If relay logging is enabled, the sequence number of the relay log file is incremented by one relative to the previous file.
	
	[`FLUSH LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-logs) has no effect on tables used for the general query log or for the slow query log (see [Section 5.4.1, “Selecting General Query and Slow Query Log Output Destinations”](https://dev.mysql.com/doc/refman/5.7/en/log-destinations.html)).
	
		[`FLUSH OPTIMIZER_COSTS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-optimizer-costs)
	
	Rereads the cost model tables so that the optimizer starts using the current cost estimates stored in them. The server writes a warning to the error log for any unrecognized entries. (For information about these tables, see [Section 8.9.5, “The Optimizer Cost Model”](https://dev.mysql.com/doc/refman/5.7/en/cost-model.html).) This operation affects only sessions that begin subsequent to the flush. Existing sessions continue to use the cost estimates that were current when they began.
	
		[`FLUSH PRIVILEGES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-privileges)
	
	Reloads the privileges from the grant tables in the `mysql` system database.
	
	The server caches information in memory as a result of [`GRANT`](https://dev.mysql.com/doc/refman/5.7/en/grant.html), [`CREATE USER`](https://dev.mysql.com/doc/refman/5.7/en/create-user.html), [`CREATE SERVER`](https://dev.mysql.com/doc/refman/5.7/en/create-server.html), and [`INSTALL PLUGIN`](https://dev.mysql.com/doc/refman/5.7/en/install-plugin.html) statements. This memory is not released by the corresponding [`REVOKE`](https://dev.mysql.com/doc/refman/5.7/en/revoke.html), [`DROP USER`](https://dev.mysql.com/doc/refman/5.7/en/drop-user.html), [`DROP SERVER`](https://dev.mysql.com/doc/refman/5.7/en/drop-server.html), and [`UNINSTALL PLUGIN`](https://dev.mysql.com/doc/refman/5.7/en/uninstall-plugin.html) statements, so for a server that executes many instances of the statements that cause caching, there will be an increase in memory use. This cached memory can be freed with [`FLUSH PRIVILEGES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-privileges).
	
		[`FLUSH QUERY CACHE`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-query-cache)
	
	Defragment the query cache to better utilize its memory. [`FLUSH QUERY CACHE`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-query-cache) does not remove any queries from the cache, unlike [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) or `RESET QUERY CACHE`.
	
	Note
	
	The query cache is deprecated as of MySQL 5.7.20, and is removed in MySQL 8.0. Deprecation includes [`FLUSH QUERY CACHE`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-query-cache).
	
		[``FLUSH RELAY LOGS FOR CHANNEL _`channel`_``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-relay-logs)
	
	Closes and reopens any relay log file to which the server is writing. If relay logging is enabled, the sequence number of the relay log file is incremented by one relative to the previous file.
	
	The ``FOR CHANNEL _`channel`_`` clause enables you to name which replication channel the statement applies to. Execute [``FLUSH RELAY LOGS FOR CHANNEL _`channel`_``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-relay-logs) to flush the relay log for a specific replication channel. If no channel is named and no extra replication channels exist, the statement applies to the default channel. If no channel is named and multiple replication channels exist, the statement applies to all replication channels. For more information, see [Section 16.2.3, “Replication Channels”](https://dev.mysql.com/doc/refman/5.7/en/replication-channels.html).
	
		[`FLUSH SLOW LOGS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-slow-logs)
	
	Closes and reopens any slow query log file to which the server is writing.
	
		[`FLUSH STATUS`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-status)
	
	Note
	
	The value of the [`show_compatibility_56`](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_show_compatibility_56) system variable affects the operation of this option. For details, see the description of that variable in [Section 5.1.5, “Server System Variables”](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html).
	
	This option adds the current thread's session status variable values to the global values and resets the session values to zero. Some global variables may be reset to zero as well. It also resets the counters for key caches (default and named) to zero and sets [`Max_used_connections`](https://dev.mysql.com/doc/refman/5.7/en/server-status-variables.html#statvar_Max_used_connections) to the current number of open connections. This information may be of use when debugging a query. See [Section 1.7, “How to Report Bugs or Problems”](https://dev.mysql.com/doc/refman/5.7/en/bug-reports.html).
	
		[`FLUSH USER_RESOURCES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-user-resources)
	
	Resets all per-hour user resources to zero. This enables clients that have reached their hourly connection, query, or update limits to resume activity immediately. [`FLUSH USER_RESOURCES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-user-resources) does not apply to the limit on maximum simultaneous connections that is controlled by the [`max_user_connections`](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_max_user_connections) system variable. See [Section 6.3.5, “Setting Account Resource Limits”](https://dev.mysql.com/doc/refman/5.7/en/user-resources.html).
	

##### FLUSH TABLES Syntax

[`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) flushes tables, and, depending on the variant used, acquires locks. Any `TABLES` variant used in a [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement must be the only option used. [`FLUSH TABLE`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) is a synonym for [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables).

Note

The descriptions here that indicate tables are flushed by closing them apply differently for `InnoDB`, which flushes table contents to disk but leaves them open. This still permits table files to be copied while the tables are open, as long as other activity does not modify them.

		[`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables)
	
	Closes all open tables, forces all tables in use to be closed, and flushes the query cache and prepared statement cache. [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) also removes all query results from the query cache, like the `RESET QUERY CACHE` statement. For information about query caching and prepared statement caching, see [Section 8.10.3, “The MySQL Query Cache”](https://dev.mysql.com/doc/refman/5.7/en/query-cache.html). and [Section 8.10.4, “Caching of Prepared Statements and Stored Programs”](https://dev.mysql.com/doc/refman/5.7/en/statement-caching.html).
	
	[`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) is not permitted when there is an active [`LOCK TABLES ... READ`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html). To flush and lock tables, use [``FLUSH TABLES _`tbl_name`_ ... WITH READ LOCK``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock-with-list) instead.
	

		[``FLUSH TABLES _`tbl_name`_ , _`tbl_name`_ ...``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-list)
	
	With a list of one or more comma-separated table names, this statement is like [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) with no names except that the server flushes only the named tables. If a named table does not exist, no error occurs.
	
		[`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock)
	
	Closes all open tables and locks all tables for all databases with a global read lock. This is a very convenient way to get backups if you have a file system such as Veritas or ZFS that can take snapshots in time. Use [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) to release the lock.
	
	[`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock) acquires a global read lock rather than table locks, so it is not subject to the same behavior as [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) and [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) with respect to table locking and implicit commits:
	
			[`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) implicitly commits any active transaction only if any tables currently have been locked with [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html). The commit does not occur for [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) following [`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock) because the latter statement does not acquire table locks.
		
	
		Beginning a transaction causes table locks acquired with [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) to be released, as though you had executed [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html). Beginning a transaction does not release a global read lock acquired with [`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock).
	

[`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock) is not compatible with XA transactions.

[`FLUSH TABLES WITH READ LOCK`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock) does not prevent the server from inserting rows into the log tables (see [Section 5.4.1, “Selecting General Query and Slow Query Log Output Destinations”](https://dev.mysql.com/doc/refman/5.7/en/log-destinations.html)).

		[``FLUSH TABLES _`tbl_name`_ , _`tbl_name`_ ... WITH READ LOCK``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-with-read-lock-with-list)
	
	This statement flushes and acquires read locks for the named tables. The statement first acquires exclusive metadata locks for the tables, so it waits for transactions that have those tables open to complete. Then the statement flushes the tables from the table cache, reopens the tables, acquires table locks (like [`LOCK TABLES ... READ`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html)), and downgrades the metadata locks from exclusive to shared. After the statement acquires locks and downgrades the metadata locks, other sessions can read but not modify the tables.
	
	Because this statement acquires table locks, you must have the [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_lock-tables) privilege for each table, in addition to the [`RELOAD`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_reload) privilege that is required to use any [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement.
	
	This statement applies only to existing base (non-`TEMPORARY)` tables. If a name refers to a base table, that table is used. If it refers to a `TEMPORARY` table, it is ignored. If a name applies to a view, an [`ER_WRONG_OBJECT`](https://dev.mysql.com/doc/refman/5.7/en/error-messages-server.html#error_er_wrong_object) error occurs. Otherwise, an [`ER_NO_SUCH_TABLE`](https://dev.mysql.com/doc/refman/5.7/en/error-messages-server.html#error_er_no_such_table) error occurs.
	
	Use [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) to release the locks, [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) to release the locks and acquire other locks, or [`START TRANSACTION`](https://dev.mysql.com/doc/refman/5.7/en/commit.html) to release the locks and begin a new transaction.
	
	This [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) variant enables tables to be flushed and locked in a single operation. It provides a workaround for the restriction that [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) is not permitted when there is an active [`LOCK TABLES ... READ`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html).
	
	This statement does not perform an implicit [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html), so an error results if you use the statement while there is any active [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) or use it a second time without first releasing the locks acquired.
	
	If a flushed table was opened with [`HANDLER`](https://dev.mysql.com/doc/refman/5.7/en/handler.html), the handler is implicitly flushed and loses its position.
	
		[``FLUSH TABLES _`tbl_name`_ , _`tbl_name`_ ... FOR EXPORT``](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-for-export-with-list)
	
	This [`FLUSH TABLES`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables) variant applies to `InnoDB` tables. It ensures that changes to the named tables have been flushed to disk so that binary table copies can be made while the server is running.
	
	The statement works like this:
	
	1. It acquires shared metadata locks for the named tables. The statement blocks as long as other sessions have active transactions that have modified those tables or hold table locks for them. When the locks have been acquired, the statement blocks transactions that attempt to update the tables, while permitting read-only operations to continue.
		
	
		It checks whether all storage engines for the tables support `FOR EXPORT`. If any do not, an [`ER_ILLEGAL_HA`](https://dev.mysql.com/doc/refman/5.7/en/error-messages-server.html#error_er_illegal_ha) error occurs and the statement fails.
	
		The statement notifies the storage engine for each table to make the table ready for export. The storage engine must ensure that any pending changes are written to disk.
	
		The statement puts the session in lock-tables mode so that the metadata locks acquired earlier are not released when the `FOR EXPORT` statement completes.
	

The [`FLUSH TABLES ... FOR EXPORT`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-for-export-with-list) statement requires that you have the [`SELECT`](https://dev.mysql.com/doc/refman/5.7/en/select.html) privilege for each table. Because this statement acquires table locks, you must also have the [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_lock-tables) privilege for each table, in addition to the [`RELOAD`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_reload) privilege that is required to use any [`FLUSH`](https://dev.mysql.com/doc/refman/5.7/en/flush.html) statement.

This statement applies only to existing base (non-`TEMPORARY`) tables. If a name refers to a base table, that table is used. If it refers to a `TEMPORARY` table, it is ignored. If a name applies to a view, an [`ER_WRONG_OBJECT`](https://dev.mysql.com/doc/refman/5.7/en/error-messages-server.html#error_er_wrong_object) error occurs. Otherwise, an [`ER_NO_SUCH_TABLE`](https://dev.mysql.com/doc/refman/5.7/en/error-messages-server.html#error_er_no_such_table) error occurs.

`InnoDB` supports `FOR EXPORT` for tables that have their own [`.ibd` file](https://dev.mysql.com/doc/refman/5.7/en/glossary.html#glos_ibd_file) file (that is, tables created with the [`innodb_file_per_table`](https://dev.mysql.com/doc/refman/5.7/en/innodb-parameters.html#sysvar_innodb_file_per_table) setting enabled). `InnoDB` ensures when notified by the `FOR EXPORT` statement that any changes have been flushed to disk. This permits a binary copy of table contents to be made while the `FOR EXPORT` statement is in effect because the `.ibd` file is transaction consistent and can be copied while the server is running. `FOR EXPORT` does not apply to `InnoDB` system tablespace files, or to `InnoDB` tables that have `FULLTEXT` indexes.

[`FLUSH TABLES ...FOR EXPORT`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-for-export-with-list) is supported for partitioned `InnoDB` tables.

When notified by `FOR EXPORT`, `InnoDB` writes to disk certain kinds of data that is normally held in memory or in separate disk buffers outside the tablespace files. For each table, `InnoDB` also produces a file named ``_`table_name`_.cfg`` in the same database directory as the table. The `.cfg` file contains metadata needed to reimport the tablespace files later, into the same or different server.

When the `FOR EXPORT` statement completes, `InnoDB` will have flushed all [dirty pages](https://dev.mysql.com/doc/refman/5.7/en/glossary.html#glos_dirty_page) to the table data files. Any [change buffer](https://dev.mysql.com/doc/refman/5.7/en/glossary.html#glos_change_buffer) entries are merged prior to flushing. At this point, the tables are locked and quiescent: The tables are in a transactionally consistent state on disk and you can copy the `.ibd` tablespace files along with the corresponding `.cfg` files to get a consistent snapshot of those tables.

For the procedure to reimport the copied table data into a MySQL instance, see [Section 14.7.6, “Copying File-Per-Table Tablespaces to Another Instance”](https://dev.mysql.com/doc/refman/5.7/en/tablespace-copying.html).

After you are done with the tables, use [`UNLOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) to release the locks, [`LOCK TABLES`](https://dev.mysql.com/doc/refman/5.7/en/lock-tables.html) to release the locks and acquire other locks, or [`START TRANSACTION`](https://dev.mysql.com/doc/refman/5.7/en/commit.html) to release the locks and begin a new transaction.

While any of these statements is in effect within the session, attempts to use [`FLUSH TABLES ... FOR EXPORT`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-for-export-with-list) produce an error:

    FLUSH TABLES ... WITH READ LOCK
    FLUSH TABLES ... FOR EXPORT
    LOCK TABLES ... READ
    LOCK TABLES ... WRITE2468

While [`FLUSH TABLES ... FOR EXPORT`](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-tables-for-export-with-list) is in effect within the session, attempts to use any of these statements produce an error:

    FLUSH TABLES WITH READ LOCK
    FLUSH TABLES ... WITH READ LOCK
    FLUSH TABLES ... FOR EXPORT246

[o PREV](https://dev.mysql.com/doc/refman/5.7/en/cache-index.html)   [HOME](https://dev.mysql.com/doc/refman/5.7/en/index.html)   [UP](https://dev.mysql.com/doc/refman/5.7/en/other-administrative-sql.html)   [NEXT v](https://dev.mysql.com/doc/refman/5.7/en/kill.html)

O User Comments

P   Posted by Simon Mudd on May 30, 2011
Please note: while the documentation does not explicitly say this for MYISAM tables FLUSH TABLES does write data out for example if you have delay_key_write set to ON (default) / ALL any dirty buffer pages are written out.
So many people use this command to FLUSH DATA.
However, for InnoDB tables if you expect FLUSH TABLE xx to do something you are in for a shock, this does not happen. It appears that even the .bfd files are not closed (if using file_per_table) so it would be useful if the documentation for this command made some reference to exceptions and that with some engines the behaviour may not be what is expected.

P   Posted by Bas Vijfwinkel on November 24, 2011
For those working in PHP with high volume sites or HPC/HFT systems : using persistent connections might sometimes lead to the mysql server getting unreachable.
Biggest oddity is that it will not occur on all servers in your system/cloud at once but only on a
number of servers. Some servers seem to be able to reuse their persistent connections pretty well while other servers will be creating multiple new connections (without discarding the used ones).
Simple solutions like doubling the amount of allowed connections does not work, it will only delay the moment until it will happen again.
You can either refrain from using persistent connections or flush all hosts when you notice that you can't reach the database anymore.
The error that you will notice is the one below :
DB connection error: Host 'your.mysql-server.url' is blocked because of many connection errors; unblock with 'mysqladmin flush-hosts'
Also the number of connections to the mysql server will be big (netstat -a | grep mysqld) while just a few of these connections appear to be active. You might want to flush your hosts in advance in such situations.

P   Posted by Matthias Siebler on June 10, 2013
A client hostname has changed from 'oldclient' to 'newclient'. IP remained the same.
New user account user1@newclient with same grants and password is created.
Try to connect from newclient: mysql -u user1 -p
The server might reject connections with "ERROR 1045 (28000): Access denied for user 'user1'@'oldclient' ...".
Connection from other clients, that have not changed hostnames, still works. New Account with IP instead of hostname works too.
The goal is to flush hosts!
m.s.

P   Posted by First Last on October 11, 2016
\> using persistent connections might sometimes lead to the mysql server getting unreachable.
This should rarely be a problem. Persistent connections may require a higher connection limit per application server though and that might be a small problem. It's debatable how the connection limit should be set. It's a crude way to limit things. The idea is to prevent resource contention nuking the database with long queues or really large amounts of current work. It would be better to have something else like that. I'm not sure what the options are but if you're having problems like this then you really need to be looking for something more robust. Apache has a similar problem with things like the client limit. Worse case resource contention means that requests stack up, the list grows, more resources are demanded concurrently, a longer list of work takes longer to clear and for old requests the client is probably gone anyway then in the worst case you can kill the box where it goes into swap and bottlenecks on thrashing into oblivion. You normally set the limit to the maximum number of concurrent requests you can support. That's really high for mysql compared to apache especially if the requests are CGI or similar. The best you can do with mysql is set it much higher than what would naturally occur (such as twice your biggest spike) so you at least have some cut off point if not having false positives is very important to you. If false positives are less important and false negatives are more important then you can set it lower. It's still not a perfect art though. The way MySQL works, I haven't seen it do much that has the capacity to kill a box unless configured very badly (although it might bury CPU/IO in some circumstances, nothing is as bad as swap thrash). I would suggest just setting the limit really high but keeping in mind that can propagate a load issue to your webservers more easily.
Persistent connections are also risky in terms of acquiring a fresh state. A better approach is to manage a pool of pre-established connections.

[Sign Up](https://dev.mysql.com/auth/register/?dest=https%3A%2F%2Fdev.mysql.com%2Fdoc%2Frefman%2F5.7%2Fen%2Fflush.html%3Facf%3D1%23add-comment) [Login](https://dev.mysql.com/auth/login/?dest=https%3A%2F%2Fdev.mysql.com%2Fdoc%2Frefman%2F5.7%2Fen%2Fflush.html%3Facf%3D1%23add-comment) You must be logged in to post a comment.
