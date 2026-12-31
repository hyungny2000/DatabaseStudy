set pasgesize 200
set linesize 200
col machine for a25
col tm for  a20
col inst_id for a6
col machine_sum for a20

\-- 1. active session check
\-- If the number of active session increase or decrease rapidly, you have to find out what happen in your DB.

select to_char(sysdate, 'yyyy-mm-dd hh24:mi:ss') tm
        ,nvl(to_char(inst_id), 'total') inst_id
        ,nvl(machine,'total') machine
        ,count(\*) session_cnt
        ,count(case when status ='ACTIVE' then 1 end) active_cnt
from gv$session
where 1=1
and machine not like '%db%'
group by inst_id, machine
union all
select to_Char(sysdate, 'yyyy-mm-dd hh24:mi:ss') tm
        ,nvl(to_char(inst_id),'total') inst_id
        ,null machine
        ,count(\*) session_cnt
        ,count(case when status = 'ACTIVE' then 1 end) active_cnt
from gv$session
where 1=1
and machine not like '%db%'
group by rollup(inst_id)

\--2. Long Query

Select x.inst_id as inst
        ,sid
        ,username
        ,x.status
        ,x.last_call_et as ela_t
        ,seconds_in_wait as s_in_w
        ,substr(event, 1, 40) as event
        ,bloking_session as blk_se
        ,(select substr(object_name, 1, 20) from dba_objects a where x.row_wait_obj# = a.object_id and rownum = 1) as object_name
        ,x.sql_id
        ,y.sqltext
from gv$session
       ,(select sql_id, substr(sql_text, 1, 50) as sqltext from gv$sql group by sql_id, sql_text) y
where 1=1
and x.status='ACTIVE' 
and username is not  null
and (x.sql_id = y.sql_id (+))
order by lea_t;

\--3. invalid object
select owner, object_name, object_type, status, created, last_ddl_time
from dba_objects 
where status = 'INVALID';
