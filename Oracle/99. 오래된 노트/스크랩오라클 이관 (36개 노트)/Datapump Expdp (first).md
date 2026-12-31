---
source: http://thankyeon.tistory.com/19
---
Datapump Expdp

1\. Datapump 의 장점

\- 작업 관리의 편의성

\- 필요한 디스크 공간의 예측

\- 원격지 DB에 작업 수행 가능

\- remapping 기능 지원

2\. 사용 전 환경 설정

\- 디렉토리 생성 및 권한 설정

$mkdir /data/datapump

![[1668993C4E83333A2CE82E.png|602x212]]

\- scott 에게 datapump 디렉토리에 접근할 수 있는 권한 설정.

SQL> grant read,write on directory datapump to scott;

Grant succeeded.

\- Datapump 는 기존 export 와 구분하기 위해 expdp 로, import 와 구분하기 위해 impdp 라는 명령을 사용…

3\. expdp 실행 모드

\- Full 모드

\- schema 모드

\- Tablespace 모드

\- Table 모드

**\* Datapump 작업 모니터링**

SQL>select owner_name,job_name,job_mode,state from dba_datapump_jobs;

\- owner_name : 작업 계정

\- job_name : 작업 명칭'

\- job_mode : full, table, index, tablespace 등

\- state : executing , defining, undefined, not running 등

![[2023AD344E83333B1BA7E5.png|624x200]]

4\. 실습 : scott 계정의 emp, dept 테이블만 백업 받기

\[oracle@server121 datapump\]$ expdp scott/tiger tables=emp,dept \\

directory=datapump job_name=t2 dumpfile=emp_dept2

![[130D2C424E83333B04A81D.png|601x413]]

\- 주의할 점은 default temporary tablespace 가 정의 되어 있어야 한다. 그렇지 않으면 다음과 같은 오류를 발생시킨다.

\- scott 계정으로 expdp 를 실행시킬 때 scott 계정의 default temporary table space 가 지정되어야 한다.

SQL>alter user scott temporary tablespace temp;

![[164924444E83333C154B22.png|601x274]]

5\. 실습 : scott schema 전부 백업 받기

\[oracle@server121 datapump\]$ expdp scott/tiger schemas=scott directory=datapump \\

\> dumpfile=scott01.dmp

![[171EED394E83333C1B0A0B.png|624x284]]

![[131A44404E83333D369191.png|624x284]]

![[1974943C4E83333E17A73A.png|624x152]]

6\. 실습 : DB 전체를 백업 받기

\[oracle@server121 datapump\]$ expdp system/password **full=y** directory=datapump \\

\> dumpfile=full01.dmp job_name=a

![[167356384E83333F08E409.png|624x248]]

![[165FB0414E83333F2B4A95.png|624x248]]

![[137BFE354E83333F1D2DD5.png|624x248]]

\- 무슨 error 발생 21:14:30 에 ……. 확인해보자

\- /data/datapump/export.log 를 확인해 봅니다.

**\- ora-39139: Data Pump does not support XMLSchema object.**

![[113489344E8333400536EC.png|624x220]]

|     |     |
| --- | --- | 
| **ORA-39139:** | Data Pump does not support XMLSchema objects. _string_ will be skipped. |
| **Cause:** | Object has XMLSchema-based columns, which are unsupported by Data Pump. |
| **Action:** | Use the original exp and imp utilities to move this object. |

\- 원인은 XMLSchema-based colum 들은 Datapump 를 이용해 옮길 수 없다고 한다. 그래서 export 와 import 를 이용해 옮겨야 한다고 한다.

**7\. 실습 : 일시 중단 후 다시 시작하기**

\- 실습을 위해 풀백업을 다시 실행

![[141DB9364E8333400280DC.png|624x248]]

\- 실행중에 ctrl +c 키로 중지 시킴

\- stauts 로 datapump 의 상태와 잡의 상태를 확인합니다.

![[111B10364E833341065896.png|624x332]]

\- sqlplus 에서도 상태를 확인할 수 있습니다.

![[1678FC3C4E83334111945F.png|624x164]]

\- stop_job 명령어를 통해 일시적으로 job 을 중지 시킬 수 있습니다.

![[206A903A4E8333423B8079.png|624x332]]

![[18484C334E833342289178.png|624x332]]

\- expdp system/centos attach=system.a

\- attach = **owner.job_name**

\- start_job 명령어를 통해 다시 job 을 실행시킬 수 있습니다.

\- 혹은 취소하고 싶다면 kill_job 명령어를 실행하시면 됩니다.

![[122CEC464E8333430349F4.png|624x513]]

![[150F61344E8333433B3884.png|624x212]]

\- 완료가 되면 작업이 끝난 것을 확인할 수 있습니다.

![[1149D0334E8333441F5D09.png|624x212]]

8\. 실습 : 비정상적으로 종료된 job 취소하기

\- 실습을 위한 상황을 만듭니다.

![[185E29384E8333441DBEBD.png|624x80]]

![[122BE53D4E8333451F1448.png|624x597]]

\- 다음과 같은 오류가 난다면

1\. 실제 OS 의 경로에 디렉토리가 있는지 확인

2\. grant read,write on directory dp2 to scott; 으로 정확히 주었는지 확인

3\. OS 상의 디렉토리 권한을 확인

4\. 이것도 안되면

SQL> drop directory dp2

2 ;

Directory dropped.

SQL> create directory dp2 as '/data/dp2';

Directory created.

SQL> grant read,write on directory dp2 to scott;

Grant succeeded.

![[143F313E4E83334529CA6B.png|624x272]]
SQL>

![[1157E5334E83334615E93C.png|624x453]]

![[2042763F4E8333463F792C.png|624x272]]

![[191951394E833347279B02.png|624x236]]

![[123EE8444E8333472AFCF0.png|624x308]]
\- expdp 를 full=y 옵션을 주고 수행한 후 ctrl+c 로 작업을 정지 시킵니다.

![[1971AB3C4E8333472089E8.png|624x248]]

\- stop 을 하여 빠져 나갑니다.

![[203F45374E83334821E2A6.png|624x248]]

**\- 같은 방법으로**

**directory=dp2 , dp3, dp4**

**dumpfile=full02.dmp, full03.dmp, full04.dmp**

**job_name=dp2,dp3,dp4**

**3번 더 반복해 줍니다.**

9\. 실습 : 여러 사용자의 테이블 한꺼번에 expdp 받기

![[1417BB464E83334825B296.png|624x255]]

\- 다음과 같이 여러 다른 사용자들의 테이블을 한번에 받기 위하여 tables 의 인자 값을 여러 사용자의 테이블로 주게되면 다음과 같은 오류를 발생 시킵니다.

위는 scott 계정의 emp 테이블과 dpuser 계정의 tt01 테이블을 복사하려 했지만 하나의 스키마만 expdp 가능하다는 오류를 보여 줍니다.

Solution > 그냥 계정별로 하라고요~~~~~~~~~~~

10\. 실습 : 병렬 expdp 작업 하기

$expdp system/centos full=y directory=datapump dumpfile=full04.dmp \\

\>job_name=a parallel=4

\- 4개의 프로세스를 이용하여 작업

![[1344DC334E83334933AB58.png|624x255]]

\- top 명령어를 통해 확인 할 수 있습니다. ![[185723374E83334907D392.png|624x268]]

11\. 실습 : 파라미터 파일 사용해서 expdp 수행

\- 여러 개의 파일로 분할 expdp

$vi expdp_pump.par

Userid=system/oracle

Directory=datapump

Job_name=datapump

Logfile=expdp.log

Dumpfile=expdp\_%U.dmp

Filesize=100M

Full=y

:wq

![[115831444E83334A04FB07.png|624x164]]

$expdp parfile=expdp_pump.par

![[15636E384E83334A24632F.png|624x436]] 

힘들어서 오늘은 여까지 해야겠다....
ㅜㅜ 다음 이시간은 무리고 다음에....

|     |     |
| --- | --- |
| [![[206446090h.jpg\|66x90]]](http://book.interpark.com/blog/integration/product/itemDetail.rdo?prdNo=206446090&refererType=8303&bookblockname=bpmain_in&booklinkname=wg_search_1517A77E4E72E3BAD1AAE09150649DCD12D1F1E41C78385C0A1FF4AFD790612C&key=1517A77E4E72E3BAD1AAE09150649DCD12D1F1E41C78385C0A1FF4AFD790612C) | [실전! 오라클 백업과 복구](http://book.interpark.com/blog/integration/product/itemDetail.rdo?prdNo=206446090&refererType=8303&bookblockname=bpmain_in&booklinkname=wg_search_1517A77E4E72E3BAD1AAE09150649DCD12D1F1E41C78385C0A1FF4AFD790612C&key=1517A77E4E72E3BAD1AAE09150649DCD12D1F1E41C78385C0A1FF4AFD790612C)<br>국내도서>컴퓨터/인터넷<br>저자 : 서진수<br>출판 : 생능출판사 2010.09.06<br><br>[상세보기](http://book.interpark.com/blog/integration/product/itemDetail.rdo?prdNo=206446090&refererType=8303&bookblockname=bpmain_in&booklinkname=wg_search_1517A77E4E72E3BAD1AAE09150649DCD12D1F1E41C78385C0A1FF4AFD790612C&key=1517A77E4E72E3BAD1AAE09150649DCD12D1F1E41C78385C0A1FF4AFD790612C) |

 

공감7
sns신고

#### '[Oracle](http://thankyeon.tistory.com/category/Oracle) > [Backup&Recover](http://thankyeon.tistory.com/category/Oracle/Backup%26Recover)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [Clone DB && DB Link (drop table 복구)](http://thankyeon.tistory.com/22?category=436911)  (0) | 2011.09.29 |
| [Clone DB (drop table 복구)](http://thankyeon.tistory.com/21?category=436911)  (0) | 2011.09.29 |
| [Datapump Expdp (first)](http://thankyeon.tistory.com/19?category=436911)  (0) | 2011.09.28 |
| [Export and Import (특정 Tablespace)](http://thankyeon.tistory.com/17?category=436911)  (0) | 2011.09.28 |
| [Imcomplete Recovery (Table Space,Control file 백업 파일 X)](http://thankyeon.tistory.com/15?category=436911)  (0) | 2011.09.28 |
| [Log Miner 에 Archive log file 등록하는 script](http://thankyeon.tistory.com/14?category=436911)  (0) | 2011.09.27 |
