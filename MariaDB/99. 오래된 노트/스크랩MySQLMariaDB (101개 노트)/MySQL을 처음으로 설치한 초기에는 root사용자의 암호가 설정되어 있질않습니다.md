---
source: https://www.linux.co.kr/database/mysql/root-passwd-change.htm
---
MySQL을 처음으로 설치한 초기에는 root사용자의 암호가 설정되어 있질않습니다.

따라서, MySQL을 설치한 후에 바로 MySQL root사용자의 암호를 설정해주어야 합니다.

변경한 이후에도 가끔씩(혹은 정기적으로) MySQL의 root사용자 암호를 변경해 주는 것이 보안을 위해서 좋습니다.

MySQL의 root사용자 암호를 변경하는 방법에는 다음과 같은 방법이 있습니다.

**방법1. mysqladmin이라는 명령어 사용**

/usr/local/mysql/bin에 보면 mysql데이터베이스를 관리할 수 있는 몇가지 유용한 명령어들이 있습니다.

이중 mysqladmin이라는 명령어는 mysql을 시작, 종료, 재시작등을 할 수 있는 아주 중요한 명령어입니다.

이 명령어를 이용하여 root사용자의 암호를 변경할 수 있습니다.

![[root-passwd-change-01.gif|628x143]]

**방법2, mysql의 set이란 명령어로 root암호를 변경**

![[root-passwd-change-02.gif|628x311]]

**방법3. mysql 데이터베이스로 접속하여 update문을 사용하는 방법**

mysql데이터베이스에는 user, db, host등 몇 개의 데이터베이스를 가지고 있습니다.

이들 데이터베이스는 mysql이라는 전체 데이터베이스의 사용자, DB, 권한등을 관리하기위해 꼭 필요한 것들로서 이중 user라는 테이블에서 root사용자의 암호를 변경하면 됩니다.

![[root-passwd-change-03.gif|628x372]]
