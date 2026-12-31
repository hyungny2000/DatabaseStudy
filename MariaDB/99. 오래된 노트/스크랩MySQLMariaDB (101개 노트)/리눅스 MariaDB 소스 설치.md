---
source: https://jjunpa.tistory.com/19
---
## 리눅스 MariaDB 소스 설치 본문

**[프로그램/리눅스](https://jjunpa.tistory.com/category/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8/%EB%A6%AC%EB%88%85%EC%8A%A4)**

### 리눅스 MariaDB 소스 설치

쭌파 2017.08.17 16:29

\# 설치 버전 : 10.2.7

1\. MariaDB 다운로드

  1) 다운로드 경로 : https://mariadb.org/

  2) 다운로드 순서 - 아래의 이미지 순으로 진행

![[9926CC33599522DA24.jpeg|849]]

Download 버튼을 클릭한다.

![[99F2A5335995233409.jpeg|849]]

여기서도 마찬가지로 Download 버튼을 클릭한다.

![[99E91A335995238011.jpeg|849]]

원하는 버전을 선택 후 Download 버튼을 클릭한다.

![[999C7533599526AD30.jpeg|604]]

설치할 OS 버전에 맞는 버전을 다운받는다. 필자는 Source 설치를 진행하므로 맨위의 tar.gz 버전을 선택 하였다.

2\. MariaDB 설치

 - 설치 전 **==yum -y install ncurses-devel==** 실행

|     |     |     |
| --- | --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16 | cd /usr/local/server<br>tar zxvf mariadb-10.2.7.tar.gz<br>cd mariadb-10.2.7<br>useradd mysql<br>mkdir /usr/local/server/mysql<br>mkdir /home/mysql/data<br>cmake -DCMAKE_INSTALL_PREFIX=/usr/local/server/mysql -DDEFAULT_CHARSET=utf8 -DDEFAULT_COLLATION=utf8_general_ci -DWITH_EXTRA_CHARSETS=all -DMYSQL_DATADIR=/home/mysql/data -DENABLED_LOCAL_INFILE=1 -DWITH_INNOBASE_STORAGE_ENGINE=1<br>make<br>make install<br><br>\-- 설치완료 후 --<br>cd /usr/local/server/mysql<br>chown -R mysql. /usr/local/server/mysql<br>./scripts/mysql_install_db --user=mysql --datadir=/home/mysql/data<br>cp support-files/my-default.cnf /etc/my.cnf<br>cp support-files/mysql.server /etc/init.d/mysqld<br><br>[Colored by Color Scripter](http://colorscripter.com/info#e) | [cs](http://colorscripter.com/info#e) |

3\. 서비스 시작 및 부팅 시 자동시작 설정

|     |     |     |
| --- | --- | --- |
| 1<br>2<br>3 | service mysqld start<br>chkconfig --add mysqld<br>chkconfig --level 35 mysqld on | [cs](http://colorscripter.com/info#e) |

4\. Mysqladmin 을 이용하여 root 비밀번호 변경

|     |     |     |
| --- | --- | --- |
| 1<br>2 | cd /usr/local/server/mysql/bin<br>mysqladmin -uroot password '비밀번호' | [cs](http://colorscripter.com/info#e) |

5\. Mysql 환경변수 추가

|     |     |     |
| --- | --- | --- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8 | vi /etc/profile<br><br>\============= profile 설정 추가 =============<br>export MYSQL_HOME=/usr/local/server/mysql<br>export PATH=$PATH:.........$MYSQL_HOME/bin<br>\===========================================<br><br>source /etc/profile | [cs](http://colorscripter.com/info#e) |

공감
sns신고
[저작자표시](http://creativecommons.org/licenses/by/4.0/deed.ko)

#### '[프로그램](https://jjunpa.tistory.com/category/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8) > [리눅스](https://jjunpa.tistory.com/category/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8/%EB%A6%AC%EB%88%85%EC%8A%A4)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [리눅스 php 설치](https://jjunpa.tistory.com/20?category=713153)  (2) | 2017.08.17 |
| [리눅스 MariaDB 소스 설치](https://jjunpa.tistory.com/19?category=713153)  (0) | 2017.08.17 |
| [리눅스 Apache 2.4 설치](https://jjunpa.tistory.com/18?category=713153)  (0) | 2017.08.17 |
| [리눅스 vsftpd ip 접근제한](https://jjunpa.tistory.com/7?category=713153)  (0) | 2017.04.03 |
| [리눅스 사용자계정 생성](https://jjunpa.tistory.com/5?category=713153)  (0) | 2017.04.03 |
| [리눅스 vsftpd 설치 및 설정](https://jjunpa.tistory.com/4?category=713153)  (0) | 2017.04.03 |

Tag
[maria](https://jjunpa.tistory.com/tag/maria), [MariaDB 설치](https://jjunpa.tistory.com/tag/MariaDB%20%EC%84%A4%EC%B9%98), [source 설치](https://jjunpa.tistory.com/tag/source%20%EC%84%A4%EC%B9%98), [리눅스 MariaDB 설치](https://jjunpa.tistory.com/tag/%EB%A6%AC%EB%88%85%EC%8A%A4%20MariaDB%20%EC%84%A4%EC%B9%98), [소스설치](https://jjunpa.tistory.com/tag/%EC%86%8C%EC%8A%A4%EC%84%A4%EC%B9%98)

**공유하기 링크**

- [페이스북](https://jjunpa.tistory.com/19#none)

- [카카오스토리](https://jjunpa.tistory.com/19#none)
- [트위터](https://jjunpa.tistory.com/19#none)

**'프로그램/리눅스' Related Articles**

-  [ ![[99520A33599547281A.jpeg|185x200]]리눅스 php 설치 2017.08.17](https://jjunpa.tistory.com/20?category=713153)

-  [ ![[99623A335994FA5F09.jpeg|185x200]]리눅스 Apache 2.4 설치 2017.08.17](https://jjunpa.tistory.com/18?category=713153)
- [리눅스 vsftpd ip 접근제한 2017.04.03](https://jjunpa.tistory.com/7?category=713153)
- [리눅스 사용자계정 생성 2017.04.03](https://jjunpa.tistory.com/5?category=713153)
[more](https://jjunpa.tistory.com/category/%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8/%EB%A6%AC%EB%88%85%EC%8A%A4)
**0 Comments**

댓글쓰기 폼
이름 비밀번호
Secret
내용

[Prev](https://jjunpa.tistory.com/20) [1](https://jjunpa.tistory.com/26)  [3](https://jjunpa.tistory.com/23) [4](https://jjunpa.tistory.com/22) [5](https://jjunpa.tistory.com/21) [6](https://jjunpa.tistory.com/20)  [8](https://jjunpa.tistory.com/18) [9](https://jjunpa.tistory.com/17) [10](https://jjunpa.tistory.com/16) [11](https://jjunpa.tistory.com/15)  [25](https://jjunpa.tistory.com/1) [Next](https://jjunpa.tistory.com/18)
