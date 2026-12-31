**utl file**

\- 오라클 서버 머신에 있는 트레이스 파일, 로그파일 등을 읽을 수 있는 기능이다.
\- 읽을 대상 파일의 경로를 디렉토리로 만들어야 한다.

\- 디렉토리 생성
create or replace directory my_dump_dest as '/u01/app/oracle/diag/rdbms/oggtest1/oggtest1/trace';

\- 현재 세션에 대한 트레이스 파일명 알아내기
col tracefile_name new_value tracefile_name
select
    i.value||'\_ora\_'||p.spid||decode(t.value, null, '','\_'||t.value)||'.trc' as tracefile_name
from v$process p, v$session s,
    (select value from v$parameter where name='instance_name') i,
    (select value from v$parameter where name='tracefile_identifier') t
where p.addr = s.paddr
  and s.sid=userenv('sid');

**파일의 현재 크기 알아내기**

\-- open file and get current pos

var cur_pos number;

declare
    file_no    utl_file.file_type;
    v_exists  boolean;
    v_blk_size   number;
begin
   file_no := utl_file.fopen(
                             'MY_DUMP_DEST'
                            ,'oggtest1_ora_9319.trc'
                            ,'R'
                            ,32767);

  utl_file.fgetattr('MY_DUMP_DEST','oggtest1_ora_9319.trc',v_exists,:cur_pos, v_blk_size);
  utl_file.fclose(file_no);

end;
/

print :cur_pos

**파일을 한 줄 씩 읽으면서 'db file sequential read' 이벤트가 몇 개 있는지 확인하기**

set serveroutput on
declare
    file_no    utl_file.file_type;
    v_len      number;
    v_line     varchar2(32767);
    v_count  number := 0;
begin
   file_no := utl_file.fopen('MY_DUMP_DEST', 'oggtest1_ora_9319.trc', 'R', 32767);
   utl_file.fseek(file_no, :cur_pos);  <-- 데이터가 기록되기 직전의 위치부터 읽는 것에 유의해야 함

   loop
      begin
           utl_file.get_line(file_no, v_line);
           if v_link like '%db file equential read%' then
             v_count := v_count + 1;
           end if;
       exception
               when no_data_found then 
                            exit;
       end;
   end loop;

   utl_file.fclose(file_no);
   dbms_output.put_line('count of db file sequential read = ' || v_count);
end;
/
