root
chmod -R 777 /orawork/patch
chmod -R 777 /orawork/OPatch

scp -r OPatch oracle@10.219.159.181:/orawork/
scp -r OPatch oracle@10.219.159.182:/orawork/

scp -r OPatch oracle@10.217.159.184:/orawork/
scp -r OPatch oracle@10.217.159.185:/orawork/

scp -r OPatch oracle@10.217.159.14:/orawork/
scp -r OPatch oracle@10.217.159.15:/orawork/

##OPatch Utillity Upgrade

cp -r OPatch /oracle/app/12.1.0/grid/
cp -r OPatch /oracle/app/oracle/product/12.1.0/

\## CRS Shutdown

/oracle/app/12.1.0/grid/bin/crsctl stop crs
/oracle/app/12.1.0/grid/bin/crsctl stop has

\## 뭘 하는건지 모르겠음 진행

/oracle/app/12.1.0/grid/crs/install/rootcrs.pl -prepatch -nonrolling
\--/oracle/app/12.1.0/grid/crs/install/roothas.pl -prepatch

\## 뭘 푸는건지 모르겠음 패스

export TMOUT=0
cd /orawork/opa10
unzip /orawork/opa10/jblee.zip
chmod -R 777 /orawork/opa10/jblee

cd /orawork/opa10 
unzip p6880880_121010_SOLARIS64_OPatch.zip

chmod -R 777 /orawork/OPatch
cp -r OPatch /oracle/app/12.1.0/grid/

\## 리스폰스 파일 생성

/oracle/app/12.1.0/grid/OPatch/ocm/bin/emocmrsp

\## OPatch 경로 권한 변경

chmod -R 777 /oracle/app/12.1.0/grid/OPatch

\## 뭘 하는건지 모르겠음 진행 sycros 끄기

su - sycros
/tools/sycros/bin/agtstop -a
ps -ef | grep ora

\## 리스폰스 파일 생성

/oracle/app/12.1.0/grid/OPatch/ocm/bin/emocmrsp

opatch lsinventory | grep 16875041
opatch lsinventory | grep 18633374
opatch lsinventory | grep 18841764
opatch lsinventory | grep 19017309
opatch lsinventory | grep 20011515
opatch lsinventory | grep 20074466

\## 패치 적용

#grid user
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24006101
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/23854735
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24007012
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/21436941
/oracle/app/12.1.0/grid/OPatch/opatch napply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/gi

/oracle/app/12.1.0/grid/OPatch/opatch napply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/jblee/grid

\--12개 보여야 함

opatch lsinventory

$ORACLE_HOME/OPatch/ocm/bin/em\*

#oracle

/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id 18740837,22378964,22380528,22482846,22583965,23860061,18846869,19124336,19445860,20087383,21030693,13846337,19787571
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24006101                                   
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/23854735                                   
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24315824     

/oracle/app/oracle/product/12.1.0/OPatch/opatch napply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/db                                                     

/oracle/app/oracle/product/12.1.0/OPatch/opatch napply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/jblee/db

\--56개 보여야 함
opatch lsinventory

root
export TMOUT=0
/oracle/app/12.1.0/grid/rdbms/install/rootadd_rdbms.sh
/oracle/app/12.1.0/grid/crs/install/rootcrs.pl -postpatch -nonrolling
\--/oracle/app/12.1.0/grid/crs/install/roothas.pl -postpatch

/oracle/app/12.1.0/grid/bin/crsctl stat res -t

/oracle/app/12.1.0/grid/bin/crsctl stop crs
/oracle/app/12.1.0/grid/bin/crsctl start crs

/oracle/app/12.1.0/grid/bin/crsctl stop has
/oracle/app/12.1.0/grid/bin/crsctl start has

post 과정

startup nomount
alter system set cluster_database=false scope=spfile;
shutdown

sqlplus /nolog
SQL> CONNECT / AS SYSDBA
SQL> STARTUP UPGRADE

cd $ORACLE_HOME/OPatch
$ORACLE_HOME/OPatch/datapatch -verbose

alter system set cluster_database=true scope=spfile;
shutdown
