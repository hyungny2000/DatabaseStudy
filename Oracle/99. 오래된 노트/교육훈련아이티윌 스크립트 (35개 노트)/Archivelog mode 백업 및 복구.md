**0) Archivelog Mode인지 아닌지를 체크함**
       진짜 Archivelog mode이긴 한 건지 체크해야 함

SQL> archive log list;

**1) Nologging 상태의 테이블스페이스 조회 및 logging으로의 전환**

SQL> select tablespace_name, logging from dba_tablespaces;
TABLESPACE_NAME                LOGGING
\------------------------------ ---------
SYSTEM                         LOGGING
SYSAUX                         LOGGING
UNDOTBS1                       LOGGING
TEMP                           NOLOGGING \-- Temp만 Nologging상태이어야 한다.
USERS                          LOGGING
EXAMPLE                        NOLOGGING
6 rows selected.
SQL> alter tablespace example logging;

Tablespace altered.

**2) 각 테이블스페이스 별 핫 백업 현황 체크**

SQL>  col name for a100
SQL>  select a.file#,a.name,b.status,b.change#,b.time from v$datafile a, v$backup b where a.file#=b.file#;
     FILE# NAME                                                         STATUS                CHANGE# TIME
\---------- ------------------------------------------------------------ ------------------ ---------- ---------
         1 /u01/app/oracle/oradata/orcl/system01.dbf                    NOT ACTIVE                  0
         2 /u01/app/oracle/oradata/orcl/sysaux01.dbf                    NOT ACTIVE                  0
         3 /u01/app/oracle/oradata/orcl/undotbs01.dbf                   NOT ACTIVE                  0
         4 /u01/app/oracle/oradata/orcl/users01.dbf                     NOT ACTIVE                  0
         5 /u01/app/oracle/oradata/orcl/example01.dbf                   NOT ACTIVE                  0

**3) 체크포인트 발생, 백업의 기준 잡기**

SQL> alter database begin backup;
\-- 내부적으로 Full Checkpoint 발생

Database altered.

**4) 백업 대상 데이터파일 복사 명령어 생성**

select 'cp -av '||name ||' /home/oracle/backup/arch/'
from v$datafile;

**5) CP명령어로 데이터 파일 복사**

SQL> ! cp -av /u01/app/oracle/oradata/orcl/\*.dbf /home/oracle/backup/arch/hot_20171500/
\`/u01/app/oracle/oradata/orcl/example01.dbf' -> \`/home/oracle/backup/arch/hot_20171500/example01.dbf'
\`/u01/app/oracle/oradata/orcl/sysaux01.dbf' -> \`/home/oracle/backup/arch/hot_20171500/sysaux01.dbf'
\`/u01/app/oracle/oradata/orcl/system01.dbf' -> \`/home/oracle/backup/arch/hot_20171500/system01.dbf'
\`/u01/app/oracle/oradata/orcl/temp01.dbf' -> \`/home/oracle/backup/arch/hot_20171500/temp01.dbf'
\`/u01/app/oracle/oradata/orcl/undotbs01.dbf' -> \`/home/oracle/backup/arch/hot_20171500/undotbs01.dbf'
\`/u01/app/oracle/oradata/orcl/users01.dbf' -> \`/home/oracle/backup/arch/hot_20171500/users01.dbf'

**6) 핫 백업 해제하기**

SQL> alter database end backup;

Database altered.

**7) 핫 백업 결과 조회**

SQL> select a.file#,a.name,b.status,b.change#,b.time from v$datafile a, v$backup b where a.file#=b.file#;
     FILE# NAME                                                         STATUS                CHANGE# TIME
\---------- ------------------------------------------------------------ ------------------ ---------- ---------
         1 /u01/app/oracle/oradata/orcl/system01.dbf                    NOT ACTIVE             873260 01-JUL-16
         2 /u01/app/oracle/oradata/orcl/sysaux01.dbf                    NOT ACTIVE             873260 01-JUL-16
         3 /u01/app/oracle/oradata/orcl/undotbs01.dbf                   NOT ACTIVE             873260 01-JUL-16
         4 /u01/app/oracle/oradata/orcl/users01.dbf                     NOT ACTIVE             873260 01-JUL-16
         5 /u01/app/oracle/oradata/orcl/example01.dbf                   NOT ACTIVE             873260 01-JUL-16

**8) 운영 중 컨트롤파일 복사**

SQL> alter database backup controlfile to '/home/oracle/backup/arch/control01.ctl';

Database altered.

**9) 복구대상 파일이 있는지 없는지 확인**

SQL> select \* from v$recover_file;
     FILE# ONLINE  ONLINE\_ ERROR                                                                CHANGE# TIME
\---------- ------- ------- ----------------------------------------------------------------- ---------- ---------
         1 ONLINE  ONLINE  FILE NOT FOUND                                                             0

col file_name for a50;
col error for a30;
col ts_name for a20;
SELECT A.NAME as file_name
      ,B.ONLINE_status
      ,b.error
      ,c.name as ts_name
FROM V$DATAFILE A
    ,V$RECOVER_FILE B
    ,v$tablespace c
WHERE A.FILE# = B.FILE#
and  a.ts# = c.ts#;

**10) 테이블스페이스 상태 확인하기**

SQL>  select a.file#,b.name,a.status,a.checkpoint_change# from v$datafile a, v$tablespace b where a.ts#=b.ts#;

**11) 컨트롤파일에 있는 정보로 테이블스페이스 재생성하는 스크립트**

alter database create datafile '/u01/app/oracle/oradata/orcl/data01.dbf';
