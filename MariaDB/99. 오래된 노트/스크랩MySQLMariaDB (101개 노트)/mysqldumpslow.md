---
source: https://mariadb.com/kb/en/library/mysqldumpslow/
---
### Contents

1. [Usage](https://mariadb.com/kb/en/library/mysqldumpslow/#usage)

- [Options](https://mariadb.com/kb/en/library/mysqldumpslow/#options)

mysqldumpslow is a tool to examine the [slow query log](https://mariadb.com/kb/en/slow-query-log/).

It parses the slow query log files, printing a summary result. Normally, mysqldumpslow groups queries that are similar except for the particular values of number and string data values. It “abstracts” these values to N and ´S´ when displaying summary output. The `-a` and `-n` options can be used to modify value abstracting behavior.

## Usage

mysqldumpslow \[ options... \] \[ logs... \]

## Options

| Option | Description |
| --- | --- |
| `-a` | Don't abstract all numbers to N and strings to 'S' |
| `-d`, `--debug` | Debug |
| `-g PATTERN` | Grep: only consider statements that include this string |
| `--help` | Display help |
| `-h HOSTNAME` | Hostname of db server for \*-slow.log filename (can be wildcard), default is '\*', i.e. match all |
| `-i NAME` | Name of server instance (if using mysql.server startup script) |
| `-l` | Don't subtract lock time from total time |
| `-n NUM` | Abstract numbers with at least _NUM_ digits within names |
| `-r` | Reverse the sort order (largest last instead of first) |
| `-s ORDER` | What to sort by (al, at, ar, ae, c, l, r, e, t) `at` is default. `al` average lock time. `ar` average rows sent, `at` average query time, `c` count, `l` lock time, `r` rows sent, `t` query time. |
| `-t NUM` | Just show the top _NUM_ queries. |
| `-v`, `--verbose` | Verbose mode. |

[Login](https://mariadb.com/kb/user/login/?next=/kb/en/library/mysqldumpslow/) or [signup](https://www.mariadb.com/user/register?next=/kb/en/library/mysqldumpslow/) to receive notifications when this page changes.

- [← mysql_convert_table_format](https://mariadb.com/kb/en/mysql_convert_table_format/)

- [↑ Clients & Utilities ↑](https://mariadb.com/kb/en/clients-utilities/)
- [mysql_embedded →](https://mariadb.com/kb/en/mysql_embedded/)

## Comments

 
**Include Archived**

No comments
