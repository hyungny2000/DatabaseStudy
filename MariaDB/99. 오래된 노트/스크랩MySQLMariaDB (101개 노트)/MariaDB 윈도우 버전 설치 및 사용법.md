---
source: http://pyonji.tistory.com/11
---
[![[2109514C556D3FE431E43C.png|248]]](https://mariadb.org/en/)

  MariaDB 윈도우 버전 설치 및 사용법에 대해서 알아보겠습니다.

\- MariaDB 는 MySQL 의 오픈 소스를 기반으로 만들어진 DBMS (Database Management System) 로 

  기본 구조와 사용 방법이 MySQL 과 동일합니다.

\- MariaDB 는 [GPLv2](http://terms.naver.com/entry.nhn?docId=2038633&cid=42386&categoryId=42386) 라이선스를 따르기 때문에 라이선스 정책에서 상당히 자유롭습니다. 

\- MariaDB 다운로드 URL : [https://downloads.mariadb.org](https://downloads.mariadb.org/)

![[210DE034556BFEF02E2C34.png|1000]]

![[2308B234556BFEF235F1D0.png|1000]]

설치하고자 하는 환경에 맞게 MariaDB 를 다운 받습니다.

아래와 같이 설치를 진행합니다.

![[2235A74C556C01471CAC16.png|496]]

![[253FB94C556C01491721CE.png|498]]

![[2232CA4C556C014B1D1475.png|495]]

![[273ED74C556C014D16006D.png|495]]

![[2273663E556D611B0700D3.png|496]]

root 계정 비밀번호를 입력합니다.

![[261FD34C556C0150272FAB.png|497]]

저 같은 경우에는 MySQL 이 설치되어 있어서 3306 포트를 사용 중입니다.

그래서 3307 포트를 사용합니다.

![[2713BA4C556C01512E2F51.png|496]]

![[24717F4A556C015202D407.png|494]]

Install 버튼을 선택하면 설치가 진행됩니다.

![[24788D3D556C03B90E7386.png|497]]

설치가 완료되었습니다.

**\- MySQL Client Console 로 접속해보기**

윈도우 '시작 > MariaDB 10.0 (x64) > MySQL Client (MariaDB 10.0 (x64))' 선택

![[22180046556C049F1B2E3F.png|673]]

설치할 때 생성한 root 계정의 비밀번호를 입력하면 MariaDB 에 접속되는 것을 확인 할 수 있습니다.

Console 로 접근해서 사용하는 것은 아무래도 UI Tool 을 이용해서 사용하는 것 보다는 불편하죠. 

그래서 FreeWare  인 Toad for MySQL 로 접속을 해보겠습니다.

Toad for MySQL 다운로드 URL : <http://www.toadworld.com/m/freeware/1469.aspx>

Toad for MySQL 설치 과정은 생략합니다.

Toad for MySQL 설치 후 실행해서 새로운 Connection 을 생성합니다.

![[262D4042556C06602393CC.png|717]]

MariaDB 설치시 생성한 root 계정 비밀번호와 Port 를 입력하고 

Connect 버튼을 선택하면 접속이 완료되고 사용할 수 있게 됩니다.

이상 MariaDB 윈도우 버전 설치 및 사용법을 마치겠습니다.

[공감17 공감하기](http://pyonji.tistory.com/like/?uid=1877035_11&sc=401%2CblogId_1877035&url=http%3A%2F%2Fpyonji.tistory.com%2F11&published=1433133482#none) [베스트공감 >](http://like.daum.net/best/daily)

<http://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko>
<http://pyonji.tistory.com/toolbar/popup/abuseReport/?entryId=11>

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

#### '[개발 Story](http://pyonji.tistory.com/category/%EA%B0%9C%EB%B0%9C%20Story) > [MariaDB](http://pyonji.tistory.com/category/%EA%B0%9C%EB%B0%9C%20Story/MariaDB)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [MariaDB 데이터베이스 및 계정 생성](http://pyonji.tistory.com/14)  (0) | 2015.06.02 |
| [MariaDB JDBC 드라이버 정보](http://pyonji.tistory.com/12)  (2) | 2015.06.01 |
| [MariaDB 윈도우 버전 설치 및 사용법](http://pyonji.tistory.com/11)  (2) | 2015.06.01 |
