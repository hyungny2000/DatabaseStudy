---
source: http://blog.naver.com/PostView.nhn?blogId=andwise&logNo=220828374746
---
# LINUX \] 한 서버에 여러개의 MYSQL 설치 시 mysqld와 my.cnf 셋팅 방법 : 네이버 블로그

간혹 필요에 의해 한 개의 MYSQL에 여러개의 DB를 구축하는 방식이 아닌,

MYSQL 자체를 여러개 설치 하는 경우가 생길 수 있다.

위의 경우 MYSQL 인스톨 까지는 잘 수행 되겠지만,

mysqld 와 my.cnf의 셋팅시 막히게 된다.

mysqld는 /etc/init.d/ 에, my.cnf는 /etc/에 파일을 위치 시킨 후 작동 시켜야 하는데...

각각의 mysql마다 충돌이 날뿐더러, 각각의 mysql을 실행 시킬 때마다 위 경로의 파일들을 매번

바꿔 줄 수는 없는 노릇아닌가...

그럴 경우 아래의 순서대로 셋팅을 하면 된다.

**1\. MYSQL을 설치한 디렉토리 안에 mysqld를 위치 시킨다.**

 - DB 실행 방법 => /설치경로/mysql/mysqld start

![[page1.png|550x404]]
 

**2\. my.cnf 파일을 mysql/data/ 디렉토리에 넣어둔다.**

   : mysql이 실행 될때 my.cnf를 참조하여 작동하는데, /etc/ 위치에 my.cnf 파일이 없을 경우

     자신의 data 디렉토리 안을 다음 순위로 살펴보기 때문에, /data/ 디렉토리 안에 my.cnf 를 위치 시키고 /etc/my.cnf 를 제거 하면

     ./data/ 디렉토리안의 my.cnf 파일을 참조하여 작동 하게 된다.

※ 두개 파일의 위치 구분은 모든 mysql에서 적용을 해야 한다. 꼭!!!!! ( 필 수 )

   ( 다른 MYSQL의 my.cnf가 /etc/ 에 있으면 다른 mysql 도 작동시 그 my.cnf를 참조하여 오류 발생 함 )

![[page2.png|576x322]]
 

**written by 김댈**

Measure
Measure
