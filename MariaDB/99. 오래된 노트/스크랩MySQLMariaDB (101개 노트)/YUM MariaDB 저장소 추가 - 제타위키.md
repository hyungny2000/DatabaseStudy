---
source: https://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80
---
Yum MariaDB 저장소 추가
MariaDB.repo 설정
/etc/yum.repos.d/MariaDB.repo

## 목차

- [1. 확인](http://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80#.ED.99.95.EC.9D.B8)

- [2. 저장소 추가](http://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80#.EC.A0.80.EC.9E.A5.EC.86.8C_.EC.B6.94.EA.B0.80)
- [3. 확인 2](http://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80#.ED.99.95.EC.9D.B8_2)
- [4. (제거)](http://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80#.28.EC.A0.9C.EA.B1.B0.29)
- [5. 같이 보기](http://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80#.EA.B0.99.EC.9D.B4_.EB.B3.B4.EA.B8.B0)
- [6. 참고](http://zetawiki.com/wiki/YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80#.EC.B0.B8.EA.B3.A0)

## 1. 확인\[[편집](http://zetawiki.com/w/index.php?title=YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80&action=edit&section=1)\]

**\[root@zetawiki ~\]#** yum repolist
repo id                                   repo name                                             status
base                                      CentOS-5 - Base                                       3,662
extras                                    CentOS-5 - Extras                                       265
updates                                   CentOS-5 - Updates                                       98
repolist: 4,025

## 2. 저장소 추가\[[편집](http://zetawiki.com/w/index.php?title=YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80&action=edit&section=2)\]

**\[root@zetawiki ~\]#** vi /etc/yum.repos.d/MariaDB.repo

**\[mariadb\]**
name \= MariaDB
baseurl \= http://yum.mariadb.org/10.1/centos6-amd64
gpgkey\=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck\=1

→ 위의 baseurl는 CentOS6 64비트 기준임
→ <http://yum.mariadb.org/> 참고하여 수정
→ ( CentOS, Fedora, RHEL 따로 있음 )

**\[root@zetawiki ~\]#** cat /etc/yum.repos.d/MariaDB.repo
\[mariadb\]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos6-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1

## 3. 확인 2\[[편집](http://zetawiki.com/w/index.php?title=YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80&action=edit&section=3)\]

**\[root@zetawiki ~\]#** yum repolist
... (생략)
repo id                repo name                                                     status
base                   CentOS-6 - Base                                                6,696
epel                   Extra Packages for Enterprise Linux 6 - x86_64                12,264
extras                 CentOS-6 - Extras                                                 62
mariadb                MariaDB                                                           17
updates                CentOS-6 - Updates                                               540
repolist: 19,579

→ MariaDB 저장소가 추가되었다.

## 4. (제거)\[[편집](http://zetawiki.com/w/index.php?title=YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80&action=edit&section=4)\]

필요시 MariaDB.repo 파일만 지우면 저장소가 제거된다.

rm -f /etc/yum.repos.d/MariaDB.repo

## 5. 같이 보기\[[편집](http://zetawiki.com/w/index.php?title=YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80&action=edit&section=5)\]

- [MariaDB 설치](http://zetawiki.com/wiki/MariaDB_%EC%84%A4%EC%B9%98)

- [YUM MySQL커뮤니티 저장소 추가](http://zetawiki.com/wiki/YUM_MySQL%EC%BB%A4%EB%AE%A4%EB%8B%88%ED%8B%B0_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80)

## 6. 참고\[[편집](http://zetawiki.com/w/index.php?title=YUM_MariaDB_%EC%A0%80%EC%9E%A5%EC%86%8C_%EC%B6%94%EA%B0%80&action=edit&section=6)\]

- <https://mariadb.com/kb/en/installing-mariadb-with-yum/>
