---
source: https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/
---
[Statistics](https://oraclespin.com/category/tuning/statistics-tuning/), [Tuning](https://oraclespin.com/category/tuning/)

# How to lock/unlock statistics on a table?

In certain cases you may want to lock statistics in a table in certain cases, for example if you want a table not be analyzed by automatic statistics job but analyze it later or in cases where you want prevent from analyzing statistics in cases where data in the table doesn’t change.

The following example shows how to lock table statistics and what happens when one tries to gather statistics on table that has statistics locked.

— create table
SQL> create table test ( x number );

Table created.

— create index
SQL> create index test_idx on test(x);

Index created.

— shows when stats is not locked the value of stattype_locked is NULL
SQL> SELECT stattype_locked FROM dba_tab_statistics WHERE table_name = 'TEST' and owner = 'SCOTT';

STATT
—–
— lock statistics
SQL> exec dbms_stats.lock_table_stats('scott', 'test');

PL/SQL procedure successfully completed.

— shows when stats is locked the value of stattype_locked is ALL
SQL> SELECT stattype_locked FROM dba_tab_statistics WHERE table_name = 'TEST' and owner = 'SCOTT';

STATT
—–
ALL

— try to gather statistics on locked table
SQL> exec dbms_stats.gather_index_stats('scott', 'test_idx');
BEGIN dbms_stats.gather_index_stats('scott', 'test_idx'); END;

\*
ERROR at line 1:
ORA-20005: object statistics are locked (stattype = ALL)
ORA-06512: at “SYS.DBMS_STATS”, line 10640
ORA-06512: at “SYS.DBMS_STATS”, line 10664
ORA-06512: at line 1

— try to gather statistics on the index using analyze
SQL> analyze index ajaffer.test_idx compute statistics;
analyze index ajaffer.test_idx compute statistics
\*
ERROR at line 1:
ORA-38029: object statistics are locked

— unlock statistics
SQL> exec dbms_stats.unlock_table_stats('scott', 'test');

PL/SQL procedure successfully completed.

Advertisement

Advertisements

Report this ad

Report this ad

![[d95c37069ab208869c121e4df753dcac.png|20]][Alex Lima](https://oraclespin.com/author/aofl/)[October 9, 2008](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/)[#all_tab_statistics](https://oraclespin.com/tag/all_tab_statistics/), [#dba_tab_statistics](https://oraclespin.com/tag/dba_tab_statistics/), [#gather](https://oraclespin.com/tag/gather/), [#lock](https://oraclespin.com/tag/lock/), [#locked](https://oraclespin.com/tag/locked/), [#statistics](https://oraclespin.com/tag/statistics/), [#stats](https://oraclespin.com/tag/stats/), [#unlock](https://oraclespin.com/tag/unlock/), [#user_tab_statistics](https://oraclespin.com/tag/user_tab_statistics/)

### Share this:

- [Click to email (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=email&nb=1)

- [Share on Facebook (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=facebook&nb=1)
- [Click to share on LinkedIn (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=linkedin&nb=1)
- [Click to share on Twitter (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=twitter&nb=1)
- [Click to share on Google+ (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=google-plus-1&nb=1)
- [Click to share on Tumblr (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=tumblr&nb=1)
- [Click to share on Pinterest (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=pinterest&nb=1)
- [Click to share on Reddit (Opens in new window)](https://oraclespin.com/2008/10/09/how-to-lockunlock-statistics-on-a-table/?share=reddit&nb=1)

### Like this:

[Like](https://widgets.wp.com/likes/index.html?ver=20180228#)

- [![[97a43e40fded3edb5dff31ba9d0e1907.jpg|30x30]]](https://en.gravatar.com/fotzeknoedel)

One blogger likes this.
