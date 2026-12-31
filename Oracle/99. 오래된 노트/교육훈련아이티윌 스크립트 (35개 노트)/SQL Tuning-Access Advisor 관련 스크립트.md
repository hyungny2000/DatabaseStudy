**1) Task 생성**

declare
        ret_val varchar2(2000);
begin
        ret_val:=dbms_sqltune.create_tuning_task(sql_text=>
                'SELECT \* FROM hr.emp WHERE emp_id = 100', time_limit  => 1);-- 목표시간대를 기준으로 튜닝해달라
dbms_output.put_line('Output: ' || ret_val);
end;
/ 

Output: TASK_211 -- Task 이름이 정해져서 나옴

PL/SQL procedure successfully completed.

**2) Task 실행**

SQL> Exec dbms_sqltune.execute_tuning_task('TASK_211')
PL/SQL procedure successfully completed.
SQL> SET LONG 999999
SQL> SET LONGCHUNKSIZE 10000
SQL> SET LINESIZE 100

**3) Task 리포트 뽑기**

SQL>  select dbms_sqltune.report_tuning_task ('TASK_211') from dual;
