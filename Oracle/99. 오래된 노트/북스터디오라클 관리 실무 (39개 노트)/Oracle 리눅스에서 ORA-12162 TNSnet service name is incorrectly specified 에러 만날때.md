---
source: http://blog.naver.com/dangtong76/140134301170
---
**\[Oracle\] 리눅스에서 ORA-12162: TNS:net service name is incorrectly specified 에러 만날때**  [Oracle](http://blog.naver.com/PostList.nhn?blogId=leechjun&amp;categoryNo=44&amp;from=postList) / [DataBase](http://blog.naver.com/PostList.nhn?blogId=leechjun&amp;categoryNo=42&amp;parentCategoryNo=42&amp;from=postList) 

2011.08.11. 18:49

<http://blog.naver.com/leechjun/80137022176>

[_번역하기_](http://blog.naver.com/PostView.nhn?blogId=leechjun&amp;logNo=80137022176&amp;beginTime=0&amp;jumpingVid=&amp;from=search&amp;redirect=Log&amp;widgetTypeCall=true&amp;topReferer=http%3A%2F%2Fsearch.naver.com%2Fsearch.naver%3Fwhere%3Dnexearch%26query%3Dora-12162%26sm%3Dtop_hty%26fbm%3D1%26ie%3Dutf8%26url%3Dhttp%253A%252F%252Fblog.naver.com%252Fleechjun%253FRedirect%253DLog%2526logNo%253D80137022176%26ucs%3DzDRzDxbSYRmo#) [_전용뷰어 보기_](http://blog.naver.com/PostView.nhn?blogId=leechjun&amp;logNo=80137022176&amp;beginTime=0&amp;jumpingVid=&amp;from=search&amp;redirect=Log&amp;widgetTypeCall=true&amp;topReferer=http%3A%2F%2Fsearch.naver.com%2Fsearch.naver%3Fwhere%3Dnexearch%26query%3Dora-12162%26sm%3Dtop_hty%26fbm%3D1%26ie%3Dutf8%26url%3Dhttp%253A%252F%252Fblog.naver.com%252Fleechjun%253FRedirect%253DLog%2526logNo%253D80137022176%26ucs%3DzDRzDxbSYRmo#)

아놔.. 진짜

VMware로 Linux os 위에다가 Oracle 올리고 돌리려고 하는데 안돌아감 -\_-;

﻿ ORA-12162: TNS:net service name is incorrectly specified

#sqlplus "/as sysdba" 

ERROR:
ORA-12162: TNS:net service name is incorrectly specified

이렇게 떠버리는 것임!!!

크헠...

그래서 웹을 마구마구 뒤졌음.

원인은

oracle_sid가 지정이 안되어서 그랬던거였다..

linux에서

\# su - oracle

Passworkd : <비번입력해주시고~>

\# vi ~oracle/.bash_profile

\# export ORACLE_BASE=/home/oracle
\# export ORACLE_SID=EMREP(SID를 EMREP로 미리 설정하였음.)

\# export ORACLE_HOME=$ORACLE_BASE/product/10.2.0/db_1 (설치 폴더를 미리 설정)
(옵션 : unset ORACLE_HOME)
\# export PATH=$PATH:$ORACLE_HOME/bin
\# export ORACLE_OWNER=oracle
\# export ORACLE_HOSTNAME=orcl.oracle.com (호스트네임 미리 설정)

(옵션 : export LD_LIBRARY_PATH=$ORACLE_HOME/lib)

\# chown -R oracle:oinstall ~oracle/.bash_profile (user 생성시 소유권변경하였으면 안해도됨)

출처 : <http://www.allsoft.co.kr/bbs/board.php?bo_table=study4_2&amp;wr_id=8>

\*\* 빨간색 부분은 개개인이 어디에 오라클을 설치했는지 SID를 뭐로 설정했는지에 대한 내용이니 자신의 환경에 맞게 설정해주면 됨.

\*\* 그대로 따라하면 당연히 안됨. ㅋㅋ

따라하면됨.

.bash_profile 설명:

oracle유저로 로그인시 환경을 미리 정의해놓은것을 자동으로 내용을 실행시켜주는 역활을 한다

윈도우로치면 시디를 넣었는데 자동으로 프로그램이 작동하는 auto.bat 정도? ㅋㅋ

자~ export 명령어를 통해 ORACLE_SID도 지정을 했으니 처음에 시도한것을 해볼까~

#sqlplus "/as sysdba" 

SQL\*Plus: Release 10.2.0.1.0 - Production on Thu Aug 11 05:46:34 2011

Copyright (c) 1982, 2005, Oracle.  All rights reserved.

Connected to:
Oracle Database 10g Enterprise Edition Release 10.2.0.1.0 - Production
With the Partitioning, Real Application Clusters, Oracle Label Security, OLAP
and Data Mining Scoring Engine options

SQL>

이렇게 나오면 정상~!!

|     |
| --- |
| **참고로  나의 .bash_profile 환경임.** |
| umask 022<br><br>export ORACLE_BASE=/u01/app/oracle<br>export ORACLE_HOME=$ORACLE_BASE/product/10.2.0/db_1<br>export TNS_ADMIN=$ORACLE_HOME/network/admin<br>export OMS_HOME=$ORACLE_BASE/product/10.2.0/oms10g<br>export AGENT_HOME=$ORACLE_BASE/product/10.2.0/agent10g<br>export PATH=$PATH:$ORACLE_HOME/OPatch:$ORACLE_HOME/bin:/bin:/usr/bin:/etc:/usr/ccs/bin:/usr/local/bin:.<br>export ORACLE_TERM=vt100<br>export TNS_ADMIN=$ORACLE_HOME/network/admin<br>export ORA_NLS10=$ORACLE_HOME/nls/data<br>export NLS_LANG=American_America.KO16KSC5601<br>export LIBPATH=$ORACLE_HOME/lib32:$ORACLE_HOME/lib<br>export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib:$ORACLE_HOME/rdbms/lib<br>#export PS1=\[\`hostname\`:'$PWD'\]$<br>#export PS1=\[$LOGNAME@\`hostname\`:'$PWD'\]$<br>#PS1="\[\\$LOGNAME@\`hostname\`:\\$ORACLE_SID:\\$PWD\]$ "<br>PS1="\[\\$ORACLE_SID:\\$PWD\]$ "<br>export EDITOR=vi<br>export LANG=C<br><br>#stty erase ^H<br>#banner "EMREP"<br><br>alias sqla='sqlplus "/as sysdba"'<br>alias emrep='export ORACLE_SID=EMREP; banner "SID=EMREP"'<br>alias prod='export ORACLE_SID=PROD; banner "SID=PROD"'<br><br>echo "\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*"<br>echo "\*  export ORACLE_SID=EMREP   \*"<br>echo "\*  export ORACLE_SID=PROD    \*"<br>echo "\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*"<br><br>alias bdump='cd $ORACLE_BASE/admin/EMREP/bdump'<br>alias udump='cd $ORACLE_BASE/admin/EMREP/udump'<br>alias net='cd $ORACLE_HOME/network/admin/'<br>alias dbs='cd $ORACLE_HOME/dbs'<br>alias sqla='sqlplus "/as sysdba"'<br><br>**\[출처\]** [Oracle 리눅스에서 ORA-12162: TNS:net service name is incorrectly specified 에러 만날때](http://blog.naver.com/leechjun/80137022176)\|**작성자** [큐리안](http://blog.naver.com/leechjun) |
