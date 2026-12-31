---
source: http://blog.naver.com/hanajava/220400083248
---
**1\. 현재 마스터 서버 확인**

\[mhauser@maria1 ~\]$ ifconfig

eth0:0 이 보이지 않아야 함

\[mhauser@maria2 ~\]$ ifconfig

eth0:0 이 보여야 함

**2\. MHA manager도 stop 상태인지 확인**

\[mhauser@maria2 ~\]$ masterha_check_status --conf=/etc/mha.cnf
mha is stopped(2:NOT_RUNNING).

**3\. 현재 Master 서버의 slave 상태를 확인**

Maria02 \[(none)\]> show slave status\\G
Empty set (0.00 sec)

**4\. 이전 Master 서버의 장애조치 완료 후 Slave로 연결하기**

​\[mysql@maria1 data\]$ service mariadb start 

​

Maria01 \[(none)\]> show slave status\\G

Maria01 \[(none)\]> stop slave;

Maria01 \[(none)\]> CHANGE MASTER TO MASTER_HOST='192.168.80.152', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000007', MASTER_LOG_POS=326, MASTER_USER='repl', MASTER_PASSWORD='repl1!';

Maria01 \[(none)\]> start slave;

Maria01 \[(none)\]> show slave status\\G
