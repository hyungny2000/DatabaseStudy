---
source: https://databaseinternalmechanism.com/2016/09/13/how-to-monitor-datapump-jobs/
---
# Queries to Monitor Datapump Jobs

[Nitish Srivastava](https://databaseinternalmechanism.com/author/nitishanandsrivastava/) / [September 13, 2016](https://databaseinternalmechanism.com/2016/09/13/how-to-monitor-datapump-jobs/)

This post is to cover the queries that could be used to monitor the running Datapump Jobs.

Without wasting anytime just posting the methods/queries which can be used to monitor the details of the datapump jobs:-

1) Using the datapump client (expdp & impdp) STATUS command:-

When the export or import job is running press +C keys to get to the respective datapump client prompt OR you can use another session of datapump client and using the ATTACH clause attach to the running job and then issue the **STATUS** command:-

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20 | `Export> status`<br><br>`Job: SYS_EXPORT_FULL_01`<br>  `Operation: EXPORT`<br>  `Mode: FULL`<br>  `State: EXECUTING`<br>  `Bytes Processed: 0`<br>  `Current Parallelism: 1`<br>  `Job Error Count: 0`<br>  `Dump File: /u01/app/oracle/dpump/admin.dmp`<br>    `bytes written: 4,096`<br><br>`Worker 1 Status:`<br>  `Process Name: DW00`<br>  `State: EXECUTING`<br>  `Object Schema: ADMIN`<br>  `Object Name: TEST_01`<br>  `Object Type: DATABASE_EXPORT/SCHEMA/PACKAGE_BODIES/PACKAGE/PACKAGE_BODY`<br>  `Completed Objects: 78`<br>  `Worker Parallelism: 1` |

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48 | `Import> status`<br><br>`Job: SYS_IMPORT_SCHEMA_01`<br>  `Operation: IMPORT`<br>  `Mode: SCHEMA`<br>  `State: EXECUTING`<br>  `Bytes Processed: 2,788,707,576`<br>  `Percent Done: 99`<br>  `Current Parallelism: 6`<br>  `Job Error Count: 0`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_%u.dmp`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_01.dmp`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_02.dmp`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_03.dmp`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_04.dmp`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_05.dmp`<br>  `Dump File: /apps/keplero/backup/ORA11G/dpump/cishd-34173_06.dmp`<br><br>`Worker 1 Status:`<br>  `Process Name: DW00`<br>  `State: EXECUTING`<br>  `Object Schema: XTP_AC`<br>  `Object Name: SYS_C0063284986`<br>  `Object Type: SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT`<br>  `Completed Objects: 1,120`<br>  `Worker Parallelism: 1`<br><br>`Worker 2 Status:`<br>  `Process Name: DW01`<br>  `State: WORK WAITING`<br><br>`Worker 3 Status:`<br>  `Process Name: DW02`<br>  `State: WORK WAITING`<br><br>`Worker 4 Status:`<br>  `Process Name: DW03`<br>  `State: WORK WAITING`<br><br>`Worker 5 Status:`<br>  `Process Name: DW04`<br>  `State: WORK WAITING`<br><br>`Worker 6 Status:`<br>  `Process Name: DW05`<br>  `State: WORK WAITING`<br><br>`Import>` |

So from the output you can see the status of the **Master Control Process** and **Worker process**, read my post [Oracle datapump Architecture & Internals](https://databaseinternalmechanism.com/2016/09/09/oracle-datapump-expdp-impdp-internals/) for better understanding of Datapump Architecture.

2) Querying **DBA_DATAPUMP_JOBS** view:-

|     |     |
| :--- | :--- |
| 1   | `select * from dba_datapump_jobs;` |

The STATE column of the above view would give you the status of the JOB to show whether EXPDP or IMPDP jobs are still running, or have terminated with either a success or failure status.

3) Querying **V$SESSION_LONGOPS & V$SESSION** views:-

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5 | `SELECT b.username, a.sid, b.opname, b.target,`<br>            `round(b.SOFAR*100/b.TOTALWORK,0) \| '%' as "%DONE", b.TIME_REMAINING,`<br>            `to_char(b.start_time,'YYYY/MM/DD HH24:MI:SS') start_time`<br>     `FROM v$session_longops b, v$session a`<br>     `WHERE a.sid = b.sid      ORDER BY 6;` |

4) Querying **V$SESSION_LONGOPS & V$DATAPUMP_JOB** views:-

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4 | `SELECT sl.sid, sl.serial#, sl.sofar, sl.totalwork, dp.owner_name, dp.state, dp.job_mode`<br>     `FROM v$session_longops sl, v$datapump_job dp`<br>     `WHERE sl.opname = dp.job_name`<br>     `AND sl.sofar != sl.totalwork;` |

5) Querying all the related views with a single query:-

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12 | `select x.job_name,b.state,b.job_mode,b.degree`<br>`, x.owner_name,z.sql_text, p.message`<br>`, p.totalwork, p.sofar`<br>`, round((p.sofar/p.totalwork)*100,2) done`<br>`, p.time_remaining`<br>`from dba_datapump_jobs b`<br>`left join dba_datapump_sessions x on (x.job_name = b.job_name)`<br>`left join v$session y on (y.saddr = x.saddr)`<br>`left join v$sql z on (y.sql_id = z.sql_id)`<br>`left join v$session_longops p ON (p.sql_id = y.sql_id)`<br>`WHERE y.module='Data Pump Worker'`<br>`AND p.time_remaining > 0;` |

6) Use the following procedure and replace the JOB_OWNER & JOB_NAME as per your env. which you fetch from import.log:-

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8 | `;;;`<br>`Import: Release 12.1.0.2.0 - Production on Thu Jun 29 00:29:09 2017`<br><br>`Copyright (c) 1982, 2014, Oracle and/or its affiliates.  All rights reserved.`<br>`;;;`<br>`Connected to: Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production`<br>`With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options`<br>`Master table "SYSTEM"."SYS_IMPORT_FULL_04" successfully loaded/unloaded` |

Here the JOB_OWNER is SYSTEM and JOB_NAME is SYS_IMPORT_FULL_04.

And below is the procedure:-

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28 | `SET SERVEROUTPUT ON`<br>`DECLARE`<br>  `ind NUMBER;`             <br>  `h1 NUMBER;`              <br>  `percent_done NUMBER;`    <br>  `job_state VARCHAR2(30);` <br>  `js ku$_JobStatus;`       <br>  `ws ku$_WorkerStatusList;`<br>  `sts ku$_Status;`         <br>`BEGIN`<br>`h1 := DBMS_DATAPUMP.attach('JOB_NAME', 'JOB_OWNER');`<br>`dbms_datapump.get_status(h1,`<br>           `dbms_datapump.ku$_status_job_error +`<br>           `dbms_datapump.ku$_status_job_status +`<br>           `dbms_datapump.ku$_status_wip, 0, job_state, sts);`<br>`js := sts.job_status;`<br>`ws := js.worker_status_list;`<br>      `dbms_output.put_line('*** Job percent done = ' \|`<br>                           `to_char(js.percent_done));`<br>      `dbms_output.put_line('restarts - '\|js.restart_count);`<br>`ind := ws.first;`<br>  `while ind is not null loop`<br>    `dbms_output.put_line('rows completed - '\|ws(ind).completed_rows);`<br>    `ind := ws.next(ind);`<br>  `end loop;`<br>`DBMS_DATAPUMP.detach(h1);`<br>`end;`<br>`/` |

7) Also for any errors you can check the alert log and query the DBA_RESUMABLE view.

|     |     |
| :--- | :--- |
| 1   | `select name, sql_text, error_msg from dba_resumable;` |

That’s all what I can think of at the moment, would add the queries to this post if I find another view which can be used to get the information of the datapump jobs.

### Share this:

- [[#|in**Share**.]]

- [저장](https://kr.pinterest.com/pin/create/button/?guid=G9dyY_ms8Ki8-2&url=https%3A%2F%2Fdatabaseinternalmechanism.com%2F2016%2F09%2F13%2Fhow-to-monitor-datapump-jobs%2F&media=https%3A%2F%2Fnitishanandsrivastava.files.wordpress.com%2F2016%2F10%2Fdownload.jpg&description=Queries%20to%20Monitor%20Datapump%20Jobs)
- [More](https://databaseinternalmechanism.com/2016/09/13/how-to-monitor-datapump-jobs/#)

.

[September 13, 2016](https://databaseinternalmechanism.com/2016/09/13/how-to-monitor-datapump-jobs/) in [Uncategorized](https://databaseinternalmechanism.com/category/uncategorized/). Tags: [Monitor Datapump](https://databaseinternalmechanism.com/tag/monitor-datapump/), [Monitor expdp](https://databaseinternalmechanism.com/tag/monitor-expdp/), [Monitor impdp](https://databaseinternalmechanism.com/tag/monitor-impdp/), [Oracle Datapump](https://databaseinternalmechanism.com/tag/oracle-datapump/)
