---
source: http://www.cnblogs.com/kramer/archive/2013/06/08/3126601.html
---
racsrc01,02 2 node rac에 racsrc03 node 추가하는 시나리오

전제조건
1) 기존 노드의 /etc/hosts 파일에 추가노드에 대한 public, private, virtual ip 정보가 있어야 함. 
2) passwordless ssh 확립 확인
3) racsrc03의 Grid Infra, Oracle DB S/W 설치가 안된 상태여야 함.
4) racsrc03의 Profile, Package, OS 환경변수 등이 다른 노드와 일관성이 있어야 함.
5) Oracle DB S/W, Grid Infrastructure S/W가 각 노드의 로컬 영역에 있어야 함. 공유 스토리지 (cf. ACFS, NFS 등)에는 다른 명령어를 사용해야 한다.

방법
1) Install Grid Infra S/W 
기존 1번 노드의 grid 계정에서 아래 실행
export IGNORE_PREADDNODE_CHECKS=Y -> pre check  생략
$GRID_HOME/oui/bin/addNode.sh -silent "CLUSTER_NEW_NODES={racsrc03}" "CLUSTER_NEW_VIRTUAL_HOSTNAMES={racsrc03-vip}"
\- 추가 대상 노드에 root.sh 실행하라는 메시지 뜨면 그대로 실행하면 됨.
\- 신규 노드가 2개 이상일 경우 ,(컴마)로 구분해야 함

2) Install Oracle DB S/W
기존 1번 노드의 oracle DB계정에서 아래 실행
export IGNORE_PREADDNODE_CHECKS=Y -> pre check  생략
$ORACLE_HOME/oui/bin/addNode.sh -silent "CLUSTER_NEW_NODES={racsrc03}" "CLUSTER_NEW_VIRTUAL_HOSTNAMES={racsrc03-vip}"
\- 추가 대상 노드에 root.sh 실행하라는 메시지 뜨면 그대로 실행하면 됨.

3) DB에 RACSRC3 Instance 추가하기
\- spfile에 신규 3번노드 추가
\- 3번 노드용 Undo, Redo 추가
    create undo tablespace undotbs3 datafile '+DATA' size 50m autoextend off;
    alter  database  add  logfile  thread 3 group  5 ('+DATA','+FRA') size 50m;
    alter  database  add  logfile  thread 3 group  6 ('+DATA','+FRA') size 50m;
     `Alter` `Database` `Enable` `Public` `Thread 3;`
\- srvctl 로 racsrc DB에 RACSRC3 Instance 추가
    srvctl add instance -d racsrc -i RACSRC3 -n racsrc03
\- DB 기동
    srvctl start instance -d racsrc -i RACSRC3
