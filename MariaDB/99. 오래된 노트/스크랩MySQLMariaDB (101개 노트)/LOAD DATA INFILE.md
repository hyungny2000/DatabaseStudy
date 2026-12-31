---
source: https://mariadb.com/kb/en/library/load-data-infile/
---
## Syntax

LOAD DATA \[LOW_PRIORITY | CONCURRENT\] \[LOCAL\] INFILE 'file_name'
    \[REPLACE | IGNORE\]
    INTO TABLE tbl_name
    \[CHARACTER SET charset_name\]
    \[{FIELDS | COLUMNS}
        \[TERMINATED BY 'string'\]
        \[\[OPTIONALLY\] ENCLOSED BY 'char'\]
        \[ESCAPED BY 'char'\]
    \]
    \[LINES
        \[STARTING BY 'string'\]
        \[TERMINATED BY 'string'\]
    \]
    \[IGNORE number LINES\]
    \[(col_name_or_user_var,...)\]
    \[SET col_name = expr,...\]

### Contents

1. [Syntax](https://mariadb.com/kb/en/library/load-data-infile/#syntax)

- [Description](https://mariadb.com/kb/en/library/load-data-infile/#description)
- [See Also](https://mariadb.com/kb/en/library/load-data-infile/#see-also)

## Description

The `LOAD DATA INFILE` statement reads rows from a text file into a table at a very high speed. The file name must be given as a literal string.

`LOAD DATA INFILE` is the complement of [SELECT ... INTO OUTFILE](https://mariadb.com/kb/en/select-into-outfile/).

To write data from a table to a file, use `SELECT ... INTO OUTFILE`. To read the file back into a table, use `LOAD DATA INFILE`. The syntax of the `FIELDS` and `LINES` clauses is the same for both statements. Both clauses are optional, but `FIELDS` must precede `LINES` if both are specified.

The character set indicated by the [character_set_database](https://mariadb.com/kb/en/server-system-variables/#character_set_database) system variable is used to interpret the information in the file. [SET NAMES](https://mariadb.com/kb/en/set-names/) and the setting of [character_set_client](https://mariadb.com/kb/en/server-system-variables/#character_set_client) do not affect interpretation of input. If the contents of the input file use a character set that differs from the default, it is usually preferable to specify the character set of the file by using the `CHARACTER SET` clause, which is available. A character set of `binary` specifies "no conversion."

`LOAD DATA INFILE` interprets all fields in the file as having the same character set, regardless of the data types of the columns into which field values are loaded. For proper interpretation of file contents, you must ensure that it was written with the correct character set. For example, if you write a data file with `[mysqldump](https://mariadb.com/kb/en/mysqldump/) -T` or by issuing a `SELECT ... INTO OUTFILE` statement in `[mysql](https://mariadb.com/kb/en/mysql-command-line-client/)`, be sure to use a `` `--`default-character-set `` option with `[mysqldump](https://mariadb.com/kb/en/mysqldump/)` or `mysql` so that output is written in the character set to be used when the file is loaded with `LOAD DATA INFILE`.

If the `[LOW_PRIORITY](https://mariadb.com/kb/en/high_priority-and-low_priority-clauses/)` keyword is used, insertions are delayed until no other clients are reading from the table. The `CONCURRENT` keyword allows the use of [concurrent inserts](https://mariadb.com/kb/en/concurrent-inserts/). These clauses cannot be specified together.

**Note:** It is currently not possible to load data files that use the `ucs2` character set.

The [character_set_filesystem](https://mariadb.com/kb/en/server-system-variables/#character_set_filesystem) system variable controls the interpretation of the file name.

`LOAD DATA INFILE` has supported [progress reporting](https://mariadb.com/kb/en/progress-reporting/) since [MariaDB 5.3](https://mariadb.com/kb/en/what-is-mariadb-53/).

You can also load data files by using the `[mysqlimport](https://mariadb.com/kb/en/mysqlimport/)` utility; it operates by sending a `LOAD DATA INFILE` statement to the server. The `` `--`local `` option causes `mysqlimport` to read data files from the client host. You can specify the `` `--`compress `` option to get better performance over slow networks if the client and server support the compressed protocol.

If the storage engine supports [ALTER TABLE ... DISABLE KEYS](https://mariadb.com/kb/en/alter-table/), indexes are automatically disabled during the execution of LOAD DATA INFILE.

Statements using `LOAD DATA INFILE` have not been considered [safe for statement-based replication](https://mariadb.com/kb/en/unsafe-statements-for-replication/) since [MariaDB 5.5](https://mariadb.com/kb/en/what-is-mariadb-55/).

This statement activates INSERT [triggers](https://mariadb.com/kb/en/triggers/).

## See Also

- [How to quickly insert data into MariaDB](https://mariadb.com/kb/en/how-to-quickly-insert-data-into-mariadb/)

- [Character Sets and Collations](https://mariadb.com/kb/en/character-sets-and-collations/)
- [SELECT ... INTO OUTFILE](https://mariadb.com/kb/en/select-into-outfile/)
- [mysqlimport](https://mariadb.com/kb/en/mysqlimport/)

[Login](https://mariadb.com/kb/user/login/?next=/kb/en/library/load-data-infile/) or [signup](https://www.mariadb.com/user/register?next=/kb/en/library/load-data-infile/) to receive notifications when this page changes.

- [↑ LOAD Data into Tables or Index ↑](https://mariadb.com/kb/en/load-data-into-tables-or-index/)

- [LOAD INDEX →](https://mariadb.com/kb/en/load-index/)

## Comments

 
**Include Archived**

_5 months, 2 weeks ago_ [Verizon Team DB](https://mariadb.com/kb/user/id/5177)
[Re: LOAD DATA INFILE](https://mariadb.com/kb/en/library/load-data-infile/#comment_2908)

The SELECT...INTO OUTFILE page mentions that the FILE privilege is required to make that command works. It turns out that FILE is also required to make LOAD DATA INFILE work. Please mention it on this page, although...

...should FILE be required for LOAD? Unlike ...INTO OUTFILE, nothing on the host side is being changed; it's just being used as a data source. The ability to do the load is (presumably) constrained by having INSERT on the target table, since INSERT triggers are activated.

 
[](https://mariadb.com/kb/en/library/load-data-infile/+comments/2908/flag)

_5 months, 2 weeks ago_ [Verizon Team DB](https://mariadb.com/kb/user/id/5177)
[Re: LOAD DATA INFILE](https://mariadb.com/kb/en/library/load-data-infile/#comment_2913)

On further consideration, the privilege is required because you might read something you would not otherwise be able to read this way. An unfortunate limitation. Perhaps the privilege could not be required if the LOCAL argument is given, since the user must have access to a local file for the client to read it?

 
[](https://mariadb.com/kb/en/library/load-data-infile/+comments/2913/flag)
