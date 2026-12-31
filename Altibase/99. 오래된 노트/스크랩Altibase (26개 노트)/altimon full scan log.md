BASE_DIR=/home/altibase/work/mon/log
INTERVAL=10

while :
do
is -silent << EOF | grep \[a-Z\] >> $BASE_DIR/full.log
set heading off;
set term off;
set feedback off;
select session_id, s.comm_name client_ip, s.client_pid, s.client_app_info, decode(last_query_start_time, 0, '-', to_char(to_date('1970010109', 'yyyymmddhh') + last_query_start_time / (24\*60\*60), 'mm/dd hh:mi:ss')) last_start_time, (parse_time+validate_time+optimize_time) prepare_time, fetch_time, execute_time, total_time, NVL(LTRIM(QUERY), 'none') QUERY FROM V\\$STATEMENT T, V\\$SESSION S WHERE S.ID = T.SESSION_ID AND (MEM_CURSOR_FULL_SCAN > 0 OR DISK_CURSOR_FULL_SCAN > 0) AND UPPER(QUERY) NOT LIKE '%insert%' and execute_flag = 1 ORDER BY EXECUTE_TIME DESC;
EOF
echo " " >> $BASE_DIR/full.log
echo " " >> $BASE_DIR/full.log
sleep $INTERVAL
done
