while :
do
echo "==\[ \`date '+%Y/%m/%d %H:%M:%S'\` \]=================================================="
PID=\`ps -ef|grep "altibase -p" |grep -v grep|awk '{print $2}'\`
ps -p $PID -o cpu,vsz
is -silent << EOF
SELECT SESSION_ID,
       EXECUTE_SUCCESS,
       EXECUTE_TIME/1000 ||'ms' EXEC_MSEC,
       FETCH_TIME/1000 ||'ms' FETCH_MSEC,
       TOTAL_TIME/1000 ||'ms' TOTAL_MSEC,
       RPAD(SUBSTR(QUERY,1,80), 80, ' ') QRY
  FROM V\\$STATEMENT
WHERE EXECUTE_FLAG = 1
ORDER BY EXECUTE_TIME DESC,
       EXECUTE_SUCCESS DESC
       LIMIT 10;
set linesize 136;
set colsize 30;
select rep_name, rep_gap from v\\$repgap;
select type,state,count(\*) from v\\$service_thread group by type,state;
SELECT b.table_name, a.lock_desc
FROM v\\$lock a, (SELECT \*
FROM system\_.sys_tables\_) b
where a.table_oid = b.table_oid;
select name,value from v\\$sysstat where name like '%execute_success%';
select comm_name,count(\*) from v\\$session where comm_name like 'IPC%' group by comm_name;
quit;
EOF
sleep 5
done
