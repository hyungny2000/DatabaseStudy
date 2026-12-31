---
source: http://blog.naver.com/PostView.nhn?blogId=goodday2k&logNo=221418384642&parentCategoryNo=&categoryNo=14&viewDate=&isShowPopularPosts=true&from=search
---
참고:
Running RPM Packages to Install Oracle Database
[https://docs.oracle.com/en/database/oracle/oracle-database/18/ladbi/running-rpm-packages-to-install-oracle-database.html](https://docs.oracle.com/en/database/oracle/oracle-database/18/ladbi/running-rpm-packages-to-install-oracle-database.html#GUID-BB7C11E3-D385-4A2F-9EAF-75F4F0AACF02)[#GUID-BB7C11E3-D385-4A2F-9EAF-75F4F0AACF02](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=GUID-BB7C11E3-D385-4A2F-9EAF-75F4F0AACF02)
**설치환경**
\[root@localhost ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) cat /etc/\*-release | uniq 
Oracle Linux Server release 7.3
NAME="Oracle Linux Server"
VERSION="7.3"
ID="ol"
VERSION_ID="7.3"
PRETTY_NAME="Oracle Linux Server 7.3"
ANSI_COLOR="0;31"
CPE_NAME="cpe:/o:oracle:linux:7:3:server"
HOME_URL="<https://linux.oracle.com/>"
BUG_REPORT_URL="<https://bugzilla.oracle.com/>"
ORACLE_BUGZILLA_PRODUCT="Oracle Linux 7"
ORACLE_BUGZILLA_PRODUCT_VERSION=7.3
ORACLE_SUPPORT_PRODUCT="Oracle Linux"
ORACLE_SUPPORT_PRODUCT_VERSION=7.3
Red Hat Enterprise Linux Server release 7.3 (Maipo)
Oracle Linux Server release 7.3
\[root@localhost ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=)  java -version
openjdk version "1.8.0_102"
OpenJDK Runtime Environment (build 1.8.0_102-b14)
OpenJDK 64-Bit Server VM (build 25.102-b14, mixed mode)
**HOST NAME 설정**
\--반드시 설정해 주어야 오류를 피할 수 있다.
\[root@localhost ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) hostnamectl set-hostname ora18host \--static
\[root@localhost ~\]# cat /etc/hosts
127.0.0.1     localhost.localdomain    localhost
::1                 localhost.localdomain     localhost
172.20.10.9     ora18host.rose        ora18host
\[root@localhost ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) hostname
ora18host
**관련모듈설치** 
\--오라클 설치 사전환경 세팅
\[root@localhost ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) yum install -y oracle-database-preinstall-18c
Loaded plugins: langpacks, ulninfo
ol7_UEKR4                                                | 1.2 kB     00:00
ol7_latest                                               | 1.4 kB     00:00
(1/4): ol7_UEKR4/x86_64/updateinfo                         |  83 kB   00:00
(2/4): ol7_latest/x86_64/updateinfo                        | 756 kB   00:00
(3/4): ol7_UEKR4/x86_64/primary                            | 3.5 MB   00:00
(4/4): ol7_latest/x86_64/primary                           |  11 MB   00:01
ol7_UEKR4                                                               124/124
ol7_latest                                                          11703/11703
Resolving Dependencies
\--> Running transaction check
\---> Package oracle-database-preinstall-18c.x86_64 0:1.0-1.el7 will be installed
\--> Processing Dependency: compat-libcap1 for package: oracle-database-preinstall-18c-1.0-1.el7.x86_64
\--> Processing Dependency: ksh for package: oracle-database-preinstall-18c-1.0-1.el7.x86_64
\--> Processing Dependency: libaio-devel for package: oracle-database-preinstall-18c-1.0-1.el7.x86_64
\--> Processing Dependency: compat-libstdc++-33 for package: oracle-database-preinstall-18c-1.0-1.el7.x86_64
\--> Running transaction check
\---> Package compat-libcap1.x86_64 0:1.10-7.el7 will be installed
\---> Package compat-libstdc++-33.x86_64 0:3.2.3-72.el7 will be installed
\---> Package ksh.x86_64 0:20120801-139.0.1.el7 will be installed
\---> Package libaio-devel.x86_64 0:0.3.109-13.el7 will be installed
\--> Finished Dependency Resolution
Dependencies Resolved
\=====================================================================
 Package                        Arch   Version                 Repository  Size
\=====================================================================
Installing:
 oracle-database-preinstall-18c x86_64 1.0-1.el7               ol7_latest  18 k
Installing for dependencies:
 compat-libcap1                 x86_64 1.10-7.el7              ol7_latest  17 k
 compat-libstdc++-33            x86_64 3.2.3-72.el7            ol7_latest 190 k
 ksh                            x86_64 20120801-139.0.1.el7    ol7_latest 883 k
 libaio-devel                   x86_64 0.3.109-13.el7          ol7_latest  12 k
Transaction Summary
\================================================================================
Install  1 Package (+4 Dependent packages)
Total download size: 1.1 M
Installed size: 4.0 M
Downloading packages:
(1/5): compat-libstdc++-33-3.2.3-72.el7.x86_64.rpm         | 190 kB   00:00
(2/5): compat-libcap1-1.10-7.el7.x86_64.rpm                |  17 kB   00:00
(3/5): libaio-devel-0.3.109-13.el7.x86_64.rpm              |  12 kB   00:00
(4/5): oracle-database-preinstall-18c-1.0-1.el7.x86_64.rpm |  18 kB   00:00
(5/5): ksh-20120801-139.0.1.el7.x86_64.rpm                 | 883 kB   00:00
\--------------------------------------------------------------------------------
Total                                              4.1 MB/s | 1.1 MB  00:00
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : compat-libstdc++-33-3.2.3-72.el7.x86_64                      1/5
  Installing : libaio-devel-0.3.109-13.el7.x86_64                           2/5
  Installing : compat-libcap1-1.10-7.el7.x86_64                             3/5
  Installing : ksh-20120801-139.0.1.el7.x86_64                              4/5
  Installing : oracle-database-preinstall-18c-1.0-1.el7.x86_64              5/5
  Verifying  : ksh-20120801-139.0.1.el7.x86_64                              1/5
  Verifying  : compat-libcap1-1.10-7.el7.x86_64                             2/5
  Verifying  : oracle-database-preinstall-18c-1.0-1.el7.x86_64              3/5
  Verifying  : libaio-devel-0.3.109-13.el7.x86_64                           4/5
  Verifying  : compat-libstdc++-33-3.2.3-72.el7.x86_64                      5/5
Installed:
  oracle-database-preinstall-18c.x86_64 0:1.0-1.el7
Dependency Installed:
  compat-libcap1.x86_64 0:1.10-7.el7  compat-libstdc++-33.x86_64 0:3.2.3-72.el7
  ksh.x86_64 0:20120801-139.0.1.el7   libaio-devel.x86_64 0:0.3.109-13.el7
Complete!
\--오라클 바이너리 설치 RPM 버전
\[root@localhost\]# cd /run/media/ root/ora18clin64
\[root@localhost\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) ls
oracle-database-ee-18c-1.0-1.x86_64.rpm
\[root@localhost\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) yum -y localinstall oracle-database-ee-18c-1.0-1.x86_64.rpm
Loaded plugins: langpacks, ulninfo
Examining oracle-database-ee-18c-1.0-1.x86_64.rpm: oracle-database-ee-18c-1.0-1.x86_64
Marking oracle-database-ee-18c-1.0-1.x86_64.rpm to be installed
Resolving Dependencies
\--> Running transaction check
\---> Package oracle-database-ee-18c.x86_64 0:1.0-1 will be installed
\--> Finished Dependency Resolution
Dependencies Resolved
\=====================================================================
 Package                Arch   Version                                    Repository                            Size
\=====================================================================
Installing:
 oracle-database-ee-18c x86_64 1.0-1 /oracle-database-ee-18c-1.0-1.x86_64 7.8 G
Transaction Summary
\=====================================================================
Install  1 Package
Total size: 7.8 G
Installed size: 7.8 G
Downloading packages:
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : oracle-database-ee-18c-1.0-1.x86_64                          1/1
\[INFO\] Executing post installation scripts...
\[INFO\] Oracle home installed successfully and ready to be configured.
To configure a sample Oracle Database you can execute the following service configuration script as root: /etc/init.d/oracledb_ORCLCDB-18c configure
  Verifying  : oracle-database-ee-18c-1.0-1.x86_64                          1/1
Installed:
  oracle-database-ee-18c.x86_64 0:1.0-1
Complete!
\[root@localhost ora18clin64\]#
시스템 DB생성 
\--설정파일 확인 변경 (포트 확인)
\[root@localhost\]# cat /etc/sysconfig/oracledb_ORCLCDB-18c.conf
[#This](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=This) is a configuration file to setup the Oracle Database.
#It is used when running '/etc/init.d/oracledb_ORCLCDB configure'.
[#Please](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=Please) use this file to modify the default listener port and the
[#Oracle](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=Oracle) data location.
[#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) LISTENER_PORT: Database listener
LISTENER_PORT=1521
[#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) ORACLE_DATA_LOCATION: Database oradata location
ORACLE_DATA_LOCATION=/opt/oracle/oradata
[#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) EM_EXPRESS_PORT: Oracle EM Express listener
EM_EXPRESS_PORT=5500
\-- DB환경 설정 oracledb_ORCLCDB-18c 파일 편집
export ORACLE_VERSION=18c 
export ORACLE_SID=ORCLCDB
export PDB_NAME=ORCLPDB1
export LISTENER_NAME=LISTENER
export CREATE_AS_CDB=true
\[root@localhost ora18clin64\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) /etc/init.d/oracledb_ORCLCDB-18c configure
Configuring Oracle Database ORCLCDB.
DB 작업 준비
8% 완료
데이터베이스 파일 복사 중
31% 완료
Oracle 인스턴스 생성 및 시작 중
32% 완료
36% 완료
40% 완료
43% 완료
46% 완료
데이터베이스 생성 완료 중
51% 완료
54% 완료
플러그인할 수 있는 데이터베이스 생성 중
58% 완료
77% 완료
사후 구성 작업 실행 중
100% 완료
데이터베이스 생성이 완료되었습니다. 자세한 내용은 다음의 로그 파일에서 확인하십시오.
 /opt/oracle/cfgtoollogs/dbca/ORCLCDB
데이터베이스 정보:
전역 데이터베이스 이름:ORCLCDB
SID(시스템 식별자):ORCLCDB
자세한 내용은 로그 파일 "/opt/oracle/cfgtoollogs/dbca/ORCLCDB/ORCLCDB.log"을(를) 참조하십시오.
Database configuration completed successfully. 
The passwords were auto generated, you must change them by connecting to the database using 'sqlplus / as sysdba' as the oracle user.
\[root@localhost ora18clin64\]#
**oracle 유저 활성화**
\--패스워드설정
\[root@ora18host ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) passwd oracle
oracle 사용자의 비밀 번호 변경 중
새  암호:
새  암호 재입력:
passwd: 모든 인증 토큰이 성공적으로 업데이트 되었습니다.
\--디렉토리 권한부여
\[root@ora18host ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) chown -R oracle /opt/oracle
\[root@ora18host ~\]# chmod -R 775 /opt/oracle
\[root@ora18host ~\]#
\-- 프로파일 변경
# /home/oracle/.bash_profile
export TMP=/tmp
export TMPDIR=$TMP
export TEMPLATE_NAME=General_Purpose.dbc
export ORACLE_HOSTNAME=ora18c
export ORACLE_OWNER=oracle
export ORACLE_SID=ORCLCDB
export PDB_NAME=ORCLPDB1
export LISTENER_NAME=LISTENER
export LSNR=$ORACLE_HOME/bin/lsnrctl
export SQLPLUS=$ORACLE_HOME/bin/sqlplus
export DBCA=$ORACLE_HOME/bin/dbca
export ORACLE_BASE=/opt/oracle
export DB_HOME=/opt/oracle/product/18c
export ORACLE_HOME=/opt/oracle/product/18c/dbhome_1
export ORACLE_HOME_LISTNER=$ORACLE_HOME/bin/lsnrctl
export NLS_LANG=KOREAN_KOREA.AL32UTF8
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib
export CLASSPATH=$ORACLE_HOME/JRE:$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib
export BASE_PATH=/usr/sbin:$PATH
export PATH=$ORACLE_HOME/bin:$BASE_PATH
**클라이언트 TNS 세팅**
\# C:\\oracle\\product\\11.2.0\\client\\network\\admin\\tnsnames.ora
O18CDB =
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 172.20.10.9)(PORT = 1521))
    )
    (CONNECT_DATA =
      (SERVICE_NAME = ORCLCDB)
      (SERVER = DEDICATED)
    )
  )
  
O18PDB1 =
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 172.20.10.9)(PORT = 1521))
    )
    (CONNECT_DATA =
      (SERVICE_NAME = orclpdb1)
      (SERVER = DEDICATED)
    )
  )
  
\--방화벽 오픈 후 tnsping  확인
\[root@ora18host ~\]# firewall-cmd --permanent --zone=public --add-port=1521/tcp
success
\[root@ora18host ~\]# firewall-cmd --permanent --zone=public --add-port=5500/tcp
success
\[root@ora18host ~\][#](http://blog.naver.com/PostListByTagName.nhn?blogId=goodday2k&encodedTagName=) firewall-cmd --reload
success
\--ORA-28048   클라이언트 버전 오류 (다음 추가)
$ORACLE_HOME/network/admin/sqlnet.ora
SQLNET.ALLOWED_LOGON_VERSION_SERVER=10
SQLNET.ALLOWED_LOGON_VERSION_CLIENT=10
\--리스너 재시작
\[oracle@ora18host ~\]$lsnrctl stop 
\[oracle@ora18host ~\]$lsnrctl start
\[oracle@ora18host ~\]$ echo $ORACLE_HOME
/opt/oracle/product/18c/dbhome_1
\[oracle@ora18host ~\]$ sqlplus / as sysdba
SQL\*Plus: Release 18.0.0.0.0 - Production on 목 12월 13 12:56:02 2018
Version 18.3.0.0.0
Copyright (c) 1982, 2018, Oracle.  All rights reserved.
다음에 접속됨:
Oracle Database 18c Enterprise Edition Release 18.0.0.0.0 - Production
Version 18.3.0.0.0
\-- CDB, PDB 확인
SQL> set line 150 pages 5000
SQL> col name for a30
SQL> select con_id, dbid, name, open_mode from v$Containers Order by 1;
    CON_ID       DBID NAME                           OPEN_MODE
\---------- ---------- ------------------------------ ----------
         1 2765829417 CDB$ROOT                       READ WRITE
         2 3646104253 PDB$SEED                       READ ONLY
         3 4139496448 ORCLPDB1                       READ WRITE
SQL>
관리자 계정 활성화
SQL> ALTER USER system IDENTIFIED BY newpass;
사용자가 변경되었습니다.
SQL> ALTER USER system ACCOUNT UNLOCK;
사용자가 변경되었습니다.
SQL> exit
Oracle Database 18c Enterprise Edition Release 18.0.0.0.0 - Production
Version 18.3.0.0.0에서 분리되었습니다.
\[oracle@ora18host ~\]$
