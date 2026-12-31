#######################
\## 디비 삭제 방법
#######################

\* 요약
    - Diskgroup 삭제
    - Database 삭제
    - CRS 삭제
    - Listener 삭제
    - Diskgroup( \*\*\*\_SDATA ) 삭제
        SDATA 같은 경우는 마지막에 다 삭제 후에 따로 삭제 시킨다.
        SDATA 에는 CONTROL FILE, PRAMATER FILE 같은 DB 설정 파일들이 저장되어 있어서 삭제 하려해도 안된다 하니 나중에 시도해 보는 것도...
        결국에는 DB 삭제 후에 디스크 그룹을 삭제 해도 된다고는 하시는데 정석적인 절차가 이러하다고 말씀하심

\* 아래 내용들은 그날 진행했던 내용 그대로 MAPDB 기준으로 한다.
\* 다른 디스크 그룹은 삭제 되어 있는 상태 였고 \*\*\*\_FRA, \*\*\*\_SDATA 만 남아 있는 상태였다.
\--------------------------------------------------------------------------------------------------
1\. Diskgroup 삭제

    한개 노드만 떠 있는 상태로 만든다.( 노드별로 정지 시키거나 모두 내리고 하나만 올리던지 선택해서 진행하면 된다. )

    1-1. 모든 노드 디스크 그룹을 정지 - ( grid 계정 )
        srvctl stop diskgroup -g MAP_FRA
        srvctl stop diskgroup -g MAP_SDATA

    1-2. 1번 노드를 제외한, 2/3/4 Node에서 \*\*\*\_SDATA, \*\*\*\_FRA Diskgroup stop - ( grid 계정 )
        srvctl start diskgroup -g MAP_FRA -n RDSDB01    ← node 지정 필수
        srvctl start diskgroup -g MAP_SDATA -n RDSDB01

    ( Billing은 INV_UDATA 포함 )

    1-3. 삭제하기 전에 Diskgroup 물려 있는지 확인한다. - ( oracle 계정 )
        srvctl config database -d rdsdb   > 해당 DB 정보 확인
        srvctl modify database -d mapdb -nodiskgroup   > 물려 있을 경우에

    1-4. 1번 노드 접속하여, \*\*\*\_SDATA, \*\*\*\_UDATA, \*\*\*\_REDO Diskgroup 삭제 - ( grid 계정 )
        $ sqlplus ""/as sysasm""
        SQL> drop diskgroup MAP_FRA including contents;
        SQL> drop diskgroup \*\*\*\_UDATA including contents;
        SQL> drop diskgroup \*\*\*\_REDO including contents;
        SQL> drop diskgroup INV_UDATA including contents; (Billing 만)
        SQL> exit

    1-5. Diskgroup 없어졌는지 확인
        crsctl stat res -t
        kfod status=TRUE disks=all dscvgroup=TRUE

2\. Drop database - ( oralce    계정 )

    pfile 에서 cluster_database=false 로 변경
    startup pfile ='<pfile 위치>' mount restrict;
    sqlplus /as sysdba
    drop database MAPDB;

3\. CRS 정리

    srvctl remove diskgroup -g \*\*\*\_FRA

4\. Listener 정리

    srvctl remove listener \[-l listener_name\] \[-f\]

5\. 마지막으로 DB에 접속해서 올리가 나서 잘 사라졌는지 아래 쿼리로 확인

    COL NAME FOR A20
    COL STATE FOR A20
    SELECT INST_ID, NAME, STATE
    FROM GV$ASM_DISKGROUP
    WHERE NAME='MAP_FRA'
    ORDER BY NAME

6\. 그리고 남아 있는 SDATA 디스크그룹 삭제

\*\* 위방법은 Drop database 명령어가 먹지 않아서 방법을 찾다가
\*\* startup pfile ='<pfile 위치>' mount restrict; 방법을 사용
\*\* 나리대리님이 알고 계신 방법은 싱글 디비 기준이라 찾다가 아래 방법을 찾음
\*\* 다음에 DB 삭제 작업 있을 시에 참고하면 좋을듯

\------------------------------------------------------------------------------------

sqlplus / as sysdba

startup mount restrict exclusive;
alter system set cluster_database=false scope=spfile;

\------------------------------------------------------------------------------------

sqlplus / as sysdba

shutdown immediate;
startup mount restrict exclusive;

\------------------------------------------------------------------------------------

drop database;

\------------------------------------------------------------------------------------

기타 파일들 삭제 <- 우리는 이미 디스크 그룹을 삭제하면서 다 삭제 했기 때문에 별도로 진행안해도 되는 것으로 알고 있음
