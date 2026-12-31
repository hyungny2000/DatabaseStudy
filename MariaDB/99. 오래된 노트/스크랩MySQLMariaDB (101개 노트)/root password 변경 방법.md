---
source: http://bstar36.tistory.com/299
---
## [root password 변경 방법](http://bstar36.tistory.com/299)

[MYSQL and Maria](http://bstar36.tistory.com/category/MYSQL%20and%20Maria)2016.08.03 17:48

- 

- [ 댓글로](http://bstar36.tistory.com/299#ycmt)
- [ 이전글](http://bstar36.tistory.com/300)
- [다음글 ](http://bstar36.tistory.com/298)

설치 후 root 패스워드 변경 방법

|     |     |
| --- | --- |
| 터미널 #1 (safe 모드로 기동) | 터미널 #2 (패스워드 변경) |
| \[root@Mariacluster1 mysql\]# **mysqld_safe --skip-grant-tables &**<br><br>\[1\] 13103<br><br>\[root@Mariacluster1 mysql\]# 160728 13:57:55 mysqld_safe Logging to '/var/lib/mysql/Mariacluster1.err'.<br><br>160728 13:57:56 mysqld_safe Starting mysqld daemon with databases from /var/lib/mysql |     |
|     | \[root@Mariacluster1 ~\]# **mysql -u root**<br><br>Welcome to the MariaDB monitor.  Commands end with ; or \\g.<br><br>Your MariaDB connection id is 2<br><br>Server version: 10.1.16-MariaDB MariaDB Server<br><br>Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.<br><br>Type 'help;' or '\\h' for help. Type '\\c' to clear the current input statement.<br><br>MariaDB \[(none)\]> **use mysql**<br><br>Reading table information for completion of table and column names<br><br>You can turn off this feature to get a quicker startup with -A<br><br>Database changed<br><br>MariaDB \[mysql\]> **update user set password=PASSWORD("root1122") where User='root';**<br><br>Query OK, 4 rows affected (0.00 sec)<br><br>Rows matched: 4  Changed: 4  Warnings: 0<br><br>MariaDB \[mysql\]> **flush privileges;**<br><br>Query OK, 0 rows affected (0.00 sec)<br><br>MariaDB \[mysql\]> **exit**<br><br>Bye |
| \[root@Mariacluster1 mysql\]# **service mysql restart**<br><br>Shutting down MySQL..160728 14:02:45 mysqld_safe mysqld from pid file /var/lib/mysql/Mariacluster1.pid ended<br><br> SUCCESS!<br><br>Starting MySQL. SUCCESS!<br><br>\[1\]+  Done                    mysqld_safe --skip-grant-tables |     |
|     | \[root@Mariacluster1 ~\]# **mysql -uroot -proot1122 mysql**<br><br>Reading table information for completion of table and column names<br><br>You can turn off this feature to get a quicker startup with -A<br><br>Welcome to the MariaDB monitor.  Commands end with ; or \\g.<br><br>Your MariaDB connection id is 5<br><br>Server version: 10.1.16-MariaDB MariaDB Server<br><br>Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.<br><br>Type 'help;' or '\\h' for help. Type '\\c' to clear the current input statement.<br><br>MariaDB \[mysql\]> |

<http://bstar36.tistory.com/toolbar/popup/abuseReport/?entryId=299>

 [Maria](http://bstar36.tistory.com/tag/Maria), [mysql](http://bstar36.tistory.com/tag/mysql), [패스워드 변경 방법](http://bstar36.tistory.com/tag/%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%20%EB%B3%80%EA%B2%BD%20%EB%B0%A9%EB%B2%95)

[Trackback +0](http://bstar36.tistory.com/299#tb)

# [[#|Comment +0]]

[**‹** Prev](http://bstar36.tistory.com/300) [1](http://bstar36.tistory.com/343)  [40](http://bstar36.tistory.com/304) [41](http://bstar36.tistory.com/302) [42](http://bstar36.tistory.com/301) [43](http://bstar36.tistory.com/300)  [45](http://bstar36.tistory.com/298) [46](http://bstar36.tistory.com/297) [47](http://bstar36.tistory.com/296) [48](http://bstar36.tistory.com/295)  [301](http://bstar36.tistory.com/1) [Next **›**](http://bstar36.tistory.com/298)
