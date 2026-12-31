---
source: http://db.necoaki.net/170
---
[Oracle Installation](http://db.necoaki.net/m/category/ORACLE%20old%20version/Oracle%20Installation)

## Oracle 11g 11.2.0.4 RAC ASM 설치 (Last Ver.) - 3. DB 구축

[Tei♪](http://db.necoaki.net/)
2016.08.05 01:01 [댓글수0](http://db.necoaki.net/m/170#comment)

ASMCA 로 ASM 디스크 그룹 구성

![[2626BF3E57A36321120EA6.png]]

![[2604E83E57A363222F4ACE.png]]

![[2315023E57A3632321D436.png]]

DB 설치전에 db_env 로딩

$ db_env

$ cd ../database

$ ./runInstaller

![[244AC44457A3633A0B75EF.png]]

![[264C024457A3633B0A3C93.png]]

![[2735824457A3633C219D34.png]]

![[2150BD4457A3633D06DF3E.png]]

![[262D484457A3633D2B3C62.png]]

![[2222BC4457A3633E3505D5.png]]

![[2128514457A3633F30E403.png]]

![[212D5B3E57A363410DEED5.png]]

![[2402A33E57A363413119D8.png]]

![[2205223E57A363422CF561.png]]

![[2310433E57A3634326D76A.png]]

![[221A193E57A363441D29F7.png]]

![[2115F23E57A3634521D839.png]]

\[root@rac2 ~\]# /app/oracle/product/11.2.0.4/db_1/root.sh
Performing root user operation for Oracle 11g
The following environment variables are set as:
    ORACLE_OWNER= oracle
    ORACLE_HOME=  /app/oracle/product/11.2.0.4/db_1
Enter the full pathname of the local bin directory: \[/usr/local/bin\]:
The contents of "dbhome" have not changed. No need to overwrite.
The contents of "oraenv" have not changed. No need to overwrite.
The contents of "coraenv" have not changed. No need to overwrite.
Entries will be added to the /etc/oratab file as needed by
Database Configuration Assistant when a database is created
Finished running generic part of root script.
Now product-specific root actions will be performed.
Finished product-specific root actions.

엔진 설치 완료.

DBCA로 db 구성

![[267D773857A365E7196CE0.png]]

![[2614003857A365E803037F.png]]

![[2412ED3857A365E804C637.png]]

RAC 노드 2개 모두 선택

![[267D5E3857A365E91944BD.png]]

EM을 설치

![[2661843857A365EA353DA7.png]]

![[2760343857A365EA355A2A.png]]

Datafile DATA 그룹에

![[2177C03857A365EB1F83CE.png]]

FRA 는 RECO 영역에 넣음.

![[234DCE3357A365EC0CE212.png]]

acfs 모듈을 불러오지 않은 상태기 때문에 아카이브는 패치 후에 지정.

![[2529763357A365EC2AAC8D.png]]

필요 없는 옵션은 해제

![[2121BE3357A365ED306C7D.png]]

![[2321B23357A365ED301C5E.png]]

필요한 프로세스 값과 캐릭터셋을 선택

![[2728BA3357A365EE2AC64A.png]]

![[254CB73357A365EF0D54BF.png]]

DB 구성 완료.

**관련 태그 목록** [#11g](http://db.necoaki.net/m/tag/11g) [#ASM](http://db.necoaki.net/m/tag/ASM) [#oracle](http://db.necoaki.net/m/tag/oracle) [#rac](http://db.necoaki.net/m/tag/rac)
