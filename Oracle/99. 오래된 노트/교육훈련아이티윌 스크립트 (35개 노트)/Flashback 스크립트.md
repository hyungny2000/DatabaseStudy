**1) 현재 SCN번호, SCN번호의 타임 조회하기**

SQL> SELECT current_scn
                    ,scn_to_timestamp(current_scn)
         FROM v$database;

CURRENT_SCN SCN_TO_TIMESTAMP(CURRENT_SCN)
\----------------- -----------------------------------------------
         1384799 16-JUN-16 10.39.38.000000000 AM

**AS OF 절을 이용하여 Flashback Query 조회하기**

**2) 특정 시간대의 데이터를 볼 경우**

SQL> SELECT employee_id
                   , salary
         FROM hr.emp_30
         AS OF TIMESTAMP TO_TIMESTAMP(' 2016-06-16 10:40:00','YYYY-MM-DD HH24:MI:SS')
         WHERE employee_id = 114;

EMPLOYEE_ID SALARY
\---------------- ----------
               114 11000

**3) 몇 분 전의 데이터를 볼 때** 

SQL> SELECT employee_id
                   , salary
         FROM hr.emp_30
         AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '10' MINUTE)
         WHERE employee_id = 114;

EMPLOYEE_ID SALARY
\---------------- ----------
              114 11000

**4) 특정 SCN번호를 알고 있을 경우**

SQL> SELECT employee_id
                   , salary
         FROM hr.emp_30
         AS OF SCN 1384799
         WHERE employee_id = 114;

EMPLOYEE_ID SALARY
\---------------- ----------
               114 11000

**VERSIONS 절을 이용한 Flashback Versions**

**5) SCN번호를 구체적으로 알지 못할 때**

select versions_xid, employee_id, last_name, salary
from hr.emp_20
versions between scn minvalue and maxvalue

VERSIONS_XID      EMPLOYEE_ID LAST_NAME                SALARY
\---------------------- --------------- ------------------------- ----------
0500100053030000              202 Fay                                6000    -- 트랜잭션 발생한 내용
0500100053030000              201 Hartstein                       14300
                                          201 Hartstein                       13000    -- UNDO에 저장한 정보
                                          202 Fay                                6000

\- VERSIONS_XID : 트랜잭션 번호

**6) 특정 SCN번호 구간을 알고 있을 때**

SELECT versions_xid, employee_id, last_name, salary
FROM hr.emp_20
versions between scn 1385456 and 1385513; -- SCN번호를 알고 있을 경우에만 

VERSIONS_XID        EMPLOYEE_ID  LAST_NAME                   SALARY
\----------------------- ---------------- ------------------------- -------------
0500100053030000                202 Fay                                     6000
0500100053030000                201 Hartstein                           14300
                                            201 Hartstein                           13000
                                            202 Fay                                     6000

**7) 몇 분 전의 데이터를 보고자 할 때**

SELECT versions_xid, employee_id, last_name, salary
FROM hr.emp_20 
VERSIONS BETWEEN TIMESTAMP SYSTIMESTAMP - INTERVAL '5' MINUTE AND SYSTIMESTAMP;

VERSIONS_XID         EMPLOYEE_ID LAST_NAME                SALARY
\----------------------- ----------------- ------------------------- -----------
0500100053030000                  202 Fay                                6000
0500100053030000                  201 Hartstein                      14300
                                              201 Hartstein                      13000
                                              202 Fay                               6000

**8) 특정 기간의 정보를 확인할 때**

SELECT versions_xid, employee_id, last_name, salary
FROM hr.emp_20 
VERSIONS BETWEEN TIMESTAMP TO_TIMESTAMP(' 2016-06-16 10:58:00','YYYY-MM-DD HH24:MI:SS')
                        AND TO_TIMESTAMP(' 2016-06-16 11:00:00','YYYY-MM-DD HH24:MI:SS');

VERSIONS_XID         EMPLOYEE_ID  LAST_NAME                SALARY
\----------------------- ----------------- ------------------------- ----------
0500100053030000                  202 Fay                                6000
0500100053030000                  201 Hartstein                      14300
                                              201 Hartstein                      13000
                                              202 Fay                               6000

**Flashback Table**

**9) Row Movement 허용/비허용하기**

SQL> alter table hr.emp_flash enable row movement;

Table altered.

SQL> alter table hr.emp_flash disable row movement;

Table altered.

**10) 과거의 특정 시간으로 테이블 내의 데이터 되돌리기**

SQL> flashback table hr.emp_flash to timestamp to_timestamp('2016-06-16 22:50:36','yyyy-mm-dd hh24:mi:ss');
Flashback complete.

**11) Row Movement 상태 조회**

SQL> select row_movement
         from dba_tables
         where table_name = 'EMP_FLASH';

ROW_MOVE
\--------
ENABLED

\- ENABLED : Row Movement 허용
\- DISABLED : Row Movement 비허용

**Flashback Drop**

**12) Recyclebin 관련 파라미터 조회**

SQL> show parameter recyclebin

NAME                                 TYPE        VALUE
\------------------------------------ ----------- ------------------------------
recyclebin                           string      ON

SQL> select name, value, isses_modifiable, issys_modifiable from v$parameter where name = 'recyclebin';

NAME       VALUE      ISSES ISSYS_MOD
\---------- ---------- ----- ---------
recyclebin ON         TRUE  DEFERRED

**13) Recyclebin 활성화/비활성화**

SQL> alter system set recyclebin = off deferred; \-- Recyclebin 비활성화

System altered.

SQL> alter system set recyclebin = on deferred; \-- Recyclebin 활성화

System altered.

**14) Drop된 테이블 되살리기**

SQL> FLASHBACK TABLE hr.emp30 TO BEFORE DROP;

SQL> FLASHBACK TABLE hr.emp30 TO BEFORE DROP RENAME TO copy_emp; -- copy_emp라는 이름으로 되살리기

**15) Recyclebin에 있는 객체 삭제하는 방법**

PURGE TABLE hr.emp; - 지정된 테이블을 영구히 삭제, FIFO(First In First Out) 선입선출

PURGE INDEX hr.emp_idx; -- 지정된 인덱스를 영구히 삭제

PURGE TABLESPACE users; -- 지정된 테이블스페이스 내의 모든 객체 영구히 삭제

PURGE RECYCLEBIN은 현재 유저에게 속한 모든 객체 영구히 삭제 RECYCLEBIN과 USER_RECYCLEBIN은 동일합니다.

PURGE DBA_RECYCLEBIN은 모든 객체를 삭제

**16) 시스템 내의 Recyclebin 내용 조회**

SELECT owner
          , original_name
          , object_name
          , type
          , ts_name
          , droptime
          , related
          , space
FROM dba_recyclebin;

\- original_name: 삭제되기 전의 객체 이름
\- object_name: 객체가 삭제된 후 시스템에서 생성한 이름
\- type: 객체 유형입니다.
\- ts_name: 객체가 속한 테이블스페이스의 이름
\- droptime: 객체가 삭제된 날짜
\- related: 삭제된 객체의 객체 식별자
\- space: 삭제된 객체가 사용하는 블록 수
