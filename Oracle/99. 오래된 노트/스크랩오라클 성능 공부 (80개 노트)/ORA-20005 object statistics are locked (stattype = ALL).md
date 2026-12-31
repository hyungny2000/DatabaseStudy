---
source: http://peoplesofttutorial.com/ora-20005-object-statistics-are-locked-stattype-all/
---
# ORA-20005: object statistics are locked (stattype = ALL)

by [Apurva T.](http://peoplesofttutorial.com/author/appucorp/) on April 16, 2014

in [Oracle Database](http://peoplesofttutorial.com/category/oracle-database/)

|     |     |
| :---: | :--- |
|     | [Sign Up](https://www.facebook.com/ad_campaign/landing.php?campaign_id=137675572948107&partner_id=peoplesofttutorial.com&placement=like_plugin&extra_1=http%3A%2F%2Fpeoplesofttutorial.com%2Fora-20005-object-statistics-are-locked-stattype-all%2F&extra_2=KR) to see what your friends like. |

While doing an application or a PeopleTools upgrade, you do update stats at a couple of steps. Also, to support your PeopleSoft instance, you do update stats at frequent interval. What update stats can cause is an error very similar to something like this:

SQL Error. Error Position: 0  Return: 20005 – ORA-20005: object statistics are locked (stattype = ALL) ORA-06512: at “SYS.DBMS_STATS”, line 23871 ORA-06512: at “SYS.DBMS_STATS”, line 23922 ORA-06512: at line 1
RECSTATS PSTREEDEFNLANG LOW
Error: SQL execute error for %UpdateStats(PSTREEDEFNLANG)
Error: Import Record name PSTREEDEFNLANG
Ended: Wed Apr 16 11:22:19 2014
Unsuccessful completion

or

Message Reason: File: Data MoverSQL error. Stmt #: 0  Error Position: 0  Return: 20005 – ORA-20005: object statistics are locked (stattype = ALL) ORA-06512: at “SYS.DBMS_STATS”, line 23871 ORA-06512: at “SYS.DBMS_STATS”, line 23922 ORA-06512: at line 1
Failed SQL stmt: RECSTATS PS_VERTICAL_MARKET LOW (200,0)
SQL Error. Error Position: 0  Return: 20005 – ORA-20005: object statistics are locked (stattype = ALL) ORA-06512: at “SYS.DBMS_STATS”, line 23871 ORA-06512: at “SYS.DBMS_STATS”, line 23922 ORA-06512: at line 1

RECSTATS PS_VERTICAL_MARKET LOW
Error: SQL execute error for %UpdateStats(PS_VERTICAL_MARKET)
Error: Import Record name VERTICAL_MARKET
Ended: Wed Apr 16 09:50:28 2014
Unsuccessful completion

### Resolution for ORA-20005: object statistics are locked (stattype = ALL)

You may have more than one table in a schema which has object statistics locked, so your first intent should be to find all the tables which have update stats locked. Use the SQL

select table_name, stattype_locked from dba_tab_statistics where owner = '<schema>' and stattype_locked is not null;

You can unlock all tables in a particular schema using the SQL:

exec dbms_stats.unlock_schema_stats('<schema_name>');

example – exec dbms_stats.unlock_schema_stats(‘SYSADM’);

Or you can unlock a particular table stats using the sql:

SQL> exec DBMS_STATS.UNLOCK_TABLE_STATS('<schema-name>', '<table-name>');

example – SQL> exec DBMS_STATS.UNLOCK_TABLE_STATS(‘SYSADM’, ‘PS_VERTICAL_MARKET’);

You might also like:

- [This Oracle 12C Setting Can Jeopardize Your PeopleSoft Installation](http://peoplesofttutorial.com/this-oracle-12c-setting-can-jeopardize-your-peoplesoft-installation/)

- [How to Find Oracle Hidden Parameters](http://peoplesofttutorial.com/how-to-find-oracle-hidden-parameters/)
- [How to Identify User and SQLs in an Oracle database?](http://peoplesofttutorial.com/how-to-identify-user-and-sqls-in-an-oracle-database/)
- [Automated SQL Tuning in Oracle 11g](http://peoplesofttutorial.com/automated-sql-tuning-in-oracle-11g/)
- [Enabling Automated SQL Tuning in Oracle 11g](http://peoplesofttutorial.com/enabling-automated-sql-tuning-in-oracle-11g/)

[Linkwithin](http://www.linkwithin.com/learn?ref=widget)

<http://www.linkwithin.com/>

[Share this ..](https://simplesharebuttons.com/)[![[Evernote/스크랩오라클 성능 공부 (80개 노트)/img/unknown_filename 3.png|35x35]]](http://peoplesofttutorial.com/ora-20005-object-statistics-are-locked-stattype-all/mailto:?subject=ORA-20005:%20object%20statistics%20are%20locked%20(stattype%20=%20ALL)&body=%20http://peoplesofttutorial.com/ora-20005-object-statistics-are-locked-stattype-all/)[![[Evernote/스크랩오라클 성능 공부 (80개 노트)/img/unknown_filename 2.png|35x35]]](http://www.linkedin.com/shareArticle?mini=true&url=http://peoplesofttutorial.com/ora-20005-object-statistics-are-locked-stattype-all/) 0 [![[unknown_filename 4.png|35x35]]](http://www.facebook.com/sharer.php?u=http://peoplesofttutorial.com/ora-20005-object-statistics-are-locked-stattype-all/) 0 [![[Evernote/스크랩오라클 성능 공부 (80개 노트)/img/unknown_filename 1.png|35x35]]](https://plus.google.com/share?url=http://peoplesofttutorial.com/ora-20005-object-statistics-are-locked-stattype-all/) 0

|     |     |
| :---: | :--- |
|     | [Sign Up](https://www.facebook.com/ad_campaign/landing.php?campaign_id=137675572948107&partner_id=peoplesofttutorial.com&placement=like_plugin&extra_1=http%3A%2F%2Fpeoplesofttutorial.com%2Fora-20005-object-statistics-are-locked-stattype-all%2F&extra_2=KR) to see what your friends like. |

Tagged as: [Oracle](http://peoplesofttutorial.com/tag/oracle/)

.
