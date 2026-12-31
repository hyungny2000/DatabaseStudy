---
source: https://www.red-gate.com/simple-talk/sql/oracle/convert-single-instance-to-rac-part-1-duplicate-db-using-rman/
---
# Convert Single Instance to RAC – Part 1: Duplicate DB using RMAN

This article is for users of Oracle Database version 10g+ who want to convert their Oracle single instance database to RAC. I will provide detailed procedure for converting non-RAC database to RAC and we will use Oracle Automatic storage management (ASM) as shared storage. In general, if the database is small then you can consider installing a new RAC database…

This article is for users of Oracle Database version 10g+ who want to convert their Oracle single instance database to RAC.  I will provide detailed procedure for converting non-RAC database to RAC and we will use Oracle Automatic storage management (ASM) as shared storage.

In general, if the database is small then you can consider installing a new RAC database and export/import your current database. If the database is large then using RMAN for migration would be one of the preferred methods.  If your single instance database is running an older version (than 10g) and you want to migrate to a higher RAC version then the preferred method is to fist upgrade your existing single instance database, test the upgraded database and then migrate to RAC.

![[Evernote/스크랩오라클 설치 (27개 노트)/img/unknown_filename 1.png|380]]

In most of the cases, users want to create a new environment for RAC and we are assuming that the below prerequisites are met, and the RAC environment is already installed with ASM as shared storage and ready for database migration.

Prerequisites on all the nodes in the cluster

- Install and configure Clusterware

- Install and configure Automatic Storage Management (ASM)
- Install Oracle Database Software
- Standalone database and RAC must be on same Database version

Please refer to the [Oracle Documentation](https://docs.oracle.com/cd/B28359_01/rac.111/b28252/install_rac.htm#TDPRC003) for operating system specific installation and configuration. Also refer to the Metalink note [ASM Technical Best Practices ID 265633.1](https://support.oracle.com/CSP/main/article?cmd=show&type=NOT&id=265633.1) (requires a login) for ASM disk group creation based upon on the operating system and type of storage.

## Method to convert single instance to RAC

We have different ways to migrate non-RAC to RAC. Here we are using the _DUPLICATE DATABASE_ feature of RMAN to migrate single instance non-ASM database to RAC Server, which is using ASM as shared storage. Using this manual method you have full control on the duplication process. In case of any issues/errors, you just need to fix the failed setup and you do not need to redo the whole process.

We are using a two phase approach to migrate non-RAC to RAC:

1. **Duplicate single instance Non-ASM database to ASM using RMAN**

- **Manually Convert single-instance to RAC.**

Overview of Non-RAC environment

|     |     |     |     |
| --- | --- | --- | --- |
| **Hostname** | **Database Name** | **Instance Name** | **Database Storage** |
| orasrv | DBORA | DBORA | ext3 |

Overview of RAC environment

|     |     |     |     |
| --- | --- | --- | --- |
| **Hostname** | **Database Name** | **Instance Name** | **Database Storage** |
| orarac1 | ORADB | ORADB1 | ASM |
| orarac2 | ORADB | ORADB2 | ASM |

If you prefer you can keep same name for RAC database. I am using a different database name in RAC environment to avoid confusion.

Please replace the xxxxxxx with actual password in below steps

**1.1 Estimate used space for Non-RAC database:**

Run the below query on Non-RAC to estimate used space and make sure you have enough space on RAC environment.

|     |     |
| --- | --- |
| 1   | SYS@DBORA\> SelectDF.TOTAL/1073741824 "DataFile Size GB", LOG.TOTAL/1073741824 "Redo Log Size GB", CONTROL.TOTAL/1073741824 "Control File Size GB", (DF.TOTAL + LOG.TOTAL + CONTROL.TOTAL)/ 1073741824 "Total Size GB" from dual, (select sum(a.bytes) TOTAL from dba_data_files a) DF, (select sum(b.bytes) TOTAL from v$log b) LOG, (select sum((cffsz+1)\*cfbsz) TOTAL from x$kcccf c) CONTROL; |

**1.2 Create password file and init.ora file for RAC environment:**

Make sure you set the ORACLE_SID and ORACLE_HOME and create password file under $ORACLE_HOME/dbs

|     |     |
| --- | --- |
| 1<br>2<br>3 | \[oracle@orarac1\]$ export ORACLE_SID\=ORADB<br>\[oracle@orarac1\]$ export ORACLE_HOME\=/home/oracle/product/v10204<br>\[oracle@orarac1\]$ orapwd file\= $ORACLE_HOME/dbs/orapwORADB password\=xxxxxxx |

Create initORADB.ora file under $ORACLE_HOME/dbs on RAC node1. Please note that we have two ASM diskgroups i.e. +DATA, +FLASH, If you are using different names replace the diskgroup names.

The below initORADB.ora file has minimum settings. Refer to your Non-RAC init.ora file and set the required parameters.

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45 | \[oracle@orarac1\]$  cat $ORACLE_HOME/dbs/initORADB.ora<br><span style\="color: #000000;"\>##############################################################</span\><br># FILE : initORADB.ora<br># DATABASE NAME : ORADB<br>##############################################################<br># Set the RAC database name<br>db_name \="ORADB"<br>instance_name \=ORADB<br><br># set the location of the duplicate clone control file.<br>control_files \=‘+DATA’, ‘+FLASH’<br><br>#set the below parameters for default location of data files<br>db_create_file_dest\='+DATA'<br><br>#set the below parameters for default location of recovery area<br>db_recovery_file_dest\='+FLASH'<br><br># set below parameter to create two members for each redo<br>db_create_online_dest_1\=’+DATA’<br>db_create_online_dest_2\=’+FLASH’<br><br># set two destinations if you want to multiplex the archive logs<br>log_archive_dest_1\='location=+DATA'<br>log_archive_dest_2\='location=+FLASH'<br><br># set the location as per your environment<br>log_archive_dest_1\='LOCATION=+FLASH’<br>log_archive_format='arch\_%r\_%s\_%t.arc'<br>audit_file_dest \=/home/oracle/admin/ORADB/adump<br>background_dump_dest\=/home/oracle/admin/ORADB/bdump<br>core_dump_dest \=/home/oracle/admin/ORADB/cdump<br>user_dump_dest \=/home/oracle/admin/ORADB/udump<br><br># In case of 11g set below parameter as per your environment<br># diagnostic_dest\= /home/apps/oracle<br><br>#Set the below to the same as the production target<br>db_block_size \= 8192<br>sga_target\=537919488<br>remote_login_passwordfile\=exclusive<br>undo_management \=AUTO<br>undo_retention \=10800<br>undo_tablespace \=UNDOTBS1<br>compatible \= 10.2.0.4.0 |

We are not using DB_FILE_NAME_CONVERT, LOG_FILE_NAME_CONVERT parameters as most of the databases have data/redo files in multiple directories.

**1.3 Configure Oracle Listener and tnsnames.ora file**

Create a static listener for RAC node1 under $ORACLE_HOME/network/admin and reload because auxiliary database will not register itself with the listener:

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9 | <span style\="font\-family: Calibri;"\>\[oracle@orarac1\]$  cat $ORACLE_HOME/network/admin/listener.ora                     </span\><br>SID_LIST_LISTENER \=<br>(SID_LIST \=<br>(SID_DESC \=<br>(GLOBAL_DBNAME \= ORADB)<br>(ORACLE_HOME \= /home/oracle/product/v10204)<br>(SID_NAME \= ORADB)<br>)<br>) |

Add TNS entry in $ORACLE_HOME/network/admin/tnsnames.ora file on Non-RAC Server:

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9 | \[oracle@orasrv\]$ cat $ORACLE_HOME/network/admin/tnsnames.ora<br>ORADB \=<br>(DESCRIPTION \=<br>(ADDRESS \= (PROTOCOL \= TCP)(HOST \= orarac1)(PORT \= 1521))<br>(CONNECT_DATA \=<br>(SERVER \= DEDICATED)<br>(SERVICE_NAME \= ORADB)<br>)<br>) |

**1.4 Start the database in nomount and test the connectivity**
Start the auxiliary database in _NOMOUNT_ mode on RAC node1

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20 | \[oracle@orarac1\]$ export ORACLE_SID\=ORADB<br>\[oracle@orarac1\]$ export ORACLE_HOME\=/home/oracle/product/v10204<br>\[oracle@orarac1\>sqlplus /nolog<br><br>SQL\*Plus: Release 10.2.0.4.0 \- Production on Thu Jan 19 12:42:16 2012<br><br>Copyright (c) 1982, 2007, Oracle.  All Rights Reserved.<br><br>SQL\> connect / as sysdba<br>Connected to an idle instance.<br>SQL\> startup nomount<br>ORACLE instance started.<br><br>Total System Global Area  541065216 bytes<br>Fixed Size                  2085288 bytes<br>Variable Size             289410648 bytes<br>Database Buffers          239075328 bytes<br>Redo Buffers               10493952 bytes<br>SQL\>exit<br>\[oracle@orarac1\]$ |

Test your Sql\*Net connections from Non-RAC Server and you must be able to connect to the ORADB database on RAC Node1.

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11 | \[oracle@orasrv\]$ sqlplus sys/xxxxxxx@ORADB as sysdba<br><br>SQL\*Plus: Release 10.2.0.4.0 \- Production on Thu Jan 19 14:29:23 2012<br><br>Copyright (c) 1982, 2007, Oracle.  All Rights Reserved.<br><br>Connected to:<br>Oracle Database 10g Enterprise Edition Release 10.2.0.4.0 \- 64bit Production<br>With the Partitioning, OLAP, Data Mining and Real Application Testing options<br><br>SQL\> |

Here we are using RMAN catalog and testing the connection to RMAN Database too.

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11 | \[oracle@orasrv\]$ sqlplus  rman /xxxxxxx@rmancat<br><br>SQL\*Plus: Release 10.2.0.4.0 \- Production on Thu Jan 19 14:29:23 2012<br><br>Copyright (c) 1982, 2007, Oracle.  All Rights Reserved.<br><br>Connected to:<br>Oracle Database 10g Enterprise Edition Release 10.2.0.4.0 \- 64bit Production<br>With the Partitioning, OLAP, Data Mining and Real Application Testing options<br><br>SQL\> |

 
**1.5 Take a backup of Non-RAC Database:**

Take a backup of your database and archive logs using below script. Here we are backing the database to a NFS file system/ backup/rman/ORADB.

|     |     |
| --- | --- |
| 1   | \[oracle@orasrv\]$  <code\>rman TARGET / CATALOG rman/xxxxx@rmancat</code\> RMAN\> run{ run { allocate channel d1 type disk; allocate channel d2 type disk; backup  database format '/backup/rman/ORADB/dbsdf_online\_%d_t%t_s%s_p%p.rmn'; sql "alter system archive log current"; backup archivelog all delete input format '/backup/rman/ORADB/archdf\_%d_t%t_s%s_p%p.rmn'; release channel d1; release channel d2; } |

The RMAN multiplexing will help to decrease the backup time. If the database is large, allocate more _channels_ and use set optimal value for _filesperset_ and _maxopenfiles_. But please note that increasing _filesperset, maxopenfiles_ values increases process memory requirement.

In RMAN, the FILESPERSET parameter determines how many datafiles to put in each backup set and MAXOPENFILES parameter of ALLOCATE CHANNEL defines how many datafiles RMAN can read from simultaneously.

Once the backup is completed you can either mount the backup file system or copy the backup files for duplicate process on RAC environment. If you are copying the files ensure that you create the same directory structure and copy the backup files:

|     |     |
| --- | --- |
| 1<br>2 | \[oracle@orarac1\]$ mkdir /backup/rman/ORADB<br>\[oracle@orarac1\]$ scp oracle@orasrv:/backup/rman/ORADB/\*.rmn /backup/rman/ORADB |

**1.6 Duplicate the database to RAC server** 

In order to duplicate you must connect to the target database and auxiliary database started in NOMOUNT mode and also RMAN catalog, if you are using it.

As part of duplication process, RMAN restores the target data files to the duplicate database and performs the recovery using all available backups and archive logs.  After recovery is completed RMAN restarts the duplicate database (auxiliary database) and opens with the RESETLOGS option and generates a new DBID for duplicate database.           

(i) **Place the data files in one diskgroup** :  If you want to place all data files in one diskgroup then make sure you have set db_create_file_dest parameter in init.ora file

Here is the duplicate database script:

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18 | \[oracle@orasrv\]$ <span style\="font\-family: Courier New;"\>cat dup_ORADB.rmn</span\><br>connect catalog rman/xxxxxxxx@rmancat<br>connect target /<br>connect auxiliary sys/xxxxxxx@ORADB<br>run{<br>allocate channel d1 device type disk;<br>allocate channel d2 device type disk;<br>allocate auxiliary channel a1 device type disk;<br>allocate auxiliary channel a2 device type disk;<br>duplicate target database to ORADB<br>pfile\=/home/oracle/product/v10204/dbs/initORADB.ora<br>logfile<br>group 1 ('+DATA','+FLASH') SIZE 50M reuse,<br>group 2 ('+DATA','+FLASH') SIZE 50M reuse;<br>release channel d1;<br>release channel d2;<br>}<br>exit; |

Run database duplication script as below:

|     |     |
| --- | --- |
| 1   | \[oracle@orasrv\]$ $ORACLE_HOME/bin/rman cmdfile dup_ORADB.rmn \| tee dup_ORADB.rmn |

(ii) **Place the data files in different diskgroups:**  If you have more than one diskgroup and want to place data files across different disk groups then prepare the duplication script using below command.

Here we are generating the _SET NEWNAME_ command for each datafile in the database using below script:

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12 | SYS@DBORA\> set head off<br>SYS@DBORA\> set pagesize 100<br>SYS@DBORA\> SQL\>  select 'set newname for datafile '\|file_id\|' to '''\|'+DATA'\|''';' from dba_data_files;<br><br>set newname for datafile 1 to '+DATA';<br>set newname for datafile 2 to '+DATA';<br>set newname for datafile 3 to '+DATA';<br>set newname for datafile 4 to '+DATA';<br>set newname for datafile 5 to '+DATA';<br>set newname for datafile 6 to '+DATA';<br><br>6 rows selected. |

Here we are generating the _SET NEWNAME_ command for each tempfile in the database using below script:

|     |     |
| --- | --- |
| 1<br>2 | SYS@DBORA \>  select 'set newname for tempfile  '\|file_id\|' to '''\|'+DATA'\|''';' from dba_temp_files;<br>set newname for tempfile  1 to '+DATA'; |

Replace the diskgroup name that you want to place the data/temp files.

For ex: – we are placing the data files as below.

datafile1, datafile 2, datafile3 – +DATA1
datafile 4, datafile 5, datafile 6 – +DATA2
tempfile                           – +DATA2

Prepare the duplicate database script:

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24 | \[oracle@orasrv\]$ cat dup_ORADB.rmn<br>connect catalog rman/xxxxxxxx@rmancat<br>connect target /<br>connect auxiliary sys/xxxxxxx@ORADB<br>run{<br>allocate channel d1 device type disk;<br>allocate channel d2 device type disk;<br>allocate auxiliary channel a1 device type disk;<br>allocate auxiliary channel a2 device type disk;<br>set newname for datafile 1 to '+DATA1';<br>set newname for datafile 2 to '+DATA1';<br>set newname for datafile 3 to '+DATA1';<br>set newname for datafile 4 to '+DATA2';<br>set newname for datafile 5 to '+DATA2';<br>set newname for datafile 6 to '+DATA2';<br>duplicate target database to ORADB<br>pfile\=/home/oracle/product/v10204/dbs/initORADB.ora<br>logfile<br>group 1 ('+DATA','+FLASH') SIZE 50M reuse,<br>group 2 ('+DATA','+FLASH') SIZE 50M reuse;<br>release channel d1;<br>release channel d2;<br>}<br>exit; |

Run database duplication script as below:

|     |     |
| --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38 | \[oracle@orasrv\]$ $ORACLE_HOME/bin/rman cmdfile dup_ORADB.rmn \| tee dup_ORADB.rmn<br><br>Copyright (c) 1982, 2007, Oracle.  All rights reserved.<br><br>RMAN\> connect catalog \*<br>2\> connect target \*<br>3\> connect auxiliary \*<br>4\> run{<br>5\> allocate channel d1 device type disk;<br>6\> allocate channel d2 device type disk;<br>7\> allocate auxiliary channel a1 device type disk;<br>8\> allocate auxiliary channel a2 device type disk;<br>9\> set newname for datafile 1 to '+DATA';<br>10\> set newname for datafile 2 to '+DATA';<br>11\> set newname for datafile 3 to '+DATA';<br>12\> set newname for datafile 4 to '+DATA1';<br>13\> set newname for datafile 5 to '+DATA1';<br>14\> set newname for datafile 6 to '+DATA1';<br>15\> set newname for tempfile 1 to '+DATA1';<br>16\> duplicate target database to ORADB<br>17\> pfile\=/home/oracle/product/v10204/dbs/initORADB.ora<br>18\> logfile<br>19\> group 1 ('+DATA','+FLASH') size 50M reuse,<br>20\> group 2 ('+DATA','+FLASH') size 50M reuse;<br>21\> release channel d1;<br>22\> release channel d2;<br>23\> }<br>24\> exit;<br>Connected to recovery catalog database<br><br>connected to target database: DBORA (DBID\=10026343621)<br><br>connected to auxiliary database: ORADB (not mounted)<br><br>allocated channel: d1<br>channel d1: sid\=201 devtype\=DISK<br><br>\---- (Some detail removed for brevity) ---- |

We have duplicated single instance Non-ASM database from ‘orasrv’ server into ASM storage on orarac1 server.  [In part 2](https://allthingsoracle.com/convert-single-instance-to-rac-part-2-manually-convert-to-rac/) I explain to to convert the single instance database to RAC.
