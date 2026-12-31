SYS_SUCC_D=99999999
BASE_DIR=/home/altibase/work/mon/log

while :
do
DT=\`date '+%Y/%m/%d %H:%M:%S'\`
PID=\`ps -ef|grep "altibase -p" |grep -v grep|awk '{print $2}'\`
VSZ=\`ps -p $PID -o vsz | grep \[0-9\]\`

SESS_CNT=\`is -silent << EOF | grep "\[0-9\]" | sed 's/ //g'
     set heading off;
     set term off;
     set feedback off;
     select count(\*) from v\\\\$session;
EOF\`

REP_NAM1=\`is -silent << EOF | grep "\[0-9\]" | sed 's/ //g'
          set heading off;
          set term off;
          set feedback off;
          select rep_gap from v\\\\$repgap where rep_name = 'AUTH_REP_1_2';
EOF\`

REP_NAM2=\`is -silent << EOF | grep "\[0-9\]" | sed 's/ //g'
          set heading off;
          set term off;
          set feedback off;
          select rep_gap from v\\\\$repgap where rep_name = 'AUTH_REP_1_3';
EOF\`

STMT_CNT=\`is -silent << EOF | grep "\[0-9\]" | sed 's/ //g'
          set heading off;
          set term off;
          set feedback off;
          select count(\*) from v\\\\$statement;
EOF\`

STMT_CNT_E=\`is -silent << EOF | grep "\[0-9\]" | sed 's/ //g'
          set heading off;
          set term off;
          set feedback off;
          select count(\*) from v\\\\$statement where execute_flag = 1;
EOF\`

SER_T_POLL=\`is -silent << EOF
          set heading off;
          set term off;
          set feedback off;
          select count(\*) from v\\\\$service_thread where state = 'POLL';
EOF\`

SER_T_EXEC=\`is -silent << EOF
          set heading off;
          set term off;
          set feedback off;
          select count(\*) from v\\\\$service_thread where state = 'EXECUTE';
EOF\`

SYS_SUCC=\`is -silent << EOF
          set heading off;
          set term off;
          set feedback off;
          select value from v\\\\$sysstat where name = 'execute success count';
EOF\`
SYS_SUCC_R=\`expr $SYS_SUCC - $SYS_SUCC_D\`
SYS_SUCC_R2=\`expr $SYS_SUCC_R / 5\`
SYS_SUCC_D=\`echo $SYS_SUCC\`

SER_T_EXEC=\`is -silent << EOF
          set heading off;
          set term off;
          set feedback off;
          select count(\*) from v\\\\$service_thread where state = 'EXECUTE';
EOF\`

echo $DT "VSZ="$VSZ "SESS_CNT="$SESS_CNT "STMT_CNT="$STMT_CNT"("$STMT_CNT_E")" "REP1"=$REP_NAM1 "REP2"=$REP_NAM2 "S_P="$SER_T_POLL "S_E="$SER_T_EXEC "SYS_SU="$SYS_SUCC_R2 >> $BASE_DIR/20170606.log
tail -1 $BASE_DIR/20170606.log
sleep 5
done
