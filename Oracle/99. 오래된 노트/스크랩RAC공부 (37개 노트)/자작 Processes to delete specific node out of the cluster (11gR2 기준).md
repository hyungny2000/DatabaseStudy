racsrc01, racsrc02, racsrc03의 세 개 노드로 이루어진 클러스터에서 3번 노드인 racsrc03을 클러스터에서 제외한다.

1) 제외 대상 노드의 커맨드 라인에 아래 두 개의 명령어 수행 (root or grid user) 

$GRID_HOME/oui/bin/runInstaller -updateNodeList ORACLE_HOME=$GRID_HOME "CLUSTER_NODES= {racsrc03}" CRS=TRUE -silent -local
$GRID_HOME /deinstall/deinstall -local 
   - grid 소프트웨어 삭제

두 명령어를 수행하면 grid 소프트웨어는 삭제되고 oracle db S/W는 남아있는 상태가 된다.

2) 3번 노드의 Undo, redo 삭제

drop tablespace undotbs3;

alter database disable thread 3;
alter database drop logfile group 5;
alter database drop logfile group 6;

3) SRVCTL으로 RACSRC3 삭제

srvctl remove instance -d racsrc -i RACSRC3
