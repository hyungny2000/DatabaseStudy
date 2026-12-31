1.AWR Report

#!/bin/ksh
export ORACLE_SID=SIT2DHUB1
export ORACLE_HOME=/oracle/app/oracle/product/12.1.0
export PATH=/bin:/usr/bin:/usr/local/bin:$ORACLE_HOME/bin
export NLS_LANG=American_America.KO16MSWIN949
export LD_LIBRARY_PATH=/oracle/app/oracle/product/12.1.0/lib:/lib:/usr/lib:/usr/local/lib
export ORACLE_BASE=/oracle/app/oracle

echo "Insert start snap_id :" 
read min_snap_id
echo "Insert end snap_id :" 
read max_snap_id

$ORACLE_HOME/bin/sqlplus -s "/ as sysdba" <<EOF
set feedback off
set head off
set pagesize 0
set trimspool on
col db_id new_value db_id
col inst_num new_value inst_num

spool /export/home/oracle/work/ohg_work/awrreport.log

select dbid as db_id from v\\$database;
select instance_number as inst_num from v\\$instance;
select \* from table(dbms_workload_repository.awr_report_text(&db_id,&inst_num,$min_snap_id,$max_snap_id));

spool off
<<EOF

2.AWR SQL Report

#!/bin/ksh
export ORACLE_SID=SIT2DHUB1
export ORACLE_HOME=/oracle/app/oracle/product/12.1.0
export PATH=/bin:/usr/bin:/usr/local/bin:$ORACLE_HOME/bin
export NLS_LANG=American_America.KO16MSWIN949
export LD_LIBRARY_PATH=/oracle/app/oracle/product/12.1.0/lib:/lib:/usr/lib:/usr/local/lib
export ORACLE_BASE=/oracle/app/oracle

echo "Insert start snap_id :"
read min_snap_id
echo "Insert end snap_id :"
read max_snap_id
echo "Insert target sql_id :"
read sql_id

$ORACLE_HOME/bin/sqlplus -s "/ as sysdba" <<EOF
set feedback off
set head off
set pagesize 0
set trimspool on
col db_id new_value db_id
col inst_num new_value inst_num

spool /export/home/oracle/work/ohg_work/awrsqlreport.log

select dbid as db_id from v\\$database;
select instance_number as inst_num from v\\$instance;
select \* from table(dbms_workload_repository.awr_sql_report_text(&db_id, &inst_num, $min_snap_id, $max_snap_id, '$sql_id'));

spool off
<<EOF

3.XPlan Report with SQL_ID
#!/bin/ksh
export ORACLE_SID=SIT2DHUB1
export ORACLE_HOME=/oracle/app/oracle/product/12.1.0
export PATH=/bin:/usr/bin:/usr/local/bin:$ORACLE_HOME/bin
export NLS_LANG=American_America.KO16MSWIN949
export LD_LIBRARY_PATH=/oracle/app/oracle/product/12.1.0/lib:/lib:/usr/lib:/usr/local/lib
export ORACLE_BASE=/oracle/app/oracle

$ORACLE_HOME/bin/sqlplus -s "/ as sysdba" <<EOF
set feedback off
set head off
set pagesize 0
set trimspool on

spool /export/home/oracle/work/ohg_work/xplanawr.log

select \* from table(dbms_xplan.display_awr('agf1rfdwscr89'));

spool off
<<EOF
