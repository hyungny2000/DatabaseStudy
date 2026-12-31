#!/bin/sh

BASE_DIR=/home/altibase/work/mon/log
INTERVAL=5

while :
do
is -silent << EOF | grep \[a-Z\] >> $BASE_DIR/long.log
set heading off;
set term off;
set feedback off;
set vertical on;
select session_id, comm_name, db_username, fetch_time, execute_time, total_time, nvl(ltrim(query), 'NONE') query from v\\$statement a, v\\$session b where a.session_id = b.id and execute_flag = 1 and execute_time/1000000 > 1 order by execute_time desc;
EOF
echo " " >> $BASE_DIR/long.log
echo " " >> $BASE_DIR/long.log
sleep $INTERVAL
done
