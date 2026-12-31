---
source: http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98
---
# CentOS MySQL 설치

[편집하기 ✏](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit) [기록 ](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=history) [역링크 ](http://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EA%B0%80%EB%A6%AC%ED%82%A4%EB%8A%94%EB%AC%B8%EC%84%9C/CentOS_MySQL_%EC%84%A4%EC%B9%98)

 ![[24px-Disambig_grey.svg.png|24x18]] 다른 뜻에 대해서는 [CentOS MySQL 클라이언트 설치](http://zetawiki.com/wiki/CentOS_MySQL_%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8_%EC%84%A4%EC%B9%98) 문서를 참조하십시오.

 ![[24px-Disambig_grey.svg.png|24x18]] 다른 뜻에 대해서는 [우분투 MySQL 서버 설치](http://zetawiki.com/wiki/%EC%9A%B0%EB%B6%84%ED%88%AC_MySQL_%EC%84%9C%EB%B2%84_%EC%84%A4%EC%B9%98) 문서를 참조하십시오.

|     |     |
| :---: | --- |
| ![[32px-Yes_check.svg.png\|32x32]] | **CentOS 6.3 + MySQL 5.1.69**에서 테스트하였습니다. |

CentOS MySQL 설치
CentOS MySQL 서버 설치

## 목차

- [1. 사전 확인](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.EC.82.AC.EC.A0.84_.ED.99.95.EC.9D.B8)

- [2. yum으로 설치](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#yum.EC.9C.BC.EB.A1.9C_.EC.84.A4.EC.B9.98)
- [3. 서비스 시작](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.EC.84.9C.EB.B9.84.EC.8A.A4_.EC.8B.9C.EC.9E.91)
- [4. 패스워드 지정](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.ED.8C.A8.EC.8A.A4.EC.9B.8C.EB.93.9C_.EC.A7.80.EC.A0.95)
- [5. 로컬 접속 확인](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.EB.A1.9C.EC.BB.AC_.EC.A0.91.EC.86.8D_.ED.99.95.EC.9D.B8)
- [6. 부팅시 자동시작 설정](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.EB.B6.80.ED.8C.85.EC.8B.9C_.EC.9E.90.EB.8F.99.EC.8B.9C.EC.9E.91_.EC.84.A4.EC.A0.95)
- [7. 같이 보기](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.EA.B0.99.EC.9D.B4_.EB.B3.B4.EA.B8.B0)
- [8. 주석](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#.EC.A3.BC.EC.84.9D)

## 1. 사전 확인\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=1)\]

**\[root@zetawiki ~\]#** rpm -qa | grep ^mysql-server

→ MySQL 서버가 설치되지 않았다.....

## 2. yum으로 설치\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=2)\]

**\[root@zetawiki ~\]#** yum install mysql-server
... (생략)
\===========================================================================================
 Package                  Arch             Version                    Repository      Size
\===========================================================================================
Installing:
 mysql-server             x86_64           5.1.73-8.el6_8             base           8.6 M
Installing for dependencies:
 mysql                    x86_64           5.1.73-8.el6_8             base           895 k
 perl-DBD-MySQL           x86_64           4.013-3.el6                base           134 k
 perl-DBI                 x86_64           1.609-4.el6                base           705 k
Updating for dependencies:
 mysql-libs               x86_64           5.1.73-8.el6_8             base           1.2 M

Transaction Summary
\===========================================================================================
Install       4 Package(s)
Upgrade       1 Package(s)

Total download size: 12 M
Is this ok \[y/N\]: y

... (생략)
Installed:
  mysql-server.x86_64 0:5.1.73-8.el6_8                                                     

Dependency Installed:
  mysql.x86_64 0:5.1.73-8.el6_8             perl-DBD-MySQL.x86_64 0:4.013-3.el6            
  perl-DBI.x86_64 0:1.609-4.el6            

Dependency Updated:
  mysql-libs.x86_64 0:5.1.73-8.el6_8                                                       

Complete!

## 3. 서비스 시작\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=3)\]

**\[root@zetawiki ~\]#** service mysqld start
Initializing MySQL database:  Installing MySQL system tables...
OK
Filling help tables...
OK

To start mysqld at boot time you have to copy
support-files/mysql.server to the right place for your system

PLEASE REMEMBER TO SET A PASSWORD FOR THE MySQL root USER !
To do so, start the server, then issue the following commands:

/usr/bin/mysqladmin -u root password 'new-password'
/usr/bin/mysqladmin -u root -h jmnote password 'new-password'

Alternatively you can run:
/usr/bin/mysql_secure_installation

which will also give you the option of removing the test
databases and anonymous user created by default.  This is
strongly recommended for production servers.

See the manual for more instructions.

You can start the MySQL daemon with:
cd /usr ; /usr/bin/mysqld_safe &

You can test the MySQL daemon with mysql-test-run.pl
cd /usr/mysql-test ; perl mysql-test-run.pl

Please report any problems with the /usr/bin/mysqlbug script!

                                                           \[  OK  \]
Starting mysqld:                                           \[  OK  \]

## 4. 패스워드 지정\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=4)\]

- MySQL의 root계정[1](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#cite_note-1) 패스워드를 P@ssw0rd로 지정하는 예시

**\[root@zetawiki ~\]#**/usr/bin/mysql_secure_installation

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MySQL
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MySQL to secure it, we'll need the current
password for the root user.  If you've just installed MySQL, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none): 
OK, successfully used password, moving on...

Setting the root password ensures that nobody can log into the MySQL
root user without the proper authorisation.

Set root password? \[Y/n\]

New password: P@ssw0rd
Re-enter new password: P@ssw0rd
Password updated successfully!
Reloading privilege tables..
 ... Success!

By default, a MySQL installation has an anonymous user, allowing anyone
to log into MySQL without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? \[Y/n\]

 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? \[Y/n\]

 ... Success!

By default, MySQL comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? \[Y/n\]

 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? \[Y/n\]

 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MySQL
installation should now be secure.

Thanks for using MySQL!

## 5. 로컬 접속 확인\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=5)\]

**\[root@zetawiki ~\]#** mysql -uroot -p
Enter password: P@ssw0rd

Welcome to the MySQL monitor.  Commands end with ; or \\g.
Your MySQL connection id is 4
Server version: 5.1.71 Source distribution

Copyright (c) 2000, 2013, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\\h' for help. Type '\\c' to clear the current input statement.

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
+--------------------+
2 rows in set (0.00 sec)

mysql> exit
Bye

## 6. 부팅시 자동시작 설정\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=6)\]

**\[root@zetawiki ~\]#** chkconfig --list mysqld
mysqld         	0:off	1:off	2:off	3:off	4:off	5:off	6:off
**\[root@zetawiki ~\]#** chkconfig mysqld on
**\[root@zetawiki ~\]#** chkconfig --list mysqld 
mysqld         	0:off	1:off	2:on	3:on	4:on	5:on	6:off

## 7. 같이 보기\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=7)\]

- [우분투 MySQL 설치](http://zetawiki.com/wiki/%EC%9A%B0%EB%B6%84%ED%88%AC_MySQL_%EC%84%A4%EC%B9%98)
- [윈도우 MySQL 설치](http://zetawiki.com/wiki/%EC%9C%88%EB%8F%84%EC%9A%B0_MySQL_%EC%84%A4%EC%B9%98)
- [CentOS MySQL 클라이언트 설치](http://zetawiki.com/wiki/CentOS_MySQL_%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8_%EC%84%A4%EC%B9%98)
- [리눅스 MySQL 최신버전 설치](http://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_MySQL_%EC%B5%9C%EC%8B%A0%EB%B2%84%EC%A0%84_%EC%84%A4%EC%B9%98)
- [리눅스 phpMyAdmin 설치](http://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_phpMyAdmin_%EC%84%A4%EC%B9%98)
- [CentOS 5에 MySQL 5.5 설치 (yum)](http://zetawiki.com/wiki/CentOS_5%EC%97%90_MySQL_5.5_%EC%84%A4%EC%B9%98_(yum))
- [리눅스 APM 설치](http://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_APM_%EC%84%A4%EC%B9%98)
- [Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'](http://zetawiki.com/wiki/Can%27t_connect_to_local_MySQL_server_through_socket_%27/var/lib/mysql/mysql.sock%27)
- [리눅스 서비스 자동시작](http://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_%EC%84%9C%EB%B9%84%EC%8A%A4_%EC%9E%90%EB%8F%99%EC%8B%9C%EC%9E%91)
- [/var/log/mysqld.log](http://zetawiki.com/wiki//var/log/mysqld.log)
- [리눅스 MariaDB 설치](http://zetawiki.com/wiki/%EB%A6%AC%EB%88%85%EC%8A%A4_MariaDB_%EC%84%A4%EC%B9%98)

## 8. 주석\[[편집](http://zetawiki.com/w/index.php?title=CentOS_MySQL_%EC%84%A4%EC%B9%98&action=edit&section=8)\]

1. counters(item, ".") ". "[이동 ↑](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#cite_ref-1) OS계정이 아니라 DB계정임

[분류](http://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EB%B6%84%EB%A5%98):

- [MySQL](http://zetawiki.com/wiki/%EB%B6%84%EB%A5%98:MySQL)

- [Yum 설치](http://zetawiki.com/wiki/%EB%B6%84%EB%A5%98:Yum_%EC%84%A4%EC%B9%98)

[![[1.png|16x16]]](http://zetawiki.com/wiki/User:Jmnote)[![[2.png|16x16]]](http://zetawiki.com/wiki/User:Jmnote%20bot) [Jmnote bot](http://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EA%B8%B0%EC%97%AC/Jmnote%20bot) [2015-02-05](http://zetawiki.com/w/index.php?action=history&title=CentOS%20MySQL%20%EC%84%A4%EC%B9%98)

문서 댓글 (1)

[![[0.png|32x32]]](http://zetawiki.com/wiki/User:Guest)
[Guest](http://zetawiki.com/wiki/User:Guest) 2015-09-01
RHEL5.x 버전에서 MySQL-5.5.45 버전 설치시, /usr/bin/mysql_install_db --user=mysql --datadir=/usr/local/mysql/data 와 같이 설정해 주지 않으면 정상 동작하지 않는 경우가 있었습니다. 확인 바랍니다.

[로그인하시면 댓글을 쓸 수 있습니다.](http://zetawiki.com/wiki/%ED%8A%B9%EC%88%98:%EB%A1%9C%EA%B7%B8%EC%9D%B8)

- 분류 댓글:

- [Yum_설치 (8)](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#)
- [MySQL (2)](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98#)
	- [CentOS MySQL 설치](http://zetawiki.com/wiki/CentOS_MySQL_%EC%84%A4%EC%B9%98) RHEL5.x 버전에서 MySQL-5.5.45 버전 설치시, /usr/bin/mysql_install_db --user=mysql --datadir=/usr/local/mysql/data 와 같이 설정해 주지 않으면 정상 동작하지 않는 경우가 있었습니다. 확인 바랍니다. ― ![[0.png|16x16]] Guest
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) 위에 서술되어 있는대로 설치하였는데 [서버주소/phpMyAdmin](http://xn--hk3b17fwjz7w/phpMyAdmin) 이 브라우저에서 페이지를 표시할 수 없다는 메세지가 나오네요...ㅠㅠ 새로운 서버에 centos 6.7을 설치하였고 MySql도 설치 하였습니다. 또한 워드프레스도 지침대로 설치하였는데 위와 같은 결과가 **…** ― ![[143.png|16x16]] Shinch25
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) 로컬에서만 접속되는 보안설정이 있네요. '(Optional) 외부접속 허용 및 확인' 문단을 추가했습니다. 참고하세요. ― ![[1.png|16x16]] Jmnote
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) 감사합니다. 브라우저문제는 해결이 되었는데 "설정파일 생성 및 확인" 과 같이 [서버주소/phpMyAdmin](http://xn--hk3b17fwjz7w/phpMyAdmin) /setup 을 실행하여 변경없이 화면 그대로 저장을 하였습니다. 브라우저에서 phpMyAdmin/index.php 를 샐행하여 사용자명은 root로 하고 패스워드는 **…** ― ![[143.png|16x16]] Shinch25
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) config.inc.php 파일은 별 문제가 없는 것 같습니다. 마지막 문단에 추가했듯이 [zetawiki.com/wiki/MySQL_ERROR_1045_접근_거부](http://zetawiki.com/wiki/MySQL_ERROR_1045_%EC%A0%91%EA%B7%BC_%EA%B1%B0%EB%B6%80) 문서를 참고하시면 될 것 같네요. ― ![[1.png|16x16]] Jmnote
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) 감사합니다. 모두 해결되어 phpadmin 작동이 정상으로 되었습니다. 실무 안해본지 20년이 되어가다보니 명령어도 많이 잊어 버렸고...ㅠㅠ 암튼 감사드리며 워드프레스 공부하며 모르는 것 염치 없지만 또 물어 보겠습니다. ― ![[143.png|16x16]] Shinch25
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) 아파치 웹서버와 tomcat를 연동 한 상태에서 위와 같이하면 phpmyadmin을 사용할수 있나요???? ― ![[337.png|16x16]] Tndyd5390
	- [CentOS phpMyAdmin 설치 (yum)](http://zetawiki.com/wiki/CentOS_phpMyAdmin_%EC%84%A4%EC%B9%98_(yum)) 기존 아파치 설정을 알 수 없어서 자세한 것을 말씀드리기는 어렵고요. 아파치 설정에 80포트 외의 포트번호를 지정하여 VirtualHost를 추가하고 phpmyadmin 디렉토리를 기입하여 사용하면 될 것 같네요. ― ![[1.png|16x16]] Jmnote
