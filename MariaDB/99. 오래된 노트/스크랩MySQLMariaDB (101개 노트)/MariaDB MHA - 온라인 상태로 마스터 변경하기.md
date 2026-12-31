---
source: http://blog.naver.com/hanajava/220400074438
---
**MariaDB MHA - 온라인 상태로 마스터 변경하기**

Master 장애복구(Failover) 후 Master-Slave가 전환된 상태를 초기 상태로 변경할 때 사용합니다.

1\. 초기 상태

node1 : Master, node2 : Slave

2\. MHA Failover

node1 : Slave, node2 : Master

3\. 초기 상태로 변경 <-- **masterha_master_switch**

node1 : Master, node2 : Slave

\====================================================================================

\[mhauser@maria2 ~\]$ masterha_master_switch --master_state=alive --conf=/etc/mha.cnf 

Maria02 \[(none)\]> show slave status\\G

Maria02 \[(none)\]> CHANGE MASTER TO MASTER_HOST='192.168.80.151', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000009', MASTER_LOG_POS=326, MASTER_USER='repl', MASTER_PASSWORD='repl1!';
 

Maria02 \[(none)\]> start slave;
 

Maria02 \[(none)\]> show slave status\\G 

\====================================================================================

\[mhauser@maria2 ~\]$ **masterha_master_switch --master_state=alive --conf=/etc/mha.cnf**
Wed Aug 31 23:07:32 2016 - \[info\] MHA::MasterRotate version 0.56.
Wed Aug 31 23:07:32 2016 - \[info\] Starting online master switch..
Wed Aug 31 23:07:32 2016 - \[info\]
Wed Aug 31 23:07:32 2016 - \[info\] \* Phase 1: Configuration Check Phase..
Wed Aug 31 23:07:32 2016 - \[info\]
Wed Aug 31 23:07:32 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Aug 31 23:07:32 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Wed Aug 31 23:07:32 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Wed Aug 31 23:07:32 2016 - \[info\] GTID failover mode = 0
Wed Aug 31 23:07:32 2016 - \[info\] Current Alive Master: 192.168.80.152(192.168.80.152:3306)
Wed Aug 31 23:07:32 2016 - \[info\] Alive Slaves:
Wed Aug 31 23:07:32 2016 - \[info\]   192.168.80.151(192.168.80.151:3306)  Version=10.0.19-MariaDB-log (oldest major version between slaves) log-bin:enabled
Wed Aug 31 23:07:32 2016 - \[info\]     Replicating from 192.168.80.152(192.168.80.152:3306)

It is better to execute FLUSH NO_WRITE_TO_BINLOG TABLES on the master before switching. Is it ok to execute on 192.168.80.152(192.168.80.152:3306)? (YES/no):
Wed Aug 31 23:07:34 2016 - \[info\] Executing FLUSH NO_WRITE_TO_BINLOG TABLES. This may take long time..
Wed Aug 31 23:07:34 2016 - \[info\]  ok.
Wed Aug 31 23:07:34 2016 - \[info\] Checking MHA is not monitoring or doing failover..
Wed Aug 31 23:07:34 2016 - \[info\] Checking replication health on 192.168.80.151..
Wed Aug 31 23:07:34 2016 - \[info\]  ok.
Wed Aug 31 23:07:34 2016 - \[info\] Searching new master from slaves..
Wed Aug 31 23:07:34 2016 - \[info\]  Candidate masters from the configuration file:
Wed Aug 31 23:07:34 2016 - \[info\]  Non-candidate masters:
Wed Aug 31 23:07:34 2016 - \[info\]
From:
192.168.80.152(192.168.80.152:3306) (current master)
 +--192.168.80.151(192.168.80.151:3306)

To:
192.168.80.151(192.168.80.151:3306) (new master)

Starting master switch from 192.168.80.152(192.168.80.152:3306) to 192.168.80.151(192.168.80.151:3306)? (yes/NO): yes
Wed Aug 31 23:07:37 2016 - \[info\] Checking whether 192.168.80.151(192.168.80.151:3306) is ok for the new master..
Wed Aug 31 23:07:37 2016 - \[info\]  ok.
Wed Aug 31 23:07:37 2016 - \[info\] \*\* Phase 1: Configuration Check Phase completed.
Wed Aug 31 23:07:37 2016 - \[info\]
Wed Aug 31 23:07:37 2016 - \[info\] \* Phase 2: Rejecting updates Phase..
Wed Aug 31 23:07:37 2016 - \[info\]
Wed Aug 31 23:07:37 2016 - \[info\] Executing master ip online change script to disable write on the current master:
Wed Aug 31 23:07:37 2016 - \[info\]   /usr/bin/master_ip_online_change --command=stop --orig_master_host=192.168.80.152 --orig_master_ip=192.168.80.152 --orig_master_port=3306 --orig_master_user='mhauser' --orig_master_password='mhauser1\\!' --new_master_host=192.168.80.151 --new_master_ip=192.168.80.151 --new_master_port=3306 --new_master_user='mhauser' --new_master_password='mhauser1\\!' --orig_master_ssh_user=mhauser --new_master_ssh_user=mhauser
Wed Aug 31 23:07:37 2016 347604 Set read_only on the new master.. ok.
Wed Aug 31 23:07:37 2016 357495 Drpping app user on the orig master..
Wed Aug 31 23:07:37 2016 357767 Set read_only=1 on the orig master.. ok.
Wed Aug 31 23:07:37 2016 358430 Killing all application threads..
Wed Aug 31 23:07:37 2016 358451 done.
bond0:0: unknown interface: No such device
Wed Aug 31 23:07:37 2016 - \[info\]  ok.
Wed Aug 31 23:07:37 2016 - \[info\] Locking all tables on the orig master to reject updates from everybody (including root):
Wed Aug 31 23:07:37 2016 - \[info\] Executing FLUSH TABLES WITH READ LOCK..
Wed Aug 31 23:07:37 2016 - \[info\]  ok.
Wed Aug 31 23:07:37 2016 - \[info\] Orig master binlog:pos is mysql-bin.000008:326.
Wed Aug 31 23:07:37 2016 - \[info\]  Waiting to execute all relay logs on 192.168.80.151(192.168.80.151:3306)..
Wed Aug 31 23:07:37 2016 - \[info\]  master_pos_wait(mysql-bin.000008:326) completed on 192.168.80.151(192.168.80.151:3306). Executed 0 events.
Wed Aug 31 23:07:37 2016 - \[info\]   done.
Wed Aug 31 23:07:37 2016 - \[info\] Getting new master's binlog name and position..
Wed Aug 31 23:07:37 2016 - \[info\]  mysql-bin.000009:326
Wed Aug 31 23:07:37 2016 - \[info\]  All other slaves should start replication from here. Statement should be: CHANGE MASTER TO MASTER_HOST='192.168.80.151', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000009', MASTER_LOG_POS=326, MASTER_USER='repl', MASTER_PASSWORD='xxx';
Wed Aug 31 23:07:37 2016 - \[info\] Executing master ip online change script to allow write on the new master:
Wed Aug 31 23:07:37 2016 - \[info\]   /usr/bin/master_ip_online_change --command=start --orig_master_host=192.168.80.152 --orig_master_ip=192.168.80.152 --orig_master_port=3306 --orig_master_user='mhauser' --orig_master_password='mhauser1\\!' --new_master_host=192.168.80.151 --new_master_ip=192.168.80.151 --new_master_port=3306 --new_master_user='mhauser' --new_master_password='mhauser1\\!' --orig_master_ssh_user=mhauser --new_master_ssh_user=mhauser
Wed Aug 31 23:07:37 2016 606136 Set read_only=0 on the new master.
Wed Aug 31 23:07:37 2016 607138 Creating app user on the new master..
SIOCSIFADDR: No such device
SIOCSIFNETMASK: No such device
SIOCGIFADDR: No such device
SIOCSIFBROADCAST: No such device
bond0:0: unknown interface: No such device
arping: unknown iface bond0
Wed Aug 31 23:07:38 2016 - \[info\]  ok.
Wed Aug 31 23:07:38 2016 - \[info\]
Wed Aug 31 23:07:38 2016 - \[info\] \* Switching slaves in parallel..
Wed Aug 31 23:07:38 2016 - \[info\]
Wed Aug 31 23:07:38 2016 - \[info\] Unlocking all tables on the orig master:
Wed Aug 31 23:07:38 2016 - \[info\] Executing UNLOCK TABLES..
Wed Aug 31 23:07:38 2016 - \[info\]  ok.
Wed Aug 31 23:07:38 2016 - \[info\] All new slave servers switched successfully.
Wed Aug 31 23:07:38 2016 - \[info\]
Wed Aug 31 23:07:38 2016 - \[info\] \* Phase 5: New master cleanup phase..
Wed Aug 31 23:07:38 2016 - \[info\]
Wed Aug 31 23:07:38 2016 - \[info\]  192.168.80.151: Resetting slave info succeeded.
Wed Aug 31 23:07:38 2016 - \[info\] Switching master to 192.168.80.151(192.168.80.151:3306) completed successfully.

\[mhauser@maria2 ~\]$ ifconfig
eth0      Link encap:Ethernet  HWaddr 00:0C:29:09:9A:7A
          inet addr:192.168.80.152  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe09:9a7a/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:199703 errors:0 dropped:0 overruns:0 frame:0
          TX packets:124524 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:244269044 (232.9 MiB)  TX bytes:125421512 (119.6 MiB)

eth0:0    Link encap:Ethernet  HWaddr 00:0C:29:09:9A:7A
          inet addr:192.168.80.155  Bcast:192.168.80.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:4040 errors:0 dropped:0 overruns:0 frame:0
          TX packets:4040 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:693352 (677.1 KiB)  TX bytes:693352 (677.1 KiB)

Maria02 \[(none)\]> show slave status\\G
Empty set (0.00 sec)

Maria02 \[(none)\]> CHANGE MASTER TO MASTER_HOST='192.168.80.151', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000009', MASTER_LOG_POS=326, MASTER_USER='repl', MASTER_PASSWORD='repl1!';
Query OK, 0 rows affected (0.01 sec)

Maria02 \[(none)\]> start slave;
Query OK, 0 rows affected (0.01 sec)

Maria02 \[(none)\]> show slave status\\G
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* 1. row \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 192.168.80.151
                  Master_User: repl
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000009
          Read_Master_Log_Pos: 326
               Relay_Log_File: maria2-relay-bin.000002
                Relay_Log_Pos: 535
        Relay_Master_Log_File: mysql-bin.000009
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
              Replicate_Do_DB:
          Replicate_Ignore_DB:
           Replicate_Do_Table:
       Replicate_Ignore_Table:
      Replicate_Wild_Do_Table:
  Replicate_Wild_Ignore_Table:
                   Last_Errno: 0
                   Last_Error:
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 326
              Relay_Log_Space: 833
              Until_Condition: None
               Until_Log_File:
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File:
           Master_SSL_CA_Path:
              Master_SSL_Cert:
            Master_SSL_Cipher:
               Master_SSL_Key:
        Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 0
               Last_SQL_Error:
  Replicate_Ignore_Server_Ids:
             Master_Server_Id: 1
               Master_SSL_Crl:
           Master_SSL_Crlpath:
                   Using_Gtid: No
                  Gtid_IO_Pos:
1 row in set (0.00 sec)

Maria02 \[(none)\]>

\===============================================================================

\[mhauser@maria2 ~\]$ masterha_master_switch --master_state=alive --conf=/etc/mha.cnf
Wed Jun 24 15:04:11 2015 - \[info\] MHA::MasterRotate version 0.56.
Wed Jun 24 15:04:11 2015 - \[info\] Starting online master switch..
Wed Jun 24 15:04:11 2015 - \[info\]
Wed Jun 24 15:04:11 2015 - \[info\] \* Phase 1: Configuration Check Phase..
Wed Jun 24 15:04:11 2015 - \[info\]
Wed Jun 24 15:04:11 2015 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Jun 24 15:04:11 2015 - \[info\] Reading application default configuration from /etc/mha.cnf..
Wed Jun 24 15:04:11 2015 - \[info\] Reading server configuration from /etc/mha.cnf..
Wed Jun 24 15:04:11 2015 - \[info\] GTID failover mode = 0
Wed Jun 24 15:04:11 2015 - \[info\] Current Alive Master: 192.168.80.152(192.168.80.152:3306)
Wed Jun 24 15:04:11 2015 - \[info\] Alive Slaves:
Wed Jun 24 15:04:11 2015 - \[info\]   192.168.80.151(192.168.80.151:3306)  Version=10.0.19-MariaDB-log (oldest major version between slaves) log-bin:enabled
Wed Jun 24 15:04:11 2015 - \[info\]     Replicating from 192.168.80.152(192.168.80.152:3306)
 
It is better to execute FLUSH NO_WRITE_TO_BINLOG TABLES on the master before switching. Is it ok to execute on 192.168.80.152(192.168.80.152:3306)? (YES/no): YES
Wed Jun 24 15:04:15 2015 - \[info\] Executing FLUSH NO_WRITE_TO_BINLOG TABLES. This may take long time..
Wed Jun 24 15:04:15 2015 - \[info\]  ok.
Wed Jun 24 15:04:15 2015 - \[info\] Checking MHA is not monitoring or doing failover..
Wed Jun 24 15:04:15 2015 - \[info\] Checking replication health on 192.168.80.151..
Wed Jun 24 15:04:15 2015 - \[info\]  ok.
Wed Jun 24 15:04:15 2015 - \[info\] Searching new master from slaves..
Wed Jun 24 15:04:15 2015 - \[info\]  Candidate masters from the configuration file:
Wed Jun 24 15:04:15 2015 - \[info\]  Non-candidate masters:
Wed Jun 24 15:04:15 2015 - \[info\]
From:
192.168.80.152(192.168.80.152:3306) (current master)
 +--192.168.80.151(192.168.80.151:3306)
 
To:
192.168.80.151(192.168.80.151:3306) (new master)
 
Starting master switch from 192.168.80.152(192.168.80.152:3306) to 192.168.80.151(192.168.80.151:3306)? (yes/NO): yes
 
Wed Jun 24 15:04:26 2015 - \[info\] Checking whether 192.168.80.151(192.168.80.151:3306) is ok for the new master..
Wed Jun 24 15:04:26 2015 - \[info\]  ok.
Wed Jun 24 15:04:26 2015 - \[info\] \*\* Phase 1: Configuration Check Phase completed.
Wed Jun 24 15:04:26 2015 - \[info\]
Wed Jun 24 15:04:26 2015 - \[info\] \* Phase 2: Rejecting updates Phase..
Wed Jun 24 15:04:26 2015 - \[info\]
Wed Jun 24 15:04:26 2015 - \[info\] Executing master ip online change script to disable write on the current master:
Wed Jun 24 15:04:26 2015 - \[info\]   /usr/bin/master_ip_online_change --command=stop --orig_master_host=192.168.80.152 --orig_master_ip=192.168.80.152 --orig_master_port=3306 --orig_master_user='mhauser' --orig_master_password='mhauser1\\!' --new_master_host=192.168.80.151 --new_master_ip=192.168.80.151 --new_master_port=3306 --new_master_user='mhauser' --new_master_password='mhauser1\\!' --orig_master_ssh_user=mhauser --new_master_ssh_user=mhauser 
Wed Jun 24 15:04:26 2015 140096 Set read_only on the new master.. ok.
Wed Jun 24 15:04:26 2015 142268 Drpping app user on the orig master..
Wed Jun 24 15:04:26 2015 142461 Set read_only=1 on the orig master.. ok.
Wed Jun 24 15:04:26 2015 142896 Killing all application threads..
Wed Jun 24 15:04:26 2015 142912 done.
Wed Jun 24 15:04:26 2015 - \[info\]  ok.
Wed Jun 24 15:04:26 2015 - \[info\] Locking all tables on the orig master to reject updates from everybody (including root):
Wed Jun 24 15:04:26 2015 - \[info\] Executing FLUSH TABLES WITH READ LOCK..
Wed Jun 24 15:04:26 2015 - \[info\]  ok.
Wed Jun 24 15:04:26 2015 - \[info\] Orig master binlog:pos is mysql-bin.000009:342.
Wed Jun 24 15:04:26 2015 - \[info\]  Waiting to execute all relay logs on 192.168.80.151(192.168.80.151:3306)..
Wed Jun 24 15:04:26 2015 - \[info\]  master_pos_wait(mysql-bin.000009:342) completed on 192.168.80.151(192.168.80.151:3306). Executed 0 events.
Wed Jun 24 15:04:26 2015 - \[info\]   done.
Wed Jun 24 15:04:26 2015 - \[info\] Getting new master's binlog name and position..
Wed Jun 24 15:04:26 2015 - \[info\]  mysql-bin.000012:326
Wed Jun 24 15:04:26 2015 - \[info\]  All other slaves should start replication from here. Statement should be: CHANGE MASTER TO MASTER_HOST='192.168.80.151', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000012', MASTER_LOG_POS=326, MASTER_USER='repl', MASTER_PASSWORD='xxx';
Wed Jun 24 15:04:26 2015 - \[info\] Executing master ip online change script to allow write on the new master:
Wed Jun 24 15:04:26 2015 - \[info\]   /usr/bin/master_ip_online_change --command=start --orig_master_host=192.168.80.152 --orig_master_ip=192.168.80.152 --orig_master_port=3306 --orig_master_user='mhauser' --orig_master_password='mhauser1\\!' --new_master_host=192.168.80.151 --new_master_ip=192.168.80.151 --new_master_port=3306 --new_master_user='mhauser' --new_master_password='mhauser1\\!' --orig_master_ssh_user=mhauser --new_master_ssh_user=mhauser 
Wed Jun 24 15:04:26 2015 603460 Set read_only=0 on the new master.
Wed Jun 24 15:04:26 2015 604067 Creating app user on the new master..
Wed Jun 24 15:04:31 2015 - \[info\]  ok.
Wed Jun 24 15:04:31 2015 - \[info\]
Wed Jun 24 15:04:31 2015 - \[info\] \* Switching slaves in parallel..
Wed Jun 24 15:04:31 2015 - \[info\]
Wed Jun 24 15:04:31 2015 - \[info\] Unlocking all tables on the orig master:
Wed Jun 24 15:04:31 2015 - \[info\] Executing UNLOCK TABLES..
Wed Jun 24 15:04:31 2015 - \[info\]  ok.
Wed Jun 24 15:04:31 2015 - \[info\] All new slave servers switched successfully.
Wed Jun 24 15:04:31 2015 - \[info\]
Wed Jun 24 15:04:31 2015 - \[info\] \* Phase 5: New master cleanup phase..
Wed Jun 24 15:04:31 2015 - \[info\]
Wed Jun 24 15:04:31 2015 - \[info\]  192.168.80.151: Resetting slave info succeeded.
Wed Jun 24 15:04:31 2015 - \[info\] Switching master to 192.168.80.151(192.168.80.151:3306) completed successfully.

\[mhauser@maria2 ~\]$ ifconfig
eth0      Link encap:Ethernet  HWaddr 00:0C:29:52:98:08 
          inet addr:192.168.80.152  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe52:9808/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:2393 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2108 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:277840 (271.3 KiB)  TX bytes:344249 (336.1 KiB)
 
lo        Link encap:Local Loopback 
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:466 errors:0 dropped:0 overruns:0 frame:0
          TX packets:466 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:72206 (70.5 KiB)  TX bytes:72206 (70.5 KiB)
 
\[mhauser@maria2 ~\]$
