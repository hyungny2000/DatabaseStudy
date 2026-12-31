---
source: http://blog.naver.com/hanajava/220394699137
---
**■ MariaDB MHA - Failover Test**

|     |     |     |
| --- | --- | --- |
| **Task** | **Node1(Master)** | **Node2(Slave)** |
| mysqld 서비스 시작 | \[mysql@maria1 ~\]$ service mysqld start<br>Starting MySQL..                                      \[  OK  \] | \[mysql@maria2 ~\]$ service mysqld start<br>Starting MySQL..                                        \[  OK  \] |
| VIP 시작 | \[mhauser@maria1 ~\]$ sudo ifconfig eth0:0 192.168.80.155<br><br>​\[mhauser@maria1 ~\]$ sudo /sbin/arping -c3 -D -I eth0 -s 192.168.80.155 192.168.80.155 |     |
| VIP 확인 | \-- eth0:0 이 보여야 한다.<br><br>\[mysql@maria1 ~\]$ ifconfig | \-- eth0:0 이 없어야 한다.<br><br> \[mysql@maria2 ~\]$ ifconfig |
| slave 지정 및 시작 |     | Maria02 \[(none)\]> CHANGE MASTER TO MASTER_HOST='192.168.80.151', MASTER_PORT=3306, MASTER_USER='repl', \\<br>    -> MASTER_PASSWORD='repl1!', master_log_file='mysql-bin.000007', master_log_pos=326;<br>Query OK, 0 rows affected (0.01 sec)<br> <br>Maria02 \[(none)\]> start slave;<br>Query OK, 0 rows affected (0.01 sec)<br> <br>Maria02 \[(none)\]> show slave status\\G |
| mha 상태 체크 |     | \[mhauser@maria2 ~\]$ masterha_check_ssh --conf=/etc/mha.cnf<br><br>\[mhauser@maria2 ~\]$ masterha_check_repl --conf=/etc/mha.cnf<br><br>\[mhauser@maria2 ~\]$ masterha_check_status --conf=/etc/mha.cnf​ |
| mha 데몬 시작 |     | \[mhauser@maria2 ~\]$ nohup masterha_manager --conf=/etc/mha.cnf < /dev/null > /home/mhauser/logs/mha_d.log 2>&1 & |
| 장애발생 | --Master의 mysqld를 중지한다.<br><br>\[mysql@maria1 ~\]$ service mysqld stop<br>Shutting down MySQL..                               \[  OK  \] | \--mha 데몬이 master를 모니터링하다가 서비스 장애 발생을 확인하여 slave를 master로 변경한다.<br><br>1\. ​Master mysqld 서비스 체크<br><br>2\. Slave를 Master로 변경<br><br>3\. VIP를 node1에서 중지하고, node2에서 시작<br><br>4\. mha 데몬이 중지됨 |
| VIP 확인 | \-- eth0:0 이 없어야 한다.<br><br>\[mysql@maria1 ~\]$ ifconfig | \-- eth0:0 이 있어야 한다.<br><br>\[mysql@maria2 ~\]$ ifconfig |
| Client | ​--클라이언트 프로그램은 VIP를 이용하여 접속하므로, 한쪽 node에 장애가 발생하더라도 failover를 통해 중단 없이 서비스를 제공받는다. ​<br><br> D:\\>mysql -u root -p -h 192.168.80.155<br>Enter password: \*\*\*\*\*\*<br>Welcome to the MariaDB monitor.  Commands end with ; or \\g.<br>Your MariaDB connection id is 18<br>Server version: 10.0.19-MariaDB-log MariaDB Server<br><br>Copyright (c) 2000, 2014, Oracle, SkySQL Ab and others.<br><br>Type 'help;' or '\\h' for help. Type '\\c' to clear the current input statement.<br><br>MariaDB \[(none)\]> |     |

**1\. node1(Master)**
Maria01 \[(none)\]> **show master status;**
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000008 |      326 |              |                  |
+------------------+----------+--------------+------------------+
1 row in set (0.00 sec)

​
Maria01 \[(none)\]> **show slave status\\G**
Empty set (0.00 sec)
​
​

**\[mhauser@maria1 ~\]$ ifconfig
**eth0      Link encap:Ethernet  HWaddr 00:0C:29:75:38:6F
          inet addr:192.168.80.151  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe75:386f/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:143762 errors:0 dropped:0 overruns:0 frame:0
          TX packets:206162 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:155341927 (148.1 MiB)  TX bytes:244768030 (233.4 MiB)
eth0:0    Link encap:Ethernet  HWaddr 00:0C:29:75:38:6F
          inet addr:192.168.80.155  Bcast:192.168.80.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
lo        Link encap:Local Loopback
          ~~~ 생략 ~~~~​

**\[mysql@maria1 ~\]$ service mysqld stop**
Shutting down MySQL...                                     \[  OK  \]

**\[mysql@maria1 ~\]$ ifconfig**
eth0      Link encap:Ethernet  HWaddr 00:0C:29:75:38:6F
          inet addr:192.168.80.151  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe75:386f/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:144356 errors:0 dropped:0 overruns:0 frame:0
          TX packets:206651 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:155421278 (148.2 MiB)  TX bytes:244846240 (233.5 MiB)
lo        Link encap:Local Loopback
          ~~~ 생략 ~~~~    

**2. node2(Slave)**
Maria02 \[(none)\]> **show master status;**
+------------------+----------+--------------+------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+------------------+----------+--------------+------------------+
| mysql-bin.000008 |      326 |              |                  |
+------------------+----------+--------------+------------------+
1 row in set (0.00 sec)
​
Maria02 \[(none)\]> **show slave status\\G**
Empty set (0.00 sec)
​
**\[mhauser@maria2 ~\]$ ifconfig**
eth0      Link encap:Ethernet  HWaddr 00:0C:29:09:9A:7A
          inet addr:192.168.80.152  Bcast:192.168.80.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe09:9a7a/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:198718 errors:0 dropped:0 overruns:0 frame:0
          TX packets:123589 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:244094021 (232.7 MiB)  TX bytes:125261041 (119.4 MiB)
eth0:0    Link encap:Ethernet  HWaddr 00:0C:29:09:9A:7A
          inet addr:192.168.80.155  Bcast:192.168.80.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
lo        Link encap:Local Loopback
​          ~~~ 생략 ~~~~​

**\[mhauser@maria2 ~\]$ tail -f mha_d.log
**Wed Aug 31 21:16:07 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
  Creating /mariadb/mysql if not exists..    ok.
  Checking output directory is accessible or not..
   ok.
  Binlog found at /mariadb/data, up to mysql-bin.000008
Wed Aug 31 21:18:04 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Aug 31 21:18:04 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Wed Aug 31 21:18:04 2016 - \[info\] Reading server configuration from /etc/mha.cnf..

**\[mhauser@maria2 ~\]$ tail -f mha.log
**Wed Aug 31 21:16:09 2016 - \[info\] Starting ping health check on 192.168.80.151(192.168.80.151:3306)..
Wed Aug 31 21:16:09 2016 - \[info\] Ping(SELECT) succeeded, waiting until MySQL doesn't respond..
Wed Aug 31 21:17:54 2016 - \[warning\] Got error on MySQL select ping: 2006 (MySQL server has gone away)
Wed Aug 31 21:17:55 2016 - \[info\] Executing SSH check script: save_binary_logs --command=test --start_pos=4 --binlog_dir=/mariadb/data --output_file=/mariadb/mysql/save_binary_logs_test --manager_version=0.56 --binlog_prefix=mysql-bin
Wed Aug 31 21:17:55 2016 - \[info\] HealthCheck: SSH to 192.168.80.151 is reachable.
Wed Aug 31 21:17:57 2016 - \[warning\] Got error on MySQL connect: 2013 (Lost connection to MySQL server at 'reading initial communication packet', system error: 111)
Wed Aug 31 21:17:57 2016 - \[warning\] Connection failed 2 time(s)..
Wed Aug 31 21:18:00 2016 - \[warning\] Got error on MySQL connect: 2013 (Lost connection to MySQL server at 'reading initial communication packet', system error: 111)
Wed Aug 31 21:18:00 2016 - \[warning\] Connection failed 3 time(s)..
Wed Aug 31 21:18:04 2016 - \[warning\] Got error on MySQL connect: 2013 (Lost connection to MySQL server at 'reading initial communication packet', system error: 111)
Wed Aug 31 21:18:04 2016 - \[warning\] Connection failed 4 time(s)..
Wed Aug 31 21:18:04 2016 - \[warning\] Master is not reachable from health checker!
Wed Aug 31 21:18:04 2016 - \[warning\] Master 192.168.80.151(192.168.80.151:3306) is not reachable!
Wed Aug 31 21:18:04 2016 - \[warning\] SSH is reachable.
Wed Aug 31 21:18:04 2016 - \[info\] Connecting to a master server failed. Reading configuration file /etc/masterha_default.cnf and /etc/mha.cnf again, and trying to connect to all servers to check server status..
Wed Aug 31 21:18:04 2016 - \[warning\] Global configuration file /etc/masterha_default.cnf not found. Skipping.
Wed Aug 31 21:18:04 2016 - \[info\] Reading application default configuration from /etc/mha.cnf..
Wed Aug 31 21:18:04 2016 - \[info\] Reading server configuration from /etc/mha.cnf..
Wed Aug 31 21:18:04 2016 - \[info\] GTID failover mode = 0
Wed Aug 31 21:18:04 2016 - \[info\] Dead Servers:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.151(192.168.80.151:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Alive Servers:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Alive Slaves:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.0.19-MariaDB-log (oldest major version between slaves) log-bin:enabled
Wed Aug 31 21:18:04 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Checking slave configurations..
Wed Aug 31 21:18:04 2016 - \[warning\]  relay_log_purge=0 is not set on slave 192.168.80.152(192.168.80.152:3306).
Wed Aug 31 21:18:04 2016 - \[info\] Checking replication filtering settings..
Wed Aug 31 21:18:04 2016 - \[info\]  Replication filtering check ok.
Wed Aug 31 21:18:04 2016 - \[info\] Master is down!
Wed Aug 31 21:18:04 2016 - \[info\] Terminating monitoring script.
Wed Aug 31 21:18:04 2016 - \[info\] Got exit code 20 (Master dead).
Wed Aug 31 21:18:04 2016 - \[info\] MHA::MasterFailover version 0.56.
Wed Aug 31 21:18:04 2016 - \[info\] Starting master failover.
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 1: Configuration Check Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] GTID failover mode = 0
Wed Aug 31 21:18:04 2016 - \[info\] Dead Servers:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.151(192.168.80.151:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Checking master reachability via MySQL(double check)...
Wed Aug 31 21:18:04 2016 - \[info\]  ok.
Wed Aug 31 21:18:04 2016 - \[info\] Alive Servers:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Alive Slaves:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.0.19-MariaDB-log (oldest major version between slaves) log-bin:enabled
Wed Aug 31 21:18:04 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Starting Non-GTID based failover.
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \*\* Phase 1: Configuration Check Phase completed.
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 2: Dead Master Shutdown Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] Forcing shutdown so that applications never connect to the current master..
Wed Aug 31 21:18:04 2016 - \[info\] Executing master IP deactivation script:
Wed Aug 31 21:18:04 2016 - \[info\]   /usr/bin/mha_failover --orig_master_host=192.168.80.151 --orig_master_ip=192.168.80.151 --orig_master_port=3306 --command=stopssh --ssh_user=mhauser

IN SCRIPT TEST====sudo /sbin/ifconfig eth0:0 down==sudo /sbin/ifconfig eth0:0 192.168.80.155/24===
stopsshDisabling the VIP on old master: 192.168.80.151
Wed Aug 31 21:18:04 2016 - \[info\]  done.
Wed Aug 31 21:18:04 2016 - \[warning\] shutdown_script is not set. Skipping explicit shutting down of the dead master.
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 2: Dead Master Shutdown Phase completed.
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 3: Master Recovery Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 3.1: Getting Latest Slaves Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] The latest binary log file/position on all slaves is mysql-bin.000008:326
Wed Aug 31 21:18:04 2016 - \[info\] Latest slaves (Slaves that received relay log files to the latest):
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.0.19-MariaDB-log (oldest major version between slaves) log-bin:enabled
Wed Aug 31 21:18:04 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Wed Aug 31 21:18:04 2016 - \[info\] The oldest binary log file/position on all slaves is mysql-bin.000008:326
Wed Aug 31 21:18:04 2016 - \[info\] Oldest slaves:
Wed Aug 31 21:18:04 2016 - \[info\]   192.168.80.152(192.168.80.152:3306)  Version=10.0.19-MariaDB-log (oldest major version between slaves) log-bin:enabled
Wed Aug 31 21:18:04 2016 - \[info\]     Replicating from 192.168.80.151(192.168.80.151:3306)
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 3.2: Saving Dead Master's Binlog Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] Fetching dead master's binary logs..
Wed Aug 31 21:18:04 2016 - \[info\] Executing command on the dead master 192.168.80.151(192.168.80.151:3306): save_binary_logs --command=save --start_file=mysql-bin.000008  --start_pos=326 --binlog_dir=/mariadb/data --output_file=/mariadb/mysql/saved_master_binlog_from_192.168.80.151_3306_20160831211804.binlog --handle_raw_binlog=1 --disable_log_bin=0 --manager_version=0.56
  Creating /mariadb/mysql if not exists..    ok.
 Concat binary/relay logs from mysql-bin.000008 pos 326 to mysql-bin.000008 EOF into /mariadb/mysql/saved_master_binlog_from_192.168.80.151_3306_20160831211804.binlog ..
  Dumping binlog format description event, from position 0 to 248.. ok.
  Dumping effective binlog data from /mariadb/data/mysql-bin.000008 position 326 to tail(345).. ok.
sh: mysqlbinlog: command not found
Failed to save binary log: /mariadb/mysql/saved_master_binlog_from_192.168.80.151_3306_20160831211804.binlog is broken!
 at /usr/bin/save_binary_logs line 176
Wed Aug 31 21:18:04 2016 - \[error\]\[/usr/share/perl5/vendor_perl/MHA/MasterFailover.pm, ln760\] Failed to save binary log events from the orig master. Maybe disks on binary logs are not accessible or binary log itself is corrupt?
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 3.3: Determining New Master Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] Finding the latest slave that has all relay logs for recovering other slaves..
Wed Aug 31 21:18:04 2016 - \[info\] All slaves received relay logs to the same position. No need to resync each other.
Wed Aug 31 21:18:04 2016 - \[info\] Searching new master from slaves..
Wed Aug 31 21:18:04 2016 - \[info\]  Candidate masters from the configuration file:
Wed Aug 31 21:18:04 2016 - \[info\]  Non-candidate masters:
Wed Aug 31 21:18:04 2016 - \[info\] New master is 192.168.80.152(192.168.80.152:3306)
Wed Aug 31 21:18:04 2016 - \[info\] Starting master failover..
Wed Aug 31 21:18:04 2016 - \[info\]
From:
192.168.80.151(192.168.80.151:3306) (current master)
 +--192.168.80.152(192.168.80.152:3306)
To:
192.168.80.152(192.168.80.152:3306) (new master)
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 3.3: New Master Diff Log Generation Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\]  This server has all relay logs. No need to generate diff files from the latest slave.
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \* Phase 3.4: Master Log Apply Phase..
Wed Aug 31 21:18:04 2016 - \[info\]
Wed Aug 31 21:18:04 2016 - \[info\] \*NOTICE: If any error happens from this phase, manual recovery is needed.
Wed Aug 31 21:18:04 2016 - \[info\] Starting recovery on 192.168.80.152(192.168.80.152:3306)..
Wed Aug 31 21:18:04 2016 - \[info\]  This server has all relay logs. Waiting all logs to be applied..
Wed Aug 31 21:18:04 2016 - \[info\]   done.
Wed Aug 31 21:18:04 2016 - \[info\]  All relay logs were successfully applied.
Wed Aug 31 21:18:04 2016 - \[info\] Getting new master's binlog name and position..
Wed Aug 31 21:18:04 2016 - \[info\]  mysql-bin.000008:326
Wed Aug 31 21:18:04 2016 - \[info\]  All other slaves should start replication from here. Statement should be: CHANGE MASTER TO MASTER_HOST='192.168.80.152', MASTER_PORT=3306, MASTER_LOG_FILE='mysql-bin.000008', MASTER_LOG_POS=326, MASTER_USER='repl', MASTER_PASSWORD='xxx';
Wed Aug 31 21:18:04 2016 - \[info\] Executing master IP activate script:
Wed Aug 31 21:18:04 2016 - \[info\]   /usr/bin/mha_failover --command=start --ssh_user=mhauser --orig_master_host=192.168.80.151 --orig_master_ip=192.168.80.151 --orig_master_port=3306 --new_master_host=192.168.80.152 --new_master_ip=192.168.80.152 --new_master_port=3306 --new_master_user='mhauser' --new_master_password='mhauser1\\!'

IN SCRIPT TEST====sudo /sbin/ifconfig eth0:0 down==sudo /sbin/ifconfig eth0:0 192.168.80.155/24===
Enabling the VIP - 192.168.80.155/24 on the new master - 192.168.80.152
Wed Aug 31 21:18:08 2016 - \[info\]  OK.
Wed Aug 31 21:18:08 2016 - \[info\] Setting read_only=0 on 192.168.80.152(192.168.80.152:3306)..
Wed Aug 31 21:18:08 2016 - \[info\]  ok.
Wed Aug 31 21:18:08 2016 - \[info\] \*\* Finished master recovery successfully.
Wed Aug 31 21:18:08 2016 - \[info\] \* Phase 3: Master Recovery Phase completed.
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] \* Phase 4: Slaves Recovery Phase..
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] \* Phase 4.1: Starting Parallel Slave Diff Log Generation Phase..
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] Generating relay diff files from the latest slave succeeded.
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] \* Phase 4.2: Starting Parallel Slave Log Apply Phase..
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] All new slave servers recovered successfully.
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] \* Phase 5: New master cleanup phase..
Wed Aug 31 21:18:08 2016 - \[info\]
Wed Aug 31 21:18:08 2016 - \[info\] Resetting slave info on the new master..
Wed Aug 31 21:18:08 2016 - \[info\]  192.168.80.152: Resetting slave info succeeded.
Wed Aug 31 21:18:08 2016 - \[info\] Master failover to 192.168.80.152(192.168.80.152:3306) completed successfully.
Wed Aug 31 21:18:08 2016 - \[info\]
\----- Failover Report -----
mha: MySQL Master failover 192.168.80.151(192.168.80.151:3306) to 192.168.80.152(192.168.80.152:3306) succeeded
Master 192.168.80.151(192.168.80.151:3306) is down!
Check MHA Manager logs at maria2:/home/mhauser/mha.log for details.
Started automated(non-interactive) failover.
Invalidated master IP address on 192.168.80.151(192.168.80.151:3306)
The latest slave 192.168.80.152(192.168.80.152:3306) has all relay logs for recovery.
Selected 192.168.80.152(192.168.80.152:3306) as a new master.
192.168.80.152(192.168.80.152:3306): OK: Applying all logs succeeded.
192.168.80.152(192.168.80.152:3306): OK: Activated master IP address.
Generating relay diff files from the latest slave succeeded.
192.168.80.152(192.168.80.152:3306): Resetting slave info succeeded.
Master failover to 192.168.80.152(192.168.80.152:3306) completed successfully.
