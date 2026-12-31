1.relink하기 (OS 패치 이후에 함)

0\. 인스턴스 stop (OS 패치 이후에 하는 거라 어차피 CRS까지 다 내려가 있음)

1.엔진 백업(안해도 됨)

#root

cd /oracle/app/12.1.0/
tar -cvf /orawork/grid_170206.tar ./grid

cd /oracle/app/oracle/product
tar -cvf /orawork/db_170206.tar ./12.1.0

2.db relink

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 원래 파일 권한 확인(#oracle 유저로)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

ls -l $ORACLE_HOME/bin/oradism
ls -l $ORACLE_HOME/bin/extjobO
ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
ls -l $ORACLE_HOME/bin/jssu

\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/bin/oradism
\-rwsr-x---   1 root     oinstall 1888176 Jul  8  2014 /oracle/app/oracle/product/12.1.0/bin/oradism
\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/bin/extjobO
\-rwsr-x---   1 root     oinstall 1724856 Aug 13  2015 /oracle/app/oracle/product/12.1.0/bin/extjobO
\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
\-rw-r-----   1 root     oinstall    1534 Dec 21  2005 /oracle/app/oracle/product/12.1.0/rdbms/admin/externaljob.ora
\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/bin/jssu
\-rwsr-x---   1 root     oinstall   28008 Aug 13  2015 /oracle/app/oracle/product/12.1.0/bin/jssu

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. relink하기(오라클 유저에서 노드별로 수행해야함)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
echo $ORACLE_HOME
$ORACLE_HOME/bin/relink all >> relink.out

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 변경된 파일 권한 확인하기
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
ls -l $ORACLE_HOME/bin/oradism
ls -l $ORACLE_HOME/bin/extjobO
ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
ls -l $ORACLE_HOME/bin/jssu

\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/bin/oradism
\-rwsr-x---   1 root     oinstall 1888176 Jul  8  2014 /oracle/app/oracle/product/12.1.0/bin/oradism
\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/bin/extjobO
\-rwxr-xr-x   1 oracle   oinstall 1724848 Aug  8 18:46 /oracle/app/oracle/product/12.1.0/bin/extjobO
\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
\-rw-r-----   1 root     oinstall    1534 Dec 21  2005 /oracle/app/oracle/product/12.1.0/rdbms/admin/externaljob.ora
\[oracle:n24billdb:BILLDB|$ /export/home/oracle\] ls -l $ORACLE_HOME/bin/jssu
\-rwxr-xr-x   1 oracle   oinstall   28008 Sep 21 17:42 /oracle/app/oracle/product/12.1.0/bin/jssu

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 변경된 파일 권한 속성 원복(이건 root에서 해야함)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
export ORACLE_HOME=/oracle/app/oracle/product/12.1.0

echo $ORACLE_HOME

chown root $ORACLE_HOME/bin/oradism
chmod 4750 $ORACLE_HOME/bin/oradism
chown root $ORACLE_HOME/bin/extjobO
chmod 4750 $ORACLE_HOME/bin/extjobO
chown root $ORACLE_HOME/rdbms/admin/externaljob.ora
chmod 640 $ORACLE_HOME/rdbms/admin/externaljob.ora
chown root $ORACLE_HOME/bin/jssu
chmod 4750 $ORACLE_HOME/bin/jssu

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 파일 권한 확인하기
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
ls -l $ORACLE_HOME/bin/oradism
ls -l $ORACLE_HOME/bin/extjobO
ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
ls -l $ORACLE_HOME/bin/jssu

(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/bin/oradism
\-rwsr-x---   1 root     oinstall 1888176 Jul  8  2014 /oracle/app/oracle/product/12.1.0/bin/oradism
(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/bin/extjobO
\-rwsr-x---   1 root     oinstall 1724848 Aug  8 18:46 /oracle/app/oracle/product/12.1.0/bin/extjobO
(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
\-rw-r-----   1 root     oinstall    1534 Dec 21  2005 /oracle/app/oracle/product/12.1.0/rdbms/admin/externaljob.ora
(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/bin/jssu
\-rwsr-x---   1 root     oinstall   28008 Sep 21 17:42 /oracle/app/oracle/product/12.1.0/bin/jssu

3\. grid relink

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 파일 권한 확인하기(root로 해야함, grid도 상관없긴함)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

#root

export ORACLE_HOME=/oracle/app/12.1.0/grid
echo $ORACLE_HOME

ls -l $ORACLE_HOME/bin/oradism
ls -l $ORACLE_HOME/bin/extjob
ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
ls -l $ORACLE_HOME/bin/jssu

(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/bin/oradism
\-rwsr-x---   1 root     oinstall 1888176 Jul  8  2014 /oracle/app/12.1.0/grid/bin/oradism
(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/bin/extjob
\-rwsr-x---   1 root     oinstall 1724848 Aug  8 18:34 /oracle/app/12.1.0/grid/bin/extjob
(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/rdbms/admin/externaljob.ora
\-rw-r-----   1 root     oinstall    1534 Dec 21  2005 /oracle/app/12.1.0/grid/rdbms/admin/externaljob.ora
(NBSS-Prd24)\[root@n24billdb:~\] #ls -l $ORACLE_HOME/bin/jssu
\-rwsr-x---   1 root     oinstall   28008 Aug 13  2015 /oracle/app/12.1.0/grid/bin/jssu

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 파일 권한 변경(root로 해줘야 하고, grid relink작업은 작업하기 전에 특정 파일 몇개 권한을 변경해주고 해야함)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
export ORACLE_HOME=/oracle/app/12.1.0/grid
\--$ORACLE_HOME/crs/install/roothas.pl -unlock(Non RAC)
$ORACLE_HOME/crs/install/rootcrs.pl -unlock(RAC)

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. RELINK하기전에 특정 파일이름 RENAME 작업(GRID 유저로)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#grid

파일 이름 rename

echo $ORACLE_HOME
export $ORACLE_HOME=/oracle/app/12.1.0/grid
echo $ORACLE_HOME

ls -l $ORACLE_HOME/rdbms/lib/config.o
\-rw-r--r--   1 grid     oinstall    1088 Aug 13  2015 /oracle/app/12.1.0/grid/rdbms/lib/config.o

mv $ORACLE_HOME/rdbms/lib/config.o $ORACLE_HOME/rdbms/lib/config.o_BAK(요것만 날리면 됨)

ls -l $ORACLE_HOME/rdbms/lib/config.o\*
\-rw-r--r--   1 grid     oinstall    1088 Aug 13  2015 /oracle/app/12.1.0/grid/rdbms/lib/config.o_BAK

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. relink하기(grid 유저로)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
echo $ORACLE_HOME

$ORACLE_HOME/bin/relink all

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. relink 후 파일권한 변경 (root 유저로)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

echo $ORACLE_HOME
export ORACLE_HOME=/oracle/app/12.1.0/grid

chown root $ORACLE_HOME/bin/oradism
chmod 4750 $ORACLE_HOME/bin/oradism
chown root $ORACLE_HOME/bin/extjob
chmod 4750 $ORACLE_HOME/bin/extjob
chown root $ORACLE_HOME/rdbms/admin/externaljob.ora
chmod 640 $ORACLE_HOME/rdbms/admin/externaljob.ora
chown root $ORACLE_HOME/bin/jssu
chmod 4750 $ORACLE_HOME/bin/jssu

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
#. 파일 권한 변경(root로 해줘야 하고, grid relink작업은 작업하기 전에 특정 파일 몇개 권한을 변경해준걸 다시 원복 해야함)
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
export ORACLE_HOME=/oracle/app/12.1.0/grid

$ORACLE_HOME/rdbms/install/rootadd_rdbms.sh(RAC든 Non RAC든 공통 작업)
\--$ORACLE_HOME/crs/install/roothas.pl -patch(Non RAC)
$ORACLE_HOME/crs/install/rootcrs.pl -patch(RAC) -- 이거 하면 CRS 자동으로 올라가므로 srvctl로 DB만 올려주면됨.

2.패치하기

db 내리고
각 노드 4개에서 각각

oracle 유저에서

cd /orawork/acs/ogg/22463760

opatch apply -local

패치끝나고
4대 db 올리고(srvctl로 올리고)

1.    Navigate to the <ORACLE_HOME>/OPatch directory:
      $ cd $ORACLE_HOME/OPatch
2.    Install the SQL portion of the patch by running the following command:
      $ ./datapatch

3..파라미터 변경

alter system set "\_clusterwide_global_transactions"=FALSE scope=spfile;
alter system set "\_highest_priority_processes"='VKTM|LMS\*|LG\*' scope=spfile;
alter system set "\_optimizer_reduce_groupby_key"=FALSE scope=spfile;
alter system set gcs_server_processes=8 scope=spfile;

/orawork/acs/jblee.ora 로

감사합니다.
