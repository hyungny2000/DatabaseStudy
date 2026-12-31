---
source: https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27
---
# ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'

[편집하기 ✏](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit) [기록 ](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=history) [역링크 ](https://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EA%B0%80%EB%A6%AC%ED%82%A4%EB%8A%94%EB%AC%B8%EC%84%9C/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27)

|     |     |
| :---: | --- |
| ![[32px-Yes_check.svg 1.png\|32x32]] | **페도라 16, xampp-linux-1.7.7**에서 테스트하였습니다. |

## 목차

- [1.1. 상황 1: MySQL 클라이언트만 설치됨](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#.EC.83.81.ED.99.A9_1:_MySQL_.ED.81.B4.EB.9D.BC.EC.9D.B4.EC.96.B8.ED.8A.B8.EB.A7.8C_.EC.84.A4.EC.B9.98.EB.90.A8)

- [1.2. 상황 2: mysqld가 시작되지 않음](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#.EC.83.81.ED.99.A9_2:_mysqld.EA.B0.80_.EC.8B.9C.EC.9E.91.EB.90.98.EC.A7.80_.EC.95.8A.EC.9D.8C)

- [2.1. 확인](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#.ED.99.95.EC.9D.B8)

- [2.2.1. 방법 1](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#.EB.B0.A9.EB.B2.95_1)

- [2.2.2. 방법 2](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#.EB.B0.A9.EB.B2.95_2)

- [3. 같이 보기](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#.EA.B0.99.EC.9D.B4_.EB.B3.B4.EA.B8.B0)

## 1. 문제상황 1: MySQL 설치 후\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=1)\]

**[리눅스 MySQL 설치](https://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_MySQL_%EC%84%A4%EC%B9%98)** 문서를 참고하십시오.

- MySQL 설치 후, mysql 명령어로는 접속이 안되는 현상

**\[root@zetawiki ~\]#** mysql
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2)

**\[root@zetawiki ~\]#** find / -name mysql.sock

→ mysql.sock이 없다.

### 1.1. 상황 1: MySQL 클라이언트만 설치됨\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=2)\]

- mysql-server 설치 확인

**\[root@zetawiki ~\]#** rpm -qa | grep ^mysql
mysql-5.1.69-1.el6_4.x86_64
mysql-libs-5.1.69-1.el6_4.x86_64

→ mysql-server 패키지(서버)가 설치되어야 하는데, mysql 패키지(클라이언트)만 설치되어 있다.

해결방법

- 다음 명령어로 mysql-server 패키지를 설치하자.

yum install mysql-server

### 1.2. 상황 2: mysqld가 시작되지 않음\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=3)\]

**\[root@zetawiki ~\]#**  rpm -qa | grep ^mysql
mysql-5.1.69-1.el6_4.x86_64
mysql-libs-5.1.69-1.el6_4.x86_64
mysql-server-5.1.69-1.el6_4.x86_64

→ mysql-server가 설치되어 있다.

**\[root@zetawiki ~\]#** service mysqld status
mysqld is stopped

→ mysqld 가 중지되어 있다.

다음 명령어로 실행하면 된다.

service mysqld start

## 2. 문제상황 2: XAMPP 설치 후\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=4)\]

- XAMPP 설치 후, 웹으로 볼 때는 잘 되는데 쉘에서 실행할 때는 mysql_connect가 되지 않는 현상

**\[root@zetawiki ~\]#** php update_0.php
PHP Warning:  mysql_connect(): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2) in /root/update_0.php on line 2

### 2.1. 확인\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=5)\]

- mysql.sock의 위치를 확인

**\[root@zetawiki ~\]#** find / -name mysql.sock
/opt/lampp/var/mysql/mysql.sock
**\[root@zetawiki ~\]#** netstat -an | grep mysql
unix  2      \[ ACC \]     STREAM     LISTENING     780037 /opt/lampp/var/mysql/mysql.sock

- php.ini의 위치를 확인

**\[root@zetawiki ~\]#** find / -name php.ini
/etc/php.ini
/opt/lampp/etc/php.ini

→ 위에서 보듯이 php.ini가 2개 있다. 즉 이 서버에는 php가 2개 있다.
→ /opt/lampp/etc/php.ini에서는 /opt/lampp/var/mysql/mysql.sock로, /etc/php.ini에는 /var/lib/mysql/mysql.sock로 설정되어 있다.
→ 맨 위 현상에서 보듯이 lampp(XAMPP)에서 제공된 php 대신 기본설치되어 있던 php가 구동되고 있다.

### 2.2. 해결 방법\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=6)\]

- 해결 방법은 다음 2가지로 생각할 수 있다. XAMPP가 제공하는 php를 사용하든가, 위에서 사용했던 php가 찾는 /var/lib/mysql/mysql.sock를 /opt/lampp/var/mysql/mysql.sock로 심볼릭 링크를 걸어주는 방법이다.

#### 2.2.1. 방법 1\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=7)\]

- XAMPP가 제공하는 php를 사용.

**\[root@zetawiki ~\]#** /opt/lampp/bin/php update_0.php

#### 2.2.2. 방법 2\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=8)\]

- /var/lib/mysql/ 디렉토리를 생성
- mysql.sock 심볼릭 링크 설정

**\[root@zetawiki ~\]#** mkdir /var/lib/mysql/
**\[root@zetawiki ~\]#** ln -s /opt/lampp/var/mysql/mysql.sock /var/lib/mysql/mysql.sock
**\[root@zetawiki ~\]#** ll /var/lib/mysql
total 0
lrwxrwxrwx 1 root root 31 Feb  3 15:51 mysql.sock -> /opt/lampp/var/mysql/mysql.sock
**\[root@zetawiki ~\]#** php update_0.php

## 3. 같이 보기\[[편집](https://zetawiki.com/w/index.php?title=ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27&action=edit&section=9)\]

- [Another MySQL daemon already running with the same unix socket.](https://zetawiki.com/wiki/Another_MySQL_daemon_already_running_with_the_same_unix_socket.)
- [XAMPP: Call to undefined function pg connect()](https://zetawiki.com/wiki/XAMPP:_Call_to_undefined_function_pg_connect())

[분류](https://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EB%B6%84%EB%A5%98):

- [MySQL 오류](https://zetawiki.com/wiki/%EB%B6%84%EB%A5%98:MySQL_%EC%98%A4%EB%A5%98)

- [XAMPP](https://zetawiki.com/wiki/%EB%B6%84%EB%A5%98:XAMPP)

[![[1 2.png|16x16]]](https://zetawiki.com/wiki/User:Jmnote)[![[2 3.png|16x16]]](https://zetawiki.com/wiki/User:Jmnote%20bot) [Jmnote bot](https://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EA%B8%B0%EC%97%AC/Jmnote%20bot) [2015-02-05](https://zetawiki.com/w/index.php?action=history&title=ERROR%202002%20(HY000):%20Can%27t%20connect%20to%20local%20MySQL%20server%20through%20socket%20%27/var/lib/mysql/mysql.sock%27)

문서 댓글 (1)

[![[0 1.png|32x32]]](https://zetawiki.com/wiki/User:%EC%B4%88%EB%B3%B4%EA%B0%9C%EB%B0%9C%EC%9E%90)
[초보개발자](https://zetawiki.com/wiki/User:%EC%B4%88%EB%B3%B4%EA%B0%9C%EB%B0%9C%EC%9E%90) 2015-04-06
리눅스초보인데 정말많은걸 보고 배우고 갑니다 좋은자료 감사합니다

[로그인하시면 댓글을 쓸 수 있습니다.](https://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EB%A1%9C%EA%B7%B8%EC%9D%B8)

- 분류 댓글:

- [MySQL_오류 (2)](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#)
- [XAMPP (1)](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27#)
	- [ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'](https://zetawiki.com/wiki/ERROR_2002_(HY000):_Can't_connect_to_local_MySQL_server_through_socket_'/var/lib/mysql/mysql.sock') 리눅스초보인데 정말많은걸 보고 배우고 갑니다 좋은자료 감사합니다 ― ![[0 1.png|16x16]] 초보개발자
	- [ERROR 2003 (HY000): Can't connect to MySQL server on](https://zetawiki.com/wiki/ERROR_2003_(HY000):_Can't_connect_to_MySQL_server_on) 이거보고 해결했네요 감사합니다! ― ![[173.png|16x16]] 민기
