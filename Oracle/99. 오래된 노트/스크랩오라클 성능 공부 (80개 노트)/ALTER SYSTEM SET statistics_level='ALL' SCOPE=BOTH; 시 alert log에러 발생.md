/\* 상황: SYSDBA 권한으로 ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH; 명령문을 날렸을 때
alert_log 파일에 에러 메세지가 찍혀나옴.
\*/

SYS@orcl > ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;                   

System altered.
\===========================================================================
<alert_log>
Thu Sep 08 13:34:18 2016
Could not change the status of MTTR Advice because of error 2097
ORA-02097: parameter cannot be modified because specified value is invalid
ORA-25530: FAST_START_MTTR_TARGET is not specified
ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;
\===========================================================================

/\* 시도 :instance를 정상 종료하고 다시 띄웠을때 해결안됨.
그리고 나서 fast_start_mttr_target값을 확인해보니 0임.
이 값이 0이면 MTTR_ADVISOR가 비활성화 된 상황.
\*/
SYS@orcl > show parameter fast_start

NAME                                 TYPE        VALUE
\------------------------------------ ----------- ------------------------------
fast_start_io_target                 integer     0
fast_start_mttr_target               integer     0
fast_start_parallel_rollback         string      LOW

/\* 혹시 몰라서 FAST_START_MTTR_TARGET을 0으로 다시 설정해봄. \*/
/\* 해결 안됨\*/
2\. SYS@orcl > alter system set FAST_START_MTTR_TARGET = 0;

System altered.

SYS@orcl >  ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;

System altered.

\=============================================================================
<alert_log>
Thu Sep 08 13:47:49 2016
ALTER SYSTEM SET fast_start_mttr_target=0 SCOPE=BOTH;
Thu Sep 08 13:48:09 2016
Could not change the status of MTTR Advice because of error 2097
ORA-02097: parameter cannot be modified because specified value is invalid
ORA-25530: FAST_START_MTTR_TARGET is not specified
ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;
\=============================================================================

/\*0이 아닌 다른값으로 설정하여 MTTR_ADVISOR를 활성화 시키도록 함.\*/
/\*이젠 잘됨\*/
3\. SYS@orcl > alter system set FAST_START_MTTR_TARGET = 3600;

System altered.

SYS@orcl > alter system register;

System altered.

SYS@orcl > /

System altered.

SYS@orcl >  ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;

System altered.

\============================================================================
<alert_log>
Thu Sep 08 13:48:38 2016
ALTER SYSTEM SET fast_start_mttr_target=3600 SCOPE=BOTH;
Thu Sep 08 13:48:52 2016
ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;
\============================================================================

SYS@orcl > alter system set FAST_START_MTTR_TARGET = 1800;

System altered.

SYS@orcl > ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;

System altered.

\============================================================================
<alert_log>
Thu Sep 08 13:49:30 2016
ALTER SYSTEM SET fast_start_mttr_target=1800 SCOPE=BOTH;
ALTER SYSTEM SET statistics_level='ALL' SCOPE=BOTH;
\============================================================================

/\* 결론 \*/

/\* 레퍼런스 참조 \*/
Setting the STATISTICS_LEVEL parameter to BASIC
disables the collection of many of the important statistics required by Oracle Database features and functionality, including:
\=> STATISTICS_LEVEL 을 BASIC으로 설정해놓았다면
ORACLE DB의 특징과 기능들에 요구되는 중요한 이하의 통계자료에 대한 수집이 중지된다.

Automatic Workload Repository (AWR) Snapshots
Automatic Database Diagnostic Monitor (ADDM)
All server-generated alerts
Automatic SGA Memory Management
Automatic optimizer statistics collection
Object level statistics
End to End Application Tracing (V$CLIENT_STATS)
Database time distribution statistics (V$SESS_TIME_MODEL and V$SYS_TIME_MODEL)
Service level statistics
Buffer cache advisory
MTTR advisory
Shared pool sizing advisory
Segment level statistics
PGA Target advisory
Timed statistics
Monitoring of statistics

/\* 개인 소견 \*/
 위와 같은 기능과 어드바이저에 대하여 비활성화 됬을 때 STATISTICS_LEVEL을 all로 설정했을 경우
alert_log에는 비활성화 된 기능에 대한 에러메세지가 출력되는 것으로 확인.
그렇다고 해서 다른 기능에 대한 통계자료 수집까지 영향을 끼치는 것은 아니다.

즉 alert_log에 에러메세지가 찍혀나올 경우 해당 기능에 대한 재확인을 할 것.

\*/
