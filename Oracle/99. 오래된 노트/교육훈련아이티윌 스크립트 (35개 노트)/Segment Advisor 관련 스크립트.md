BEGIN
FOR sel_c_r IN 
   ( select owner, segment_name, bytes, partition_name, 
             decode(partition_name,null,null,'.'||partition_name) is_part,
             tablespace_name
 from dba_segments
 where segment_type= 'TABLE'
   and owner ='HR'
   ) -- HR유저가 가진 테이블명을 모두 조회하는 커서
LOOP
   if (dbms_space.verify_shrink_candidate(sel_c_r.owner,
                                          sel_c_r.segment_name,
                                          'TABLE',
                                          sel_c_r.bytes/10, -- REORG시 10%향상되는 세그먼트 찾자 
                                        \--  sel_c_r.bytes/50, -- REORG시 50%향상되는 세그먼트 찾자 
                                          sel_c_r.partition_name )) -- 파티션 이름
   then
         dbms_output.put_line(' ==> '||sel_c_r.owner||'.'||sel_c_r.segment_name
         || sel_c_r.is_part||', '||sel_c_r.bytes||'byte ,  TS NAME :'||sel_c_r.tablespace_name);
   end if;
 END LOOP;
END;
/
