cp -r OPatch /oracle/app/12.1.0/grid
cp -r OPatch /oracle/app/oracle/product/12.1.0

/oracle/app/12.1.0/grid/bin/crsctl stop crs
/oracle/app/12.1.0/grid/bin/crsctl stop has

/oracle/app/12.1.0/grid/crs/install/rootcrs..pl -prepatch -norolling
\--/oracle/app/12.1.0/grid/crs/install/roothas.pl -prepatch

export TMOUT=0
cd /orawork/opa10
unzip /orawork/opa10/jblee.zip
chmod -R 777 /orawork/opa10/jblee

cd /orawork/opa10
unzip p6880880_121010_SOLARIS64_OPatch.zip

chmod -R 777 /oracle/app/12.1.0/grid/OPatch

su - sycros
/tools/sycros/bbin/agtstop -a
ps -ef |  grep ora

/oracle/app/12.1.0/grid/OPatch/ocm/bin/emocmrsp

#grid
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid  -silent -ocmrf  /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/2433333148/240006101
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid  -silent -ocmrf  /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/2433333148/238544735
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid  -silent -ocmrf  /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/2433333148/244007012
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid  -silent -ocmrf  /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/2433333148/214336941
/oracle/app/12.1.0/grid/OPatch/opatch napply -oh /oracle/app/12.1.0/grid  -silent -ocmrf  /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/gi

/oracle/app/12.1.0/grid/OPatch/opatch napply -oh /oracle/app/12.1.0/grid  -silent -ocmrf  /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/jblee/grid

opach lsinventory

$ORACLE_HOME/OPatch/ocm/bin/em\*

#oracle
/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent  -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id  18740837,22378964,22380528,22448284
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent  -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24006101
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent  -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/23854735
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent  -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24315824
/oracle/app/oracle/product/12.1.0/OPatch/opatch napply -oh /oracle/app/oracle/product/12.1.0 -silent  -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/db

/oracle/app/oracle/product/12.1.0/OPatch/opatch napply -oh /oracle/app/oracle/product/12.1.0 -silent  -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/jblee/db

opatch lsinventory

root
export TMOUT=0
/oracle/app/12.1.0/grid/rdbms/install/rootadd_rdbms.sh
/oracle/app/12.1.0/grid/crs/install/rootcrs.pl -postpatch -norolling
\--/oracle/app/12.1.0/grid/crs/install/roothas.pl -postpatch

/oracle/app/12.1.0/grid/bin/crsctl stop crs
/oracle/app/12.1.0/grid/bin/crsctl start crs

/oracle/app/12.1.0/grid/bin/crsctl stop has
/oracle/app/12.1.0/grid/bin/crsctl start has

post 과정

startup nomount
alter system set cluster_database=false scope=spfile;
shutdown

sqlplus / nolog

sql> CONNECT / AS SYSDBA
sql> startup upgrade

cd $ORACLE_HOME/OPatch
$ORACLE_HOME/OPatch/datapatch -verbose

alter system set cluster_database=true scope=spfile;

shutdown
