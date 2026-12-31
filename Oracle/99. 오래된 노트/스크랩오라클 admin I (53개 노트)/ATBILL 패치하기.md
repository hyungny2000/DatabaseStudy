기본적인것은 작업 내용은 아래에 다 나와 있고

참고적으로 나중에 패치 작업 진행시에

1\. 작업 진행 전에 해당 패치를 적용 시키는 폴더에 12~13G 정도 여유가 있는지 확인

2\. 작업 진행 전에 항상 엔진 백업해 놓기

3\. 아래와 같이 작업 진행시에 패치가 제대로 되지 않는다면
  \* 패치를 롤백 후 다시 패치를 적용시켜 본다.
  \* 그래도 안되면 디비를 물고 있는 프로세스들이 있는지 확인해 본다.

atbilldb01 작업 절차입니다.그대로 수행하면 됩니다.

atbilldb01이 1월 OPA로 적용이 되어 있어서 작업 절차가 좀 다릅니다.
패치 절차에서 기존꺼 롤백하는 절차가 추가되었습니다.
적용안되었으면 생략하고 하면 됩니다.

1.패치 적용절차

#root
/oracle/app/12.1.0/grid/crs/install/roothas.pl -prepatch
su - sycros
/tools/sycros/bin/agtstop -a
ps -ef | grep ora

#grid
/oracle/app/12.1.0/grid/OPatch/opatch nrollback -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local -id 19589674,20402145,20074466,16875041
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24006101
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/23854735
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24007012
/oracle/app/12.1.0/grid/OPatch/opatch apply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/21436941
/oracle/app/12.1.0/grid/OPatch/opatch napply -oh /oracle/app/12.1.0/grid -silent -ocmrf /oracle/app/12.1.0/grid/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/gi

\--10개 보여야 함
opatch lsinventory

#oracle
/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id 12963364,14683854,16623661,16875041,17760068,17967554,17969866,18608261,18707079,18747342,18841764,18961555,19008464,19031341,19126146,19174639,19201867,19294302,19490852,19520061,19562381,19945988,20017509,20051833,20074466,20373598,20402145,20406840,20470877,20615472,20922010,21091518,21196809,21283337,21285458,21286665,21296029,21359311,21373076,21474080,22011523,22177861,22218220,22223463,22333904,22383216,22474697,22604206,22613552,22634937,22724660,22902513
/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id 22189124,22881952,21614112,20144308
/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id 20807398
/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id 24314476

/oracle/app/oracle/product/12.1.0/OPatch/opatch nrollback -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local -id 18740837,22378964,22380528,22482846,22583965,23860061,18846869,19124336,19445860,20087383,21030693,13846337,19787571
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24006101                                   
/oracle/app/oracle/product/12.1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/23854735                                   
/oracle/app/oracle/product/12..1.0/OPatch/opatch apply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/psu/24433148/24315824                                   
/oracle/app/oracle/product/12.1.0/OPatch/opatch napply -oh /oracle/app/oracle/product/12.1.0 -silent -ocmrf /oracle/app/oracle/product/12.1.0/OPatch/ocm/bin/ocm.rsp -local /orawork/opa10/db                                                     

\--46개 보여야 함
opatch lsinventory

#root
/oracle/app/12.1.0/grid/rdbms/install/rootadd_rdbms.sh
/oracle/app/12.1.0/grid/crs/install/roothas.pl -postpatch

\--/oracle/app/12.1.0/grid/bin/crsctl stop has
\--/oracle/app/12.1.0/grid/bin/crsctl start has

#oracle
post 과정
SQL> STARTUP UPGRADE
cd $ORACLE_HOME/OPatch
$ORACLE_HOME/OPatch/datapatch -verbose

2.오라클 DB 파라미터및 불필요한 job 비활성화 적용

해당 확인(디렉토리및 crontab 확인요)

mkdir -p /oralog/diag/adump
chmod -R 777 /oralog/diag

00 00  \*  \*  \* find /oralog/diag/adump -name "+\*.aud" -exec rm -f {} \\;

#######################################################################
alter system set "\_REPORT_CAPTURE_CYCLE_TIME"=0 scope=spfile;
alter system set "\_drop_stat_segment"=1 scope=spfile;
alter system set "\_enable_shared_pool_durations"=TRUE scope=spfile;
alter system set "\_gc_bypass_readers"=FALSE scope=spfile;
alter system set "\_gc_override_force_cr"=FALSE scope=spfile;
alter system set "\_gc_policy_time"=0 scope=spfile;
alter system set "\_gc_read_mostly_locking"=FALSE scope=spfile;
alter system set "\_gc_undo_affinity"=FALSE scope=spfile;
alter system set "\_memory_imm_mode_without_autosga"=FALSE scope=spfile;
alter system set "\_use_single_log_writer"=TRUE scope=spfile;
alter system set distributed_lock_timeout=200 scope=spfile;
alter system set parallel_adaptive_multi_user=FALSE scope=spfile;
alter system set resource_manager_plan='FORCE:' scope=spfile;
alter system set "\_index_partition_large_extents"=FALSE scope=spfile;
alter system set "\_partition_large_extents"=FALSE scope=spfile;
alter system set "\_index_join_enabled"=FALSE scope=spfile;
alter system set "\_optimizer_adaptive_cursor_sharing"=FALSE scope=spfile;
alter system set "\_optimizer_adaptive_plans"=FALSE scope=spfile;
alter system set "\_optimizer_aggr_groupby_elim"=FALSE scope=spfile;
alter system set "\_optimizer_autostats_job"=FALSE scope=spfile;
alter system set "\_optimizer_extended_cursor_sharing"=NONE scope=spfile;
alter system set "\_optimizer_extended_cursor_sharing_rel"=NONE scope=spfile;
alter system set "\_optimizer_gather_stats_on_load"=FALSE scope=spfile;
alter system set "\_rowsource_execution_statistics"=TRUE scope=spfile;
alter system set optimizer_dynamic_sampling=1 scope=spfile;
alter system set optimizer_mode=FIRST_ROWS_10 scope=spfile;
alter system set "\_cleanup_rollback_entries"=2000 scope=spfile;
alter system set "\_enable_pluggable_database"=FALSE scope=spfile;
\--alter system set "\_shared_io_pool_size"=512M scope=spfile;
alter system set audit_file_dest='/oralog/diag/adump' scope=spfile;
alter system set audit_sys_operations=FALSE scope=spfile;
alter system set audit_trail=NONE scope=spfile;
alter system set diagnostic_dest='/oralog' scope=spfile;
alter system set enable_pluggable_database=FALSE scope=spfile;
alter system set event='10555 trace name context forever, level 1' scope=spfile;
alter system set fast_start_mttr_target=300 scope=spfile;
alter system set job_queue_processes=10 scope=spfile;
alter system set log_checkpoint_interval=0 scope=spfile;
alter system set log_checkpoint_timeout=0 scope=spfile;
alter system set log_checkpoints_to_alert=TRUE scope=spfile;
alter system set O7_DICTIONARY_ACCESSIBILITY=FALSE scope=spfile;
alter system set open_cursors=2000 scope=spfile;
alter system set session_cached_cursors=200 scope=spfile;
alter system set "\_clusterwide_global_transactions"=FALSE scope=spfile;
alter system set "\_cursor_obsolete_threshold"=1024 scope=spfile;
alter system set "\_cursor_reload_failure_threshold"=5 scope=spfile;
alter system set "\_gc_defer_time"=0 scope=spfile;
alter system set "\_gc_dump_remote_lock"=FALSE scope=spfile;
alter system set "\_highest_priority_processes"='VKTM|LMS\*|LG\*' scope=spfile;
alter system set "\_highthreshold_undoretention"=21600 scope=spfile;
alter system set "\_PX_use_large_pool"=TRUE scope=spfile;
alter system set "\_rollback_segment_count"=1000 scope=spfile;
alter system set "\_sys_logon_delay"=0 scope=spfile;
alter system set "\_undo_autotune"=FALSE scope=spfile;
alter system set "\_use_adaptive_log_file_sync"=FALSE scope=spfile;
\--alter system set java_pool_size=150M scope=spfile;
\--alter system set large_pool_size=4G scope=spfile;
alter system set lock_sga=FALSE scope=spfile;
alter system set memory_max_target=0 scope=spfile;
alter system set memory_target=0 scope=spfile;
alter system set parallel_execution_message_size=16384 scope=spfile;
alter system set parallel_force_local=TRUE scope=spfile;
\---sit,dev,trn 확인필요;
\--alter system set sga_target=0 scope=spfile;

alter system set undo_retention=21600 scope=spfile;
alter system set "\_optim_peek_user_binds"=FALSE scope=spfile;
alter system set "\_optimizer_use_feedback"=FALSE scope=spfile;
alter system set optimizer_adaptive_features=FALSE scope=spfile;
alter system set optimizer_adaptive_reporting_only=TRUE scope=spfile;
alter system set "\_add_col_optim_enabled"=FALSE scope=spfile;
alter system set "\_b_tree_bitmap_plans"=FALSE scope=spfile;
alter system set "\_optimizer_reduce_groupby_key"=FALSE scope=spfile;
alter system set deferred_segment_creation=FALSE scope=spfile;
alter system set allow_group_access_to_sga=TRUE scope=spfile;
\---공통파라미터 아님
\--bct 환경만
\--alter system set "\_bct_buffer_allocation_max"=1000000000 scope=spfile;
\--alter system set "\_bct_health_check_interval"=0 scope=spfile;
\--alter system set "\_bct_public_dba_buffer_maxsize"=600000000 scope=spfile;
\--alter system set "\_bct_public_dba_buffer_size"=600000000 scope=spfile;
\--index splt 관련
alter system set "\_kdis_reject_level"=3 scope=spfile;
alter system set "\_kdis_reject_ops"=TRUE scope=spfile;
alter system set event='10555 trace name context forever, level 1:450502 trace name context forever' scope=spfile;
\--alter system set event='450502 trace name context forever' scope=spfile;
\--n24만
\--alter system set "\_backup_disk_bufsz"=1048576 scope=spfile;
\--alter system set "\_backup_file_bufsz"=1048576 scope=spfile;
\--sga 100g이상만 설정
\--alter system set "\_ksmg_granule_size" =128M이상 scope=spfile;
\--alter system set "\_lm_sync_timeout"=1200 scope=spfile;
\--alter system set "\_lm_tickets"=5000 scope=spfile;
\--rac만 현재값 확인 필요 show parameter gcs_server
\--alter system set gcs_server_processes=디폴트값\*2=8개 scope=spfile;
\--alter system set gcs_server_processes=8 scope=spfile;
\--ogg만
\--alter system set "\_log_read_buffer_size"=256/DEFAULT scope=spfile;
\--alter system set "\_log_read_buffer_size"=256 scope=spfile;
\--최소 4G이상
\--alter system set streams_pool_size=4G scope=spfile;
\--alter system set enable_goldengate_replication=TRUE scope=spfile;
\--기타
\--alter system set db_cache_size=40G/고객설정값 scope=spfile;
\--alter system set db_keep_cache_size=0 scope=spfile;
\--alter system set pga_aggregate_target=30G/고객설정값 scope=spfile;
\--alter system set sga_max_size=제거 scope=spfile;
\--alter system set shared_pool_size=10G/고객설정값 scope=spfile;
\--alter system set parallel_max_server=고객설정값 scope=spfile;
\--alter system set parallel_min_servers=0 scope=spfile;
\--alter system set pga_aggregate_limit=50G/고객설정값 scope=spfile;
\--alter system set db_files=10000 scope=spfile;
\--alter system set processes=10000 scope=spfile;
\--alter system set REMOTE_LISTENER=unset scope=spfile;

\--default job 비활성화
exec DBMS_AUTO_TASK_ADMIN.DISABLE('AUTO OPTIMIZER STATS COLLECTION',NULL,NULL);
exec DBMS_AUTO_TASK_ADMIN.DISABLE('AUTO SPACE ADVISOR',NULL,NULL);
exec DBMS_AUTO_TASK_ADMIN.DISABLE('SQL TUNING ADVISOR',NULL,NULL);
exec dbms_scheduler.disable('ORACLE_OCM.MGMT_CONFIG_JOB');
exec dbms_scheduler.disable('ORACLE_OCM.MGMT_STATS_CONFIG_JOB');
execute dbms_scheduler.disable('SYS.BSLN_MAINTAIN_STATS_JOB');
execute dbms_scheduler.disable('SYS.DRA_REEVALUATE_OPEN_FAILURES');
execute dbms_scheduler.disable('SYS.RSE$CLEAN_RECOVERABLE_SCRIPT');
execute dbms_scheduler.disable('SYS.SM$CLEAN_AUTO_SPLIT_MERGE');
execute dbms_scheduler.set_attribute('MONDAY_WINDOW','RESOURCE_PLAN','');
execute dbms_scheduler..set_attribute('TUESDAY_WINDOW','RESOURCE_PLAN','');
Execute dbms_scheduler.set_attribute('WEDNESDAY_WINDOW','RESOURCE_PLAN','');
execute dbms_scheduler.set_attribute('THURSDAY_WINDOW','RESOURCE_PLAN','');
execute dbms_scheduler.set_attribute('FRIDAY_WINDOW','RESOURCE_PLAN','');
execute dbms_scheduler.set_attribute('SATURDAY_WINDOW','RESOURCE_PLAN','');
execute dbms_scheduler.set_attribute('SUNDAY_WINDOW','RESOURCE_PLAN','');

###################################################################################
여기까지 바로 수행하면 됨

3.asm 파라미터및 DG 속성 적용

alter system set memory_max_target=4096M scope=spfile;
alter system set memory_target=1536M scope=spfile;
alter system set "\_enable_shared_pool_durations"=FALSE scope=spfile;
alter system set diagnostic_dest='/oralog' scope=spfile;
alter system set audit_file_dest='/oralog/diag/adump' scope=spfile;
alter system set asm_diskstring='/dev/rdsk/c0\*s1' scope=spfile;
alter system set "\_asm_ausize"=4194304 scope=spfile;
alter system set audit_sys_operations=FALSE scope=spfile;
alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=10.217.159.177)(PORT=1551))' scope=both;
alter diskgroup BILL_FRA set attribute '\_rebalance_compact'='false';
alter diskgroup BILL_REDO set attribute '\_rebalance_compact'='false';
alter diskgroup BILL_SDATA set attribute '\_rebalance_compact'='false';
alter diskgroup BILL_UDATA set attribute '\_rebalance_compact'='false';

4.crs 속성 적용(패치 적용이후 초기화 되는것 같아서 다시 적용 필수)

/oracle/app/12.1.0/grid/bin/crsctl modify resource "ora.atbill.db" -attr "AUTO_START=never" -unsupported
/oracle/app/12.1.0/grid/bin/crsctl disable has
/oracle/app/12..1.0/grid/bin/crsctl modify resource ora.asm -attr START_DEPENDENCIES='hard(ora.cssd)weak(ora.LSNR_ATBILL.lsnr)' -unsupported
/oracle/app/12.1.0/grid/bin/crsctl status res ora.asm -p
