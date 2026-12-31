0) 전제조건
\- 이관할 데이터파일의 총 용량만큼 파일시스템에 여유공간이 있어야 한다.
  - SQL\] select sum(bytes)/1024/1024/1024 GB from dba_data_files;
  - $ df -h

1) 컨트롤파일 백업

alter database backup controlfile to trace -- 트레이스 백업

ALTER DATABASE BACKUP CONTROLFILE TO '/u01/app/oracle/product/11.2.0/dbhome_1/dbs/control01.ctl'; -- 바이너리 백업

2) 파라미터 파일 백업

create pfile='/u01/app/oracle/product/11.2.0/dbhome_1/dbs/initOGGTEST01_0726.ora' from spfile;

3) 데이터 파일, 언두, 리두, 템프파일 복사 스크립트 생성

set linesize 200
set pagesize 10000
select 'cp '||file_name||' /u01/app/oracle/product/11.2.0/dbhome_1/dbs'||replace(substr(file_name, instr(file_name, '/', 1,3),length(file_name)), '.', '\_')||'' as rename_sql
from (
select file_name from dba_data_files
union all
select member from v$logfile
union all
select file_name from dba_temp_files);

set linesize 200
set pagesize 10000
select 'alter database rename datafile '''||file_name||''' to ''/u01/app/oracle/product/11.2.0/dbhome_1/dbs'||replace(substr(file_name, instr(file_name, '/', 1,3),length(file_name)), '.', '\_')||''';' as rename_sql
from (
select file_name from dba_data_files
union all
select member from v$logfile
union all
select file_name from dba_temp_files);

4) 데이터베이스 shutdown

shutdown immediate;

5) 데이터파일 복사

grid\]asmcmd

cp +DATA/oggtest1/datafile/users.259.942008885 /u01/app/oracle/product/11.2.0/dbhome_1/dbs/users_259_942008885
cp +DATA/oggtest1/datafile/undotbs1.258.942008885 /u01/app/oracle/product/11.2.0/dbhome_1/dbs/undotbs1_258_942008885
cp +DATA/oggtest1/datafile/sysaux.257.942008885 /u01/app/oracle/product/11.2.0/dbhome_1/dbs/sysaux_257_942008885
....

에러 사항 - 여기서 뭐가 잘못된 거 같다.
ASMCMD> copying +APP_UDATA/oggtest1/datafile/ts_app_data_01.264.942582993 -> /u01/app/oracle/product/11.2.0/dbhome_1/dbs/ts_app_data_01_264_942582993
ASMCMD-8016: copy source '+APP_UDATA/oggtest1/datafile/ts_app_data_01.264.942582993' and target '/u01/app/oracle/product/11.2.0/dbhome_1/dbs/ts_app_data_01_264_942582993' failed
ORA-19502: write error on file "/u01/app/oracle/product/11.2.0/dbhome_1/dbs/ts_app_data_01_264_942582993", block number 26240 (block size=8192)
ORA-15120: ASM file name '/u01/app/oracle/product/11.2.0/dbhome_1/dbs/ts_app_data_01_264_942582993' does not begin with the ASM prefix character
ORA-06512: at "SYS.X$DBMS_DISKGROUP", line 415
ORA-06512: at line 3 (DBD ERROR: OCIStmtExecute)
ASMCMD> ASMCMD-8102: no connection to Oracle ASM; command requires Oracle ASM to run
ASMCMD> ASMCMD-8102: no connection to Oracle ASM; command requires Oracle ASM to run

6) 파라미터파일 편집

vi /u01/app/oracle/product/11.2.0/dbhome_1/dbs/initOGGTEST01_0726.ora

#\*.control_files='+DATA/oggtest1/controlfile/current.260.942008967','+FRA/oggtest1/controlfile/current.256.942008967'
\*.control_files='/u01/app/oracle/product/11.2.0/dbhome_1/dbs/control01.ctl'

7) db startup mount

startup mount pfile=''/u01/app/oracle/product/11.2.0/dbhome_1/dbs/initOGGTEST01_0726.ora';

8) datafile rename

alter database rename file '+DATA/oggtest1/datafile/users.259.942008885' to '/u01/app/oracle/product/11.2.0/dbhome_1/dbs/users_259_942008885';
alter database rename file '+DATA/oggtest1/datafile/undotbs1.258.942008885' to '/u01/app/oracle/product/11.2.0/dbhome_1/dbs/undotbs1_258_942008885';
alter database rename file '+DATA/oggtest1/datafile/sysaux.257.942008885' to '/u01/app/oracle/product/11.2.0/dbhome_1/dbs/sysaux_257_942008885';

9) Open DB

alter database open;
