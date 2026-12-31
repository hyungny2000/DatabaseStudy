상황
2-NODE RAC에 RACSRC, TESTDB 두 개의 DB가 설치되어 있다. 리허설 기간에 한정하여 TESTDB로 붙어서 사용하던 APP가 TNSNAME, PORT 등의 설정 변경 없이 RACSRC를 보게 설정해야 하는 상황이다. RACSRC DB의 SERVICE, SID를 TESTDB와 같게 변경하면 된다.
제약사항
NID는 DB가 깨질 위험이 있어 윗선에서 사용을 금지했다.

1.SPFILE 확인 및 현재의 spfile을 pfile로 백업

SQL> show parameter spfile;

NAME                                 TYPE        VALUE
\------------------------------------ ----------- ------------------------------
spfile                               string      +TESTDATA/testdb/spfiletestdb.
                                                 ora

SQL> create pfile='initRACSRC_0509.ora' from spfile;

File created.

2.service_names을 원래의 racsrc가 아닌 testdb로 바꿈

SQL> alter system set service_names='testdb';

System altered.

3.service_names 파라미터를 바꾼 상태에서 pfile 생성

SQL> create pfile='initRACSRC_SVCNAME.ora' from spfile;

4.전 노드 shutdown

\[oracle@racsrc01 ~\]$ srvctl stop database -d racsrc
\[oracle@racsrc01 ~\]$ cd $ORACLE_HOME/dbs
\[oracle@racsrc01 dbs\]$ ls -rlt
total 44
\-rw-r--r--. 1 oracle oinstall 2851 May 15  2009 init.ora
\-rw-r-----. 1 oracle oinstall 1536 Mar 14 02:01 orapwracsrc1
\-rw-r-----. 1 oracle oinstall   39 Mar 14 02:04 initracsrc1.ora
\-rw-r--r--. 1 oracle dba      1323 Apr 13 22:27 initracsrc1_backup
\-rw-r--r--. 1 oracle dba      1323 Apr 13 22:27 initracsrc1_backup.ora
\-rw-r-----. 1 oracle oinstall 1536 May  9 00:59 orapwtestdb1
\-rw-r-----. 1 oracle oinstall   43 May  9 01:01 inittestdb1.ora
\-rw-rw----. 1 oracle dba      1544 May  9 10:56 hc_testdb1.dat
\-rw-r--r--. 1 oracle dba      1460 May  9 11:03 initRACSRC_0509.ora
\-rw-r--r--. 1 oracle dba      1485 May  9 11:04 initRACSRC_SVCNAME.ora
\-rw-rw----. 1 oracle dba      1544 May  9 11:06 hc_racsrc1.dat

5..bash_profile을 실행하여 ORACLE_SID를 testdb로 교체

\[oracle@racsrc01 dbs\]$ db_env

               Product
               ===========
               1. racsrc1
               2. testdb1

select >
2
selected testdb1

6.initRACSRC_SVCNAME.ora 백업 후 편집

\[oracle@racsrc01 dbs\]$ ls -rlt
total 44
\-rw-r--r--. 1 oracle oinstall 2851 May 15  2009 init.ora
\-rw-r-----. 1 oracle oinstall 1536 Mar 14 02:01 orapwracsrc1
\-rw-r-----. 1 oracle oinstall   39 Mar 14 02:04 initracsrc1.ora
\-rw-r--r--. 1 oracle dba      1323 Apr 13 22:27 initracsrc1_backup
\-rw-r--r--. 1 oracle dba      1323 Apr 13 22:27 initracsrc1_backup.ora
\-rw-r-----. 1 oracle oinstall 1536 May  9 00:59 orapwtestdb1
\-rw-r-----. 1 oracle oinstall   43 May  9 01:01 inittestdb1.ora
\-rw-rw----. 1 oracle dba      1544 May  9 10:56 hc_testdb1.dat
\-rw-r--r--. 1 oracle dba      1460 May  9 11:03 initRACSRC_0509.ora
\-rw-r--r--. 1 oracle dba      1485 May  9 11:04 initRACSRC_SVCNAME.ora
\-rw-rw----. 1 oracle dba      1544 May  9 11:06 hc_racsrc1.dat
\[oracle@racsrc01 dbs\]$ cp initRACSRC_SVCNAME.ora initRACSRC_SVCNAME.ora_backup
\[oracle@racsrc01 dbs\]$ vi initRACSRC_SVCNAME.ora

:%s/^racsrc/testdb/g
<- db_name과 control_files은 절대 수정해선 안된다. SID와 SERVICE_NAME은 TESTDB이나 
    DB 자체는 RACSRC를 보게 해야 하기 때문이다. 

:wq

7.1개 노드에서만 STARTUP PFILE하여 정상여부 확인

SQL> startup pfile='$ORACLE_HOME/dbs/initRACSRC_SVCNAME.ora';
ORACLE instance started.

Total System Global Area  271437824 bytes
Fixed Size                  2252336 bytes
Variable Size             213909968 bytes
Database Buffers           50331648 bytes
Redo Buffers                4943872 bytes
Database mounted.
Database opened.
SQL> select file_name from dba_data_files;

FILE_NAME
\--------------------------------------------------------------------------------
+DATA/racsrc/datafile/users.259.938570053
+DATA/racsrc/datafile/undotbs1.258.938570053
+DATA/racsrc/datafile/sysaux.257.938570053
+DATA/racsrc/datafile/system.256.938570051
+DATA/racsrc/datafile/example.264.938570225
+DATA/racsrc/datafile/undotbs2.265.938570495
+DATA/racsrc/datafile/ts_app_data_01.269.943526639
+DATA/racsrc/datafile/ts_app_data_01.270.943526737
+DATA/racsrc/datafile/ts_app_data_01.271.943526891
+DATA/racsrc/datafile/ts_app_data_01.272.943526991

10 rows selected.

<-- RACSRC의 DB모양으로 바뀐 것을 확인할 수 있으면 된다.

8.SPFILE 생성 후 SHUTDOWN

SQL> create spfile='+DATA' from pfile='/u01/app/oracle/product/11.2.0/dbhome_1/dbs/initRACSRC_SVCNAME.ora';

File created.

SQL> shutdown immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> exit

9.SPFILE 변경여부 확인하고 자동 변경 안되었으면 SPFILE 등록

Disconnected from Oracle Database 11g Enterprise Edition Release 11.2.0.4.0 - 64bit Production
With the Partitioning, Real Application Clusters, Automatic Storage Management, OLAP,
Data Mining and Real Application Testing options
\[oracle@racsrc01 dbs\]$ srvctl config database -d racsrc
Database unique name: racsrc
Database name: racsrc
Oracle home: /u01/app/oracle/product/11.2.0/dbhome_1
Oracle user: oracle
Spfile: +DATA/racsrc/spfileracsrc.ora <-- SPFILE이 변경되지 않은 그대로이므로 방금 생성한 SPFILE로 등록해야 한다.
Domain:
Start options: open
Stop options: immediate
Database role: PRIMARY
Management policy: AUTOMATIC
Server pools: racsrc
Database instances: racsrc1,racsrc2
Disk Groups: DATA,FRA
Mount point paths:
Services:
Type: RAC
Database is administrator managed
\[oracle@racsrc01 dbs\]$ srvctl modify database -d racsrc -p '+DATA/racsrc/parameterfile/spfile.275.943531983' <-- SPFILE등록
\[oracle@racsrc01 dbs\]$ srvctl config database -d racsrc
Database unique name: racsrc
Database name: racsrc
Oracle home: /u01/app/oracle/product/11.2.0/dbhome_1
Oracle user: oracle
Spfile: +DATA/racsrc/parameterfile/spfile.275.943531983 <-- 변경 확인
Domain:
Start options: open
Stop options: immediate
Database role: PRIMARY
Management policy: AUTOMATIC
Server pools: racsrc
Database instances: racsrc1,racsrc2
Disk Groups: DATA,FRA
Mount point paths:
Services:
Type: RAC
Database is administrator managed

10.srvctl상에 인스턴스 정보 변경
\-> SID를 racsrc1,2에서 testdb1,2로 변경했기 때문에 srvctl에도 변경해야 한다.

\[oracle@racsrc01 dbs\]$ srvctl remove instance -d racsrc -i racsrc1
Remove instance from the database racsrc? (y/\[n\]) y
\[oracle@racsrc01 dbs\]$ srvctl remove instance -d racsrc -i racsrc2
Remove instance from the database racsrc? (y/\[n\]) y
\[oracle@racsrc01 dbs\]$ srvctl add instance -d racsrc -i testdb1 -n racsrc01 <-- 인스턴스와 호스트를 꼭 지정해야 한다
\[oracle@racsrc01 dbs\]$ srvctl add instance -d racsrc -i testdb2 -n racsrc02
\[oracle@racsrc01 dbs\]$ srvctl config database -d racsrc
Database unique name: racsrc
Database name: racsrc
Oracle home: /u01/app/oracle/product/11.2.0/dbhome_1
Oracle user: oracle
Spfile: +DATA/racsrc/parameterfile/spfile.275.943531983
Domain:
Start options: open
Stop options: immediate
Database role: PRIMARY
Management policy: AUTOMATIC
Server pools: racsrc
Database instances: testdb1,testdb2
Disk Groups: DATA,FRA
Mount point paths:
Services:
Type: RAC
Database is administrator managed

11.srvctl로 전 노드 DB기동 및 확인

\[oracle@racsrc01 dbs\]$ srvctl start database -d racsrc
\[oracle@racsrc01 dbs\]$ sqlplus / as sysdba

SQL\*Plus: Release 11.2.0.4.0 Production on Tue May 9 12:34:07 2017

Copyright (c) 1982, 2013, Oracle.  All rights reserved.

Connected to:
Oracle Database 11g Enterprise Edition Release 11.2.0.4.0 - 64bit Production
With the Partitioning, Real Application Clusters, Automatic Storage Management, OLAP,
Data Mining and Real Application Testing options

SQL> select instance_name,status from gv$instance;

INSTANCE_NAME    STATUS
\---------------- ------------
testdb1          OPEN
testdb2          OPEN <-- SID 변경 확인

SQL> show parameter spfile;

NAME                                 TYPE        VALUE
\------------------------------------ ----------- ------------------------------
spfile                               string      +DATA/racsrc/parameterfile/spf
                                                 ile.275.943531983 <-- SPFILE 물린 거 확인

SQL> select file_name from dba_data_files
  2  ;

FILE_NAME
\--------------------------------------------------------------------------------
+DATA/racsrc/datafile/users.259.938570053
+DATA/racsrc/datafile/undotbs1.258.938570053
+DATA/racsrc/datafile/sysaux.257.938570053
+DATA/racsrc/datafile/system.256.938570051
+DATA/racsrc/datafile/example.264.938570225
+DATA/racsrc/datafile/undotbs2.265.938570495
+DATA/racsrc/datafile/ts_app_data_01.269.943526639
+DATA/racsrc/datafile/ts_app_data_01.270.943526737
+DATA/racsrc/datafile/ts_app_data_01.271.943526891
+DATA/racsrc/datafile/ts_app_data_01.272.943526991

10 rows selected.
<-- DB는 RACSRC를 보고 있다. 원하는대로 되었다.
