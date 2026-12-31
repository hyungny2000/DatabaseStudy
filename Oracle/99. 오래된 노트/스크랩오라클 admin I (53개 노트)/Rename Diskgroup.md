\----------------------
RDS_REDO->RDS_REDOT   
RDS_SDATA->RDS_SDATAT
RDS_UDATA->RDS_UDATAT
\----------------------

\--###################
\--##1.Dg UMOUNT
\--###################
asmcmd umount RDS_REDO
asmcmd umount RDS_SDATA
asmcmd umount RDS_UDATA

asmcmd umount BILL_REDO
asmcmd umount BILL_SDATA
asmcmd umount BILL_UDATA
asmcmd umount BILL_FRA

srvctl modify database -d ATBILL -nodiskgroup
srvctl modify database -d ATBILL -diskgroup DHUB_SDATA,DHUB_UDATA,DHUB_REDO

srvctl remove diskgroup -diskgroup BILL_SDATA
srvctl remove diskgroup -diskgroup BILL_UDATA
srvctl remove diskgroup -diskgroup BILL_FRA
srvctl remove diskgroup -diskgroup BILL_REDO

!!ERROR!!
\--> dg remove 먼저 하니까 db config dependancy에 의해서 error 발생
\[grid:n24rdsdb:+ASM|$ /export/home/grid\] srvctl remove diskgroup -diskgroup RDS_REDO
PRCA-1002 : Failed to remove CRS resource ora.RDS_REDO.dg for ASM Disk Group RDS_REDO
PRCR-1028 : Failed to remove resource ora.RDS_REDO.dg
PRCR-1072 : Failed to unregister resource ora.RDS_REDO.dg
CRS-2730: Resource 'ora.rdsdb.db' depends on resource 'ora.RDS_REDO.dg'

\--###################
\--##2.Dg RENAME
\--###################
renamedg dgname=RDS_REDO newdgname=RDS_REDOT asm_diskstring='/dev/rdsk/c0\*s1' verbose=true
renamedg dgname=RDS_SDATA newdgname=RDS_SDATAT asm_diskstring='/dev/rdsk/c0\*s1' verbose=true
renamedg dgname=RDS_UDATA newdgname=RDS_UDATAT asm_diskstring='/dev/rdsk/c0\*s1' verbose=true

renamedg dgname=BILL_UDATA newdgname=ATBILL_UDATA asm_diskstring='/dev/rdsk/c0\*s1' verbose=true
renamedg dgname=BILL_SDATA newdgname=ATBILL_SDATA asm_diskstring='/dev/rdsk/c0\*s1' verbose=true

renamedg dgname=BILL_REDO newdgname=ATBILL_REDO asm_diskstring='/dev/rdsk/c0\*s1' verbose=true
renamedg dgname=BILL_FRA newdgname=ATBILL_FRA asm_diskstring='/dev/rdsk/c0\*s1' verbose=true

\--###################
\--##3.Dg MOUNT
\--###################
asmcmd mount RDS_REDOT
asmcmd mount RDS_SDATAT
asmcmd mount RDS_UDATAT

ASMCMD \[+\] > lsdg
dg name 변경 확인

\--###################
\--##3.DB MOUNT RENMAE
\--###################
1) pfile에서 Control FILE 변경
\*.control_files='+RDS_SDATA/RDSDB/CONTROLFILE/~'  --> \*.control_files='+RDS_SDATAT/RDSDB/~'

2) startup mount
3) datafile / redo file RENAME

SELECT 'alter database rename file '''||name||''' to '''||replace(name, '+BILL', '+ATBILL')||''';' from v$datafile;
SELECT 'alter database rename file '''||member||''' to '''||replace(member, '+BILL', '+ATBILL')||''';' from v$logfile;
SELECT 'alter database rename file '''||name||''' to '''||replace(name, '+BILL', '+ATBILL')||''';' from v$tempfile where name like '+BILL%';

alter database rename file '+RDS_SDATA/RDSDB/DATAFILE/ts_rds_part_data_01.341.926788199' to '+RDS_SDATAT/RDSDB/DATAFILE/ts_rds_part_data_01.341.926788199';
alter database rename file '+RDS_SDATA/RDSDB/DATAFILE/ts_rds_part_data_01.345.926788477' to '+RDS_SDATAT/RDSDB/DATAFILE/ts_rds_part_data_01.345.926788477';
alter database rename file '+RDS_SDATA/RDSDB/DATAFILE/undotbs1.273.926712321' to '+RDS_SDATAT/RDSDB/DATAFILE/undotbs1.273.926712321';
alter database rename file '+RDS_SDATA/RDSDB/DATAFILE/undotbs1.280.925810199' to '+RDS_SDATAT/RDSDB/DATAFILE/undotbs1.280.925810199';
alter database rename file '+RDS_REDO/RDSDB/redo101_a.log' to '+RDS_REDOT/RDSDB/redo101_a.log';
alter database rename file '+RDS_REDO/RDSDB/redo102_a.log' to '+RDS_REDOT/RDSDB/redo102_a.log';
alter database rename file '+RDS_REDO/RDSDB/redo103_a.log' to '+RDS_REDOT/RDSDB/redo103_a.log';
.
.

\--###################
\--##4.DB OPEN 확인
\--###################
alter database open

!!ERROR!!
\--> database open 시  BCT 기능으로 error  발생
Wed Dec 07 17:33:03 2016
CHANGE TRACKING is enabled for this database, but the
change tracking file can not be found. Recreating the file.
Wed Dec 07 17:33:03 2016
Errors in file /oralog/diag/rdbms/rdsdb/RDSDB/trace/RDSDB_ora_27944.trc:
ORA-19751: could not create the change tracking file
ORA-19750: change tracking file: '+RDS_SDATA/RDSDB/CHANGETRACKING/ctf.274.926118203'
ORA-17502: ksfdcre:1 Failed to create file +RDS_SDATA/RDSDB/CHANGETRACKING/ctf.274.926118203
ORA-17501: logical block size 4294967295 is invalid
ORA-15001: diskgroup "RDS_SDATA" does not exist or is not mounted
ORA-17503: ksfdopn:2 Failed to open file +RDS_SDATA/RDSDB/CHANGETRACKING/ctf.274.926118203
ORA-15001: diskgroup "RDS_SDATA" does not exist or is not mounted
ORA-15001: diskgroup "RDS_SDATA" does not exist or is not mounted
ORA-19751 signalled during: alter database open...

\--> block change tracking 끄기
alter database disable block change tracking

\--###################
\--##기타 추가 작업
\--###################
\[grid:n24rdsdb:+ASM|$ /export/home/grid\] srvctl config database -db rdsdb
Database unique name: RDSDB
Database name: RDSDB
Oracle home: /oracle/app/oracle/product/12.1.0
Oracle user: oracle
Spfile: /oracle/app/oracle/product/12.1.0/dbs/initRDSDB.ora
Password file: /oracle/app/oracle/product/12.1.0/dbs/orapwRDSDB
Domain:
Start options: open
Stop options: immediate
Database role: PRIMARY
Management policy: AUTOMATIC
Disk Groups: RDS_SDATA,RDS_REDO,RDS_UDATA,RDS_SDATAT,RDS_REDOT,RDS_UDATAT
.
.

\[grid:n24rdsdb:+ASM|$ /export/home/grid\] srvctl modify database -db rdsdb -diskgroup RDS_SDATAT,RDS_REDOT,RDS_UDATAT

1) crs dg 속성  삭제

srvctl remove diskgroup -diskgroup RDS_REDO
srvctl remove diskgroup -diskgroup RDS_SDATA
srvctl remove diskgroup -diskgroup RDS_UDATA

2) temp 재생성
