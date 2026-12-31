---
source: http://blog.iotinfra.net/?p=1224
---
# MySQL my.ini, my.cnf 위치

__[mirinae.maru](http://blog.iotinfra.net/?author=1)__[2016/02/24](http://blog.iotinfra.net/?p=1224) __ [0 Comments](http://blog.iotinfra.net/?p=1224#respond)

■ mysql이나 mariadb를 기본 설치되어 있는데 다시 설치하거나, 다른 버전으로 다시 설치하거나, 하나의 서버에 mysql과 mariadb를 동시에 설치하거나 할 때 어느 설정파일(my.ini, my.cnf)을 가지고 mysql, mariadb가 시작되었는지 확인하는 방법이다. 아래의 명령어를 실행하면 출력되는 메세지는 정해진 위치에서 먼저 발견되는 설정파일을 가지고 mysql, mariadb가 시작된다.
 

■ 윈도우 계열일 경우
MYSQL_HOME\\bin>**mysqld –help –verbose** 또는 **mysqladmin –help**

[![[unknown_filename 44.png|748]]](http://blog.iotinfra.net/wp-content/uploads/2016/02/mysql-%EC%84%A4%EC%A0%95%ED%8C%8C%EC%9D%BC-%EC%9C%84%EC%B9%98-00.png) [![[unknown_filename 45.png|748]]](http://blog.iotinfra.net/wp-content/uploads/2016/02/mysql-%EC%84%A4%EC%A0%95%ED%8C%8C%EC%9D%BC-%EC%9C%84%EC%B9%98-01.png)

■ 리눅스 계열일 경우

\[hostname\]$ **mysqld –verbose –help | grep -A 1 ‘Default options’** 또는 **mysqladmin –help**

[![[unknown_filename 43.png|793]]](http://blog.iotinfra.net/wp-content/uploads/2016/02/mysql-%EC%84%A4%EC%A0%95%ED%8C%8C%EC%9D%BC-%EC%9C%84%EC%B9%98-02.png)

- [mysql 일반사용자 비밀번호 변경](http://blog.iotinfra.net/?p=828) 2016년 10월 25일

- [콘솔에서 mysql 서버 접속방법](http://blog.iotinfra.net/?p=1835) 2016년 10월 25일
- [MySQL Index](http://blog.iotinfra.net/?p=1769) 2016년 5월 25일
- [MySQL DDL](http://blog.iotinfra.net/?p=1581) 2016년 3월 14일
- [MySQL Data Type – DATE와 DATETIME](http://blog.iotinfra.net/?p=1577) 2016년 3월 14일
- [MySQL 수학함수](http://blog.iotinfra.net/?p=313) 2016년 3월 9일
- [MySQL 백업 및 복구](http://blog.iotinfra.net/?p=1429) 2016년 3월 7일
- [MySQL my.ini, my.cnf 위치](http://blog.iotinfra.net/?p=1224) 2016년 2월 24일
- [MySQL root 비밀번호 변경](http://blog.iotinfra.net/?p=1196) 2016년 2월 23일
- [MySQL 원격 접속 사용자 추가](http://blog.iotinfra.net/?p=1189) 2016년 2월 22일
- [MySQL 에러 메세지](http://blog.iotinfra.net/?p=1187) 2016년 2월 22일
- [MySQL 명령어 모음](http://blog.iotinfra.net/?p=1176) 2016년 2월 22일
- [MySQL 테이블 생성 예제](http://blog.iotinfra.net/?p=929) 2015년 8월 2일
- [MySQL DB생성, 사용자 추가](http://blog.iotinfra.net/?p=924) 2015년 8월 2일
- [mysql yum install](http://blog.iotinfra.net/?p=920) 2015년 8월 2일
- [mysql 환경변수(mysql variables)](http://blog.iotinfra.net/?p=860) 2015년 7월 16일
- [mysql backup script(mysql 백업 스크립트)](http://blog.iotinfra.net/?p=847) 2015년 7월 13일
- [MySQL Workbench 단축키(shortcuts)](http://blog.iotinfra.net/?p=841) 2015년 7월 10일
- [mysql 비밀번호 설정](http://blog.iotinfra.net/?p=342) 2014년 10월 13일
.
__ [MariaDB](http://blog.iotinfra.net/?cat=54), [MySQL](http://blog.iotinfra.net/?cat=3) __ [my.cnf 위치](http://blog.iotinfra.net/?tag=my-cnf-%ec%9c%84%ec%b9%98), [my.ini location](http://blog.iotinfra.net/?tag=my-ini-location) __ [Bookmark](http://blog.iotinfra.net/?p=1224)
.

[__ Previous Article MySQL root 비밀번호 변경](http://blog.iotinfra.net/?p=1196)
[Next Article __ VMware Clone](http://blog.iotinfra.net/?p=1250)
.

### 댓글 남기기

이메일은 공개되지 않습니다. 필수 입력창은 \* 로 표시되어 있습니다.

댓글 알림 이메일 받기

새 글 알림 이메일 받기
