3\. ALTIBASE
3-1. ALTIBASE 정지
cd $ALTIBASE_HOME/bin
SHELL> server stop
이렇게 하는데 만약에 안 내려가면
SHELL> ps -ef |grep altibase |grep admin 이렇게 잡으면 admin 해서 프로세스 하나 뜬게 있는데 이 pid 갖고
SHELL> kill -9 or server kill
후 ps -ef|grep "altibase -p boot "|grep -v grep 으로 결과가 없으면 정상 정지
3-2. ALTIBASE 구동 및 REPLICATION 정상동작 유무 확인
server start
ps -ef|grep "altibase -p boot "|grep -v grep
기동 후 꼭 REPLICATION 명령어 수행하여 정상작동중인지 확인할 것
SHELL> is
###########################################################
$ ps -ef |grep "altibase -p boot " |grep -v grep
$ server status
select startup_phase from v$instance;
SELECT a.replication_name rep_name,
       d.host_ip remote_ip,
       nvl(to_char(e.rep_gap), '-') as rep_gap,
       a.xsn restart_xsn,
       decode(b.peer_port, NULL, 'OFF', 'ON') as sender,
       decode(c.peer_port, NULL, 'OFF', 'ON') as receiver
FROM   system\_.sys_repl_hosts\_ d ,
       system\_.sys_replications\_ a left outer join v$repsender b on a.replication_name = b.rep_name left outer join v$repreceiver c on a.replication_name = c.rep_name left outer join (select rep_name, max(rep_gap) rep_gap
        from   v$repgap
        group by rep_name) e on a.replication_name = e.rep_name
WHERE  a.replication_name = d.replication_name
ORDER BY rep_name ;
###########################################################
A.  DB에 생성되어 있는 REPLICATION 객체명 확인
iSQL> select replication_name from system\_.sys_replications\_;
REPLICATION_NAME                          
\--------------------------------------------
REP12   
B.  (1)의 객체명으로 이중화 START
iSQL> alter replication rep12 start;
C.  REPLICATION 동작확인, REP_GAP 0에 수렴하면 REMOTE 장비로 모든 내용을 반영했다는 것을 의미.
\-   V$REPGAP은 REPLICATION이 동작중에만 조회가 되므로 SYSTEM\_.SYS_REPLICATIONS\_ 에서 선조회 해야함.
\-   GAP 수치가 높다면 LOCAL 에서 REMOTE로 반영하지 못한 내용이 있다는 것이므로 모두 반영이 되어야함!
iSQL> select rep_name, rep_gap from v$repgap;
REP_NAME                                  REP_GAP              
\------------------------------------------------------------------
REP12                                     0                    
1 row selected.
3-2. ALTIBASE 구동
server start
!! 기동되지 않으면
vi server
ADMIN="${ALTIBASE_HOME}/bin/isql -u sys -p 'Tkdlaekd1!' -sysdba -noprompt"
ADMIN="${ALTIBASE_HOME}/bin/isql -u sys -p manager -sysdba -noprompt"
위 둘중에 하나로 사용하면 된다.
ps -ef|grep "altibase -p boot "|grep -v grep
is
alter replication auth_rep_1_2 start;
