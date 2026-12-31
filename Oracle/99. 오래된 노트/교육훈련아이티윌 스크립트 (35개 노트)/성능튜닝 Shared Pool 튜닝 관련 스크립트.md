**하드파싱을 유발하는 쿼리를 찾아 바인드 변수 작업 권유하기**

**\- SHARED POOL을 FLUSH하기**

\- ALTER SYSTEM FLUSH SHARED_POOL;
  - ORA-04031 에러 : LCO를 만드는데 필요한 만큼의 메모리 chunk가 없을 때 발생하는 에러
                     지나치게 많은 하드파싱이 발생했을 때 메모리가 심하게 단편화되어 발생함
                     이 에러에 대한 긴급조치로 SHARED POOL을 FLUSH하면 된다.

**\- 튜닝 대상 쿼리를 찾기**

SELECT sql_id, sql_text, parse_calls, loads, executions
FROM v$sql
WHERE sql_text like '%hr.employees%'
AND sql_text not like '%v$sql%';

\- v$sql : 라이브러리 캐시에 있는 LCO핸들의 SQL문장을 보여주는 딕셔너리 뷰
\- parse_calls : 소프트파싱을 위해 shared pool의 lco에 이 sql문이 존재하는지 요청한 횟수
\- loads : 하드파싱이 발생한 횟수. 계속 증가한다면 체크해야 한다

\- executions : 실행한 횟수

**\- SQL문은 틀린데 실행계획이 똑같은 문장을 찾는 방법**

select plan_hash_value, count(hash_value)
from v$sql
group by plan_hash_value
having count(hash_value) >=10 -- PLAN_HASH_VALUE에 따른 SQL갯수가 10개 이상인 것들 조회
order by 2 desc;

\- plan_hash_value : sql문은 틀린데 실행계획은 똑같은 애들 모아놓은 개념
                    (내 생각) SQL과 마찬가지로 실행계획을 통째로 해시 함수에 넣어 반환된 값을 이 컬럼으로 관리하는 모양
\- hash_value : SQL의 해시 값

**v$sql_plan 뷰를 대신 보여주는 방법**

SELECT \* FROM table(DBMS_XPLAN.DISPLAY_CURSOR('**4qmc1z6t3duwd**')); -- sqlid 입력

**SQL 실행계획 무효화 횟수 찾기**
\- SQL 실행계획이 무효화되는 경우
  - 연관된 테이블에 DDL이 발생한 경우
    - 테이블 구조 변경
    - 테이블 통계수집 시

SQL> SELECT sql_id, sql_text, parse_calls, loads, executions, invalidations
FROM v$sql
WHERE sql_text like '%hr.emp%'
AND sql_text not like '%v$sql%';
SQL_ID        SQL_TEXT                                                               PARSE_CALLS      LOADS EXECUTIONS INVALIDATIONS
\------------- ---------------------------------------------------------------------- ----------- ---------- ---------- -------------
g3kq6tzdmj2v3 SELECT last_name, salary  FROM hr.emp WHERE employee_id = 100                    1          1          1             0

\- INVALIDATIONS : 무효화된 횟수

**객체 종속성**

**HR.EMPLOYEES를 통계수집하거나 DDL할 때 INVALID되는 SQL찾기**

SQL> SELECT s.sql_text, s.sql_id, s.child_number
FROM v$sql s, v$object_dependency d
WHERE d.from_address = s.address  
AND d.from_hash = s.hash_value    
AND d.to_name = 'EMPLOYEES'       
AND d.to_owner = 'HR';            
 
SQL_TEXT                                                     SQL_ID        CHILD_NUMBER
\------------------------------------------------------------ ------------- ------------
select \* from hr.emp_20                                      fj1u8xqtq2xzr            0
select \* from hr.employees                                   7jk33n4f4mpy9            0

**실행계획까지 확인하기**

SQL> SELECT p.plan_table_output
FROM v$sql s, v$object_dependency d, table(dbms_xplan.display_cursor(s.sql_id,s.child_number,'basic')) p
WHERE d.from_address = s.address
AND d.from_hash = s.hash_value
AND d.to_name = 'EMPLOYEES'
AND d.to_owner = 'HR';

**특정한 LCP에 대해서만 purge하는 방법 (10gR2 N.F)**
\- 원하는 LCO를 찾아서 Purge시키는 기능
\- SQL문은 똑같은데 실행계획을 공유하지 못하고 Child Cursor가 생성되는 문제
  - 메모리가 부족해져 ORA-4031 에러가 발생함.
  - Child 커서가 만들어진 경우는 어떤 이유 때문인지 찾아서 해결방법을 모색하는 게 DBA의 역할
  - 공유 커서 탐색 속도가 떨어진다.
  - child cursor가 만들어지는 이유가 53가지나 된다고 한다.

SQL> select \* from hr.employees where employee_id = 100;
SQL> select \* from hr.employees where employee_id = 101;
SQL> select sql_id, sql_text, address, hash_value
from v$sql
where sql_text like 'select \* from hr.employees where employee_id%';
SQL_ID        SQL_TEXT                                                     ADDRESS  HASH_VALUE
\------------- ------------------------------------------------------------ -------- ----------
82mnzcywm53rs select \* from hr.employees where employee_id = 101           4B71EFC8 3107098360
2sgjc8u8ha0m4 select \* from hr.employees where employee_id = 100           48ADECCC 2433024612

SQL> exec sys.dbms_shared_pool.purge('4B71EFC8.3107098360', 'C');
\-- 첫 번째 인수 : Address.Hash_value
\-- 두 번째 인수 : 타입을 표시함, 'C' 는 Cursor, 'P'는 'Procedure'

PL/SQL procedure successfully completed.
SQL> select sql_id, sql_text, address, hash_value
from v$sql
where sql_text like 'select \* from hr.employees where employee_id%';
SQL_ID        SQL_TEXT                                                     ADDRESS  HASH_VALUE
\------------- ------------------------------------------------------------ -------- ----------
2sgjc8u8ha0m4 select \* from hr.employees where employee_id = 100           48ADECCC 2433024612

**Child Number 문제 확인 방법**

**1) v$sqlarea 딕셔너리 뷰**
  - SQL당 child cursor의 갯수를 확인할 수 있다.

SQL> SELECT sql_id, sql_text, version_count
     FROM v$sqlarea \-- CHILD NUMBER의 갯수를 보여주는 딕셔너리 뷰
     WHERE sql_text like '%hr.employees%' AND sql_text not like '%v$sqlarea%';
SQL_ID        SQL_TEXT                                                               VERSION_COUNT
\------------- ---------------------------------------------------------------------- -------------
8r6armxb2z489 SELECT last_name, salary FROM hr.employees WHERE last_name = :name                 2 -- CHILD NUMBER의 갯수

**2) v$sql_shared_cursor 딕셔너리 뷰**
  - child cursor가 만들어지는 이유를 찾아야 할 때 사용하는 딕셔너리 뷰이다.

SQL> SELECT address, child_address, child_number, bind_length_upgradeable -- 바인드 변수 길이가 달라지는 원인을 표시하는 컬럼
     FROM v$sql_shared_cursor \-- 커서공유가 안되는 것 확인하는 뷰
     WHERE sql_id = '8r6armxb2z489'; 
ADDRESS  CHILD_AD CHILD_NUMBER B
\-------- -------- ------------ -
4D201520 4D292E88            0 N
4D201520 4D1490D4            1 Y -- y가 있는 필드의 컬럼 명이 바로 child cursor가 만들어지는 이유 컬럼

\-- 실습상황에서는 바인드 변수 길이 때문이므로 저렇게 구현되었지만, 실제로는 \*로 해야 한다.

\-- y자가 있는 필드의 컬럼 명이 바로 child cursor가 만들어지는 이유를 설명하는 컬럼이다.
\-- 그 컬럼을 찾았다면 구글링을 할 수밖에 없다. 구글링해서 원인을 분석해야 한다.
\-- 그 다음 특정 LCO를 FLUSH해야 한다.

**3) 바인드 변수 사이즈와 값 확인 방법**

SQL> select address, child_address, datatype_string, max_length, value_string
     from V$SQL_BIND_CAPTURE
     WHERE sql_id = '8r6armxb2z489';
ADDRESS  CHILD_AD DATATYPE_STRING                                              MAX_LENGTH VALUE_STRING
\-------- -------- ------------------------------------------------------------ ---------- ------------------------------
4D201520 4D1490D4 VARCHAR2(4000)                                                     4000 Grant
4D201520 4D292E88 VARCHAR2(32)                                                         32 King

**CURSOR_SHARING**

\- alter system set cursor_sharing = 'EXACT';     
\- alter system set cursor_sharing = 'FORCE';
\- alter system set cursor_sharing = 'SIMILAR';

**Bind Peeking (9iNF. 하지만 권장하지 않음)**

\- 설정 방법
  - SQL> ALTER SYSTEM SET "\_optim_peek_user_binds" = true;

\- 히든 파라미터 확인 방법

SQL> SELECT    a.ksppinm  Parameter, b.ksppstvl Session_Value, c.ksppstvl  Instance_Value 
FROM   x$ksppi a,   x$ksppcv b,   x$ksppsv c 
WHERE   a.indx = b.indx   
AND   a.indx = c.indx 
AND   a.ksppinm in ('\_optim_peek_user_binds','\_optimizer_adaptive_cursor_sharing'); 
PARAMETER                                          SESSI INSTA
\-------------------------------------------------- ----- -----
\_optimizer_adaptive_cursor_sharing                 FALSE FALSE \-- false한 사이트가 더 많음. 버그 발생한 적이 있어서 막음
\_optim_peek_user_binds                             FALSE FALSE \-- 기본값은 true이나 False로 설정하는 사이트가 많음

**Adaptive Cursor Sharing 기능 (11gNF)**

\- 히스토그램이 생성된 조건절 컬럼에 바인드 변수 처리가 되어 있어도 입력되는 값의 분포에 따라 실행계획이
  달리 생성되도록 해야 한다는 것.
 설정 방법
  - SQL> ALTER SYSTEM SET "\_optimizer_adaptive_cursor_sharing" = true; -- Adaptive Cursor Sharing 설정
  - SQL> ALTER SYSTEM SET "\_optim_peek_user_binds" = true; -- Bind Peeking 설정
  - SQL> alter session set cursor_sharing = exact; -- Cursor Sharing 설정
