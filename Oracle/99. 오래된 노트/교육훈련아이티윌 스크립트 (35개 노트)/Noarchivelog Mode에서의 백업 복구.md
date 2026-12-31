**Noarchivelog Mode** 

**Whole Backup 순서**

**1) 백업 대상 조회**

SQL> col name for a50;
SQL> select name from v$datafile;

SQL> select name from v$tempfile;

SQL> select name from v$controlfile;

SQL> set linesize 200
SQL> col member for a50
SQL> SELECT a.group# , a.member , b.bytes/1024/1024 MB , b.archived , b.status
FROM v$logfile a , v$log b
WHERE a.group#=b.group# ORDER BY 1,2;

**2) archivelog mode인지 아닌지 확인**

SQL> archive log list
Database log mode              No Archive Mode
Automatic archival             Disabled
Archive destination            USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     4
Current log sequence           6

**3) 노로깅 모드인지 아닌지 조회**

SQL> select tablespace_name, logging from dba_tablespaces;
TABLESPACE_NAME                LOGGING
\------------------------------ ---------
SYSTEM                         LOGGING
SYSAUX                         LOGGING
UNDOTBS1                       LOGGING
TEMP                           NOLOGGING -- 무조건 노로깅임
USERS                          LOGGING
EXAMPLE                        NOLOGGING -- 리두가 생성되도록 바꿔야 하는 대상
6 rows selected.

SQL> alter tablespace example logging; 
 - EXAMPLE 테이블스페이스 로깅

**4) 파일 복사 명령어 생성**

select 'cp -av '||name ||' /home/oracle/backup/noarch/permanent' -- 대상 폴더로 반드시 수정해야 함.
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

**5) 초기화 파라미터 파일 생성**

create pfile = '/home/oracle/backup/noarch/permanent /initorcl.ora' from spfile;
\- spfile을 기준으로 대상 위치에 생성

**6) DB를 정상적으로 SHUTDOWN**
**\- 주의 : DB가 비정상적으로 SHUTDOWN되었다면 다시 DB를 올렸다가 정상적으로 SHUTDOWN해야 한다.**

**7) 파일 복사 명령어 실행**
\- 위에서 생성한 복사 명령어를 그대로 실행하면 됨

**8) DB가동**
