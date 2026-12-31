---
source: http://hyeonil.blogspot.com/2016/05/mariadb-replication.html
---
### MariaDB Replication(복제) 설정

Replication?
Replication은 MariaDB에서 제공하는 Master-Slave간에 데이터를 복제(이중화)하는 기능입니다. MariaDB에서는 Replication외에도 Galera Cluster를 이용하는 방법도 있습니다.
\* 적용 환경
Master OS          : CentOS 7
Master DMBS     : MariaDB 10.1.11
Slave OS            : CentOS 7
Slave DBMS       : MariaDB 10.1.11
**\* Replication 설정 시 Master와 Slave에 동일한 구조의 DB나 TABLE이 존재해야 합니다.**
1\. Master 설정
/etc/my.cnf.d/ 에서 server.cnf(혹은 my.cnf)파일에 다음과 같이 설정합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6 | `[mysqld]`<br>`server-id               = 1`<br>`log_bin                 = /var/log/mysql/mariadb-bin`<br>`log_bin_index           = /var/log/mysql/mariadb-bin.index`<br>`expire_logs_days        = 10`<br>`max_binlog_size         = 100M` |

**\* 여기서 /var/log/mysql/은 소유자가 mysql이어야 합니다.**
그 후 DBMS 재시작을 합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1   | `service mariadb restart` |

MariaDB에 접속하여 Replication 사용자를 생성합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2 | `CREATE` `USER` `'replication_user'``@``'%'` `IDENTIFIED` `BY` `'password'``;`<br>`GRANT` `REPLICATION SLAVE` `ON` `*.*` `TO` `replication_user;` |

운영중인 서버라면 DB에 락을 걸어주고 MASTER정보를 조회합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2 | `FLUSH TABLES` `WITH` `READ` `LOCK; # 운영중인 서버라면 테이블에 락을 걸어준다.`<br>`SHOW MASTER STATUS; # MASTER 정보를 조회` |

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5 | `+--------------------+----------+--------------+------------------+`<br>`\| File               \| Position \| Binlog_Do_DB \| Binlog_Ignore_DB \|`<br>`+--------------------+----------+--------------+------------------+`<br>`\| mariadb-bin.000005 \|     2033 \|              \|                  \|`<br>`+--------------------+----------+--------------+------------------+` |

**\* 여기서 File과 Position은 Slave 설정 시 필요하니 잘 기억해 두세요.**
2\. Slave 설정
/etc/my.cnf.d/ 에서 server.cnf(혹은 my.cnf)파일에 다음과 같이 설정합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13 | `[mysqld]`<br>`server-id               = 2`<br>`log_bin                 = /var/log/mysql/mariadb-bin`<br>`log_bin_index           = /var/log/mysql/mariadb-bin.index`<br>`expire_logs_days        = 10`<br>`max_binlog_size         = 100M`<br>`relay_log               = /var/log/mysql/relay-bin`<br>`relay_log_index         = /var/log/mysql/relay-bin.index`<br>`relay_log_info_file     = /var/log/mysql/relay-bin.info`<br>`log_slave_updates`<br>`replicate-ignore-db     = test`<br>`replicate-ignore-db     = information_schema`<br>`replicate-ignore-db     = mysql` |

replicate-ignore-db는 복제하지 않을 DB를 지정해주는 것입니다.
replicate-ignore-db 외에도 replicate-do-table, replicate-do-db 등 특정 DB 혹은 테이블만 지정해서 복제하는 방법도 있습니다.
이제 DBMS를 재시작 합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1   | `service mariadb restart` |

이제 mariadb에 접속하여 다음의 명령어를 실행시킵니다.
여기서 MASTER_LOG_FILE과 MASTER_LOG_POS는 Master 정보(Master 설정 시 조회한 정보)와 동일하게 설정합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12 | `CHANGE MASTER` `TO`<br>`MASTER_HOST=``'Master IP'``,`<br>`MASTER_USER=``'replication_user'``,`<br>`MASTER_PASSWORD=``'password'``,`<br>`MASTER_PORT=portNumber,`<br>`MASTER_LOG_FILE=``'Master File'``,`<br>`MASTER_LOG_POS=Master Position,`<br>`MASTER_CONNECT_RETRY=10;`<br><br>`FLUSH` `PRIVILEGES``;`<br><br>`START SLAVE;` |

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1   | `SHOW SLAVE STATUS\G;` |

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48 | `*************************** 1. row ***************************`<br>               `Slave_IO_State: Waiting for master to send event`<br>                  `Master_Host: ip`<br>                  `Master_User: replication_user`<br>                  `Master_Port: port`<br>                `Connect_Retry: 10`<br>              `Master_Log_File: master file`<br>          `Read_Master_Log_Pos: master pos`<br>               `Relay_Log_File: relay file`<br>                `Relay_Log_Pos: relay pos`<br>        `Relay_Master_Log_File: relay master file`<br>             `Slave_IO_Running: Yes`<br>            `Slave_SQL_Running: Yes`<br>              `Replicate_Do_DB:`<br>          `Replicate_Ignore_DB: test,information_schema,mysql`<br>           `Replicate_Do_Table:`<br>       `Replicate_Ignore_Table:`<br>      `Replicate_Wild_Do_Table:`<br>  `Replicate_Wild_Ignore_Table:`<br>                   `Last_Errno: 0`<br>                   `Last_Error:`<br>                 `Skip_Counter: 0`<br>          `Exec_Master_Log_Pos: exec master pos`<br>              `Relay_Log_Space: relay log space`<br>              `Until_Condition: None`<br>               `Until_Log_File:`<br>                `Until_Log_Pos: 0`<br>           `Master_SSL_Allowed: No`<br>           `Master_SSL_CA_File:`<br>           `Master_SSL_CA_Path:`<br>              `Master_SSL_Cert:`<br>            `Master_SSL_Cipher:`<br>               `Master_SSL_Key:`<br>        `Seconds_Behind_Master: 0`<br>`Master_SSL_Verify_Server_Cert: No`<br>                `Last_IO_Errno: 0`<br>                `Last_IO_Error:`<br>               `Last_SQL_Errno: 0`<br>               `Last_SQL_Error:`<br>  `Replicate_Ignore_Server_Ids:`<br>             `Master_Server_Id: 1`<br>               `Master_SSL_Crl:`<br>           `Master_SSL_Crlpath:`<br>                   `Using_Gtid: No`<br>                  `Gtid_IO_Pos:`<br>      `Replicate_Do_Domain_Ids:`<br>  `Replicate_Ignore_Domain_Ids:`<br>                `Parallel_Mode: conservative` |

위의 명령어를 통해 slave 상태를 조회할 수 있습니다.
slave상태를 조회 시 에러가 없다면 설정이 완료되었습니다.
이제 Master로 다시 돌아가서 락을 해제합니다.

[?](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html#)

|     |     |
| :--- | :--- |
| 1   | `UNLOCK TABLES;` |

Posted by [Hyeonil Jeong](https://plus.google.com/108950067977492994909) at [9:27 AM](http://hyeonil.blogspot.kr/2016/05/mariadb-replication.html)
[Email This](https://www.blogger.com/share-post.g?blogID=1655735950890811616&postID=2057318339494950182&target=email)[BlogThis!](https://www.blogger.com/share-post.g?blogID=1655735950890811616&postID=2057318339494950182&target=blog)[Share to Twitter](https://www.blogger.com/share-post.g?blogID=1655735950890811616&postID=2057318339494950182&target=twitter)[Share to Facebook](https://www.blogger.com/share-post.g?blogID=1655735950890811616&postID=2057318339494950182&target=facebook)[Share to Pinterest](https://www.blogger.com/share-post.g?blogID=1655735950890811616&postID=2057318339494950182&target=pinterest)

<https://plus.google.com/share?app=110&url=http%3A%2F%2Fhyeonil.blogspot.com%2F2016%2F05%2Fmariadb-replication.html>

Labels: [MariaDB](http://hyeonil.blogspot.kr/search/label/MariaDB)
