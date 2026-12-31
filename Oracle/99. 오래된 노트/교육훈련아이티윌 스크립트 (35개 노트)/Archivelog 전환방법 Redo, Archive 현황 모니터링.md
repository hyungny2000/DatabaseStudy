**Archive mode 전환방법**

**1) 스토리지 확보 - OS엔지니어에게 요청해야 하는 문제**

**2) Archive log 파일 저장 위치 지정**
\- alter system set log_archive_dest_1\="location=/home/oracle/arc1 mandatory" scope=spfile;
\- alter system set log_archive_dest_2\="location=/home/oracle/arc2 optional" scope=spfile ;

**3) Nologging Tablespace를 Logging으로 전환**

SQL> select tablespace_name, logging from dba_tablespaces;
TABLESPACE_NAME                LOGGING
\------------------------------ ---------
SYSTEM                         LOGGING
SYSAUX                         LOGGING
UNDOTBS1                       LOGGING
TEMP                           NOLOGGING \-- Temp만 Nologging상태이어야 한다.
USERS                          LOGGING
EXAMPLE                        NOLOGGING
6 rows selected.
SQL> alter tablespace example logging;

Tablespace altered.

**4) 이름 포맷 설정**
\- alter system set log_archive_format='arch\_%t\_%s\_%r.arc' scope=spfile;

**5) Shutdown DB Normally**

**6) Startup mount**     

**7) Archivelog mode로 전환**
\- alter database archivelog;

**8) DB Open**
\- alter database open;

**9) DB를 정상적으로 Shutdown한 상태에서 Full Cold Backup을 받아야만 한다.**
     **Noarchivelog Mode로 받은 백업은 noarchivelog mode로 돌아가지 않는 이상**
     **스토리지만 차지하니 삭제해야 한다.**

 **- 파일 복사 명령어 생성**

select 'cp -av '||name ||' /home/oracle/backup/noarch/permanent' 
from v$controlfile
union all
select 'cp -av '||member ||' /home/oracle/backup/noarch/permanent '
from v$logfile
union all
select 'cp -av '||name ||' /home/oracle/backup/noarch/permanent '
from v$datafile
union all
select 'cp -av '||name ||' /home/oracle/backup/noarch/permanent '
from v$tempfile;

  **- 초기화 파라미터 파일 생성**

create pfile = '/home/oracle/backup/noarch/permanent/initorcl.ora' from spfile;
\- spfile을 기준으로 대상 위치에 생성

**Archivelog mode 확인방법**

**1) archive log list 명령**
SQL> archive log list
Database log mode              Archive Mode
Automatic archival             Enabled \-- ARCn프로세스가 활성화되었다는 의미
Archive destination            /home/oracle/arch2 \-- 꼭 마지막 것만 보여줌
Oldest online log sequence     6 -- 오래된 온라인 시퀀스 번호
Next log sequence to archive   8 \-- 이제 Archive생성해야 할 파일의 시퀀스 번호
Current log sequence           8 -- CURRENT 상태의 시퀀스 번호

**2) v$log 뷰**
SQL> select \* from v$log;
    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE    MEMBERS ARC STATUS           FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME
\---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ ---------
         1          1          7   52428800        512          1 YES INACTIVE                854284 30-JUN-16       863074 30-JUN-16
         2          1          8   52428800        512          1 NO  CURRENT                 863074 30-JUN-16   2.8147E+14
         3          1          6   52428800        512          1 YES INACTIVE                831032 30-MAY-16       854284 30-JUN-16

\- ARCHIVE MODE
  - YES : Archive 받아진 파일
  - NO : 곧 Archive 받을 파일

**3) v$archive_dest 뷰**
SQL> col destination format a40
SQL> select destination, binding, status from v$archive_dest;
DESTINATION                              BINDING   STATUS
\---------------------------------------- --------- ---------
/home/oracle/arch1                       MANDATORY VALID
/home/oracle/arch2                       OPTIONAL  VALID

**4) v$archived_log 뷰**
SQL> col name format a60
SQL> select sequence#, name from v$archived_log;
 SEQUENCE# NAME
\---------- ------------------------------------------------------------
         8 /home/oracle/arch1/arch_1_8_913162416.arc
         8 /home/oracle/arch2/arch_1_8_913162416.arc

\- arch_1_8_913162416
  - 1 : 인스턴스 번호
  - 8 : 시퀀스 번호가 8인 redo log file
  - 913162416 : resetlog 번호

\- 데일리체크목록에 포함시켜야 할 것 중 하나
\- 컨트롤 파일이 가지고 있는 archive 정보와 물리적 위치의 archive파일과 비교해야 함.

**5) ARCn 프로세스 활성화 정보 조회**

SQL> select \* from v$archive_processes;
   PROCESS STATUS     LOG_SEQUENCE STAT
\---------- ---------- ------------ ----
         0 ACTIVE                0 IDLE
         1 ACTIVE                0 IDLE
         2 ACTIVE                0 IDLE
         3 ACTIVE                0 IDLE
         4 STOPPED               0 IDLE
         5 STOPPED               0 IDLE
         6 STOPPED               0 IDLE
         7 STOPPED               0 IDLE
         8 STOPPED               0 IDLE
         9 STOPPED               0 IDLE
        10 STOPPED               0 IDLE

\- ACTIVE : 활성화됨
\- STOPPED : 비활성화된 상태

**6) 로그 히스토리의 RESETLOGS 조회**

SQL> select \* from v$log_history;
     RECID      STAMP    THREAD#  SEQUENCE# FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# RESETLOGS_CHANGE# RESETLOGS
\---------- ---------- ---------- ---------- ------------- --------- ------------ ----------------- ---------
         1  913162456          1          1        754488 30-MAY-16       789281            754488 30-MAY-16
         2  913162462          1          2        789281 30-MAY-16       795955            754488 30-MAY-16
         3  913162483          1          3        795955 30-MAY-16       806697            754488 30-MAY-16
         4  913162496          1          4        806697 30-MAY-16       821674            754488 30-MAY-16
         5  913162667          1          5        821674 30-MAY-16       831032            754488 30-MAY-16
         6  915874913          1          6        831032 30-MAY-16       854284            754488 30-MAY-16
         7  915886843          1          7        854284 30-JUN-16       863074            754488 30-MAY-16
         8  915901979          1          8        863074 30-JUN-16       870758            754488 30-MAY-16

\- SEQUENCE#가 하나씩 증가하다가 1로 RESET되고 RESETLOGS가 바뀌면 불완전복구되었다는 것을 나타냄
