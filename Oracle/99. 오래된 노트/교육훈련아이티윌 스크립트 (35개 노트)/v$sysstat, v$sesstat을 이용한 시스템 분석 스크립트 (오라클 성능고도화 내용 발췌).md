---
source: http://192.168.21.31/session_cached_cursors.txt
---
**시스템 수행 통계 수집 및 분석**

**0) 통계수집할 세션의 session_id를 알아야 한다.**

select sid, serial#, username from v$session where username is not null;

**1) CTAS로 통계 테이블 생성**

CREATE TABLE SESS_STAT
AS
SELECT 1 AS NO, STATISTIC#, VALUE
FROM V$SESSTAT
WHERE SID = :SID;

**2) 분석할 JOB 수행**

QL> insert /\*+append parallel(e1, 2)\*/ into emp_dw_copy e1
  2  select /\*+parallel(e2, 2)\*/ \* from emp_dw e2;

**3) JOB 수행 후 누적 데이터 INSERT**
INSERT INTO SESS_STAT
SELECT 2 NO, STATISTIC#, VALUE
FROM V$SESSTAT
WHERE SID = :SID;

**4) JOB 수행 전과 후의 값 차이를 계산해 보여주기**

SELECT B.STATISTIC# STAT#
      ,B.NAME
      ,(B.VALUE - A.VALUE) DELTA_VALUE
FROM (SELECT N.STATISTIC#, N.NAME, B.VALUE
      FROM V$STATNAME N, SESS_STAT B
      WHERE B.STATISTIC# = N.STATISTIC#
      AND B.VALUE > 0
      AND B.NO = 2
      ) B, SESS_STAT A
WHERE A.NO = 1
AND   A.STATISTIC# = B.STATISTIC#
AND   (B.VALUE - A.VALUE) > 0
ORDER BY DELTA_VALUE DESC;

     STAT# NAME                                               DELTA_VALUE
\---------- -------------------------------------------------- -----------
        51 cell physical IO interconnect bytes                  121634816
        77 physical read bytes                                   60825600
        47 physical read total bytes                             60825600
        90 physical write bytes                                  60809216
        50 physical write total bytes                            60809216
       352 table scan rows gotten                                 1079080
        31 session pga memory                                      834940
        32 session pga memory max                                  834940
       169 redo size                                               195672
        25 session uga memory                                      131024
        26 session uga memory max                                  131024
       261 undo change vector size                                  44104
        11 session logical reads                                    17955
       172 redo size for direct writes                              12480
        63 db block gets                                             9704
        67 consistent gets                                           8251
       265 no work - consistent read gets                            7722
       353 table scan blocks gotten                                  7486
        72 physical reads                                            7425
       102 physical writes non checkpoint                            7423
        84 physical writes direct                                    7423
        83 physical writes                                           7423
        75 physical reads direct                                     7423
        71 consistent gets direct                                    7423
        66 db block gets direct                                      7423
       536 PX local messages recv'd                                  3571
       535 PX local messages sent                                    3571
         8 recursive calls                                           2511
        64 db block gets from cache                                  2281
        78 db block changes                                          1715
       168 redo entries                                              1449
        65 db block gets from cache (fastpath)                        973
        68 consistent gets from cache                                 828
        69 consistent gets from cache (fastpath)                      526
       540 buffer is not pinned count                                 522
        22 non-idle wait count                                        486
        15 DB time                                                    368
       161 calls to kcmgcs                                            357
        21 non-idle wait time                                         317
        37 enqueue requests                                           310
        39 enqueue releases                                           306
       556 bytes received via SQL\*Net from client                     285
        19 user I/O wait time                                         283
        48 physical write total IO requests                           240
        86 physical write IO requests                                 240
       164 calls to get snapshot scn: kcmgss                          233
        49 physical write total multi block requests                  232
       127 free buffer requested                                      203
         3 opened cursors cumulative                                  158
       554 execute count                                              158
        70 consistent gets - examination                              157
       549 parse count (total)                                        156
       163 calls to kcmgas                                            148
       498 session cursor cache hits                                  146
       555 bytes sent via SQL\*Net to client                           131
        76 physical read IO requests                                   92
        44 physical read total IO requests                             92
       217 Number of read IOs issued                                   90
       399 index scans kdiixs1                                         81
        45 physical read total multi block requests                    78
       357 cluster key scan block gets                                 77
       354 table fetch by rowid                                        76
       356 cluster key scans                                           74
       398 index fetch by key                                          74
       158 shared hash latch upgrades - no wait                        73
       138 commit cleanouts                                            73
       144 switch current to new buffer                                73
       411 HSC Heap Segment Block Changes                              73
       139 commit cleanouts successfully completed                     73
       277 deferred (CURRENT) block cleanout applications              72
       421 Heap Segment Array Updates                                  68
        14 CPU used by this session                                    56
       191 file io wait time                                           32
       348 table scans (long tables)                                   27
       351 table scans (direct read)                                   26
       349 table scans (rowid ranges)                                  26
         9 recursive cpu usage                                         12
       499 session cursor cache count                                  12
         7 user calls                                                  10
        38 enqueue conversions                                          4
       565 sorts (memory)                                               3
        27 messages sent                                                2
        73 physical reads cache                                         2
       550 parse count (hard)                                           2
       543 workarea executions - optimal                                2
       313 IMU Flushes                                                  1
       547 parse time cpu                                               1
       548 parse time elapsed                                           1
        17 concurrency wait time                                        1
       529 Parallel operations not downgraded                           1
       528 DFO trees parallelized                                       1
       525 queries parallelized                                         1
       557 SQL\*Net roundtrips to/from client                            1

93 rows selected.

**RATIO 기반 성능 분석**

**BUFFER NOWAWIT%**
\- 버퍼 블록을 읽으려 할 때 buffer busy waits 대기 없이 곧바로 읽기에 성공한 비율

select round(100\*(1-bfwt/gets), 2) "Buffer Nowait%"
from (select sum(count) bfwt from v$waitstat),
     (select value gets from v$sysstat where name = 'session logical reads');

**REDO NOWAIT%**
\- Redo 로그를 기록할 공간을 요청하지 않고 곧바로 Redo 엔트리를 기록한 비율
\- 이 비율이 낮다면 로그 스위칭이 느리거나 너무 자주 발생함을 의미한다.
\- 로그스위칭 횟수가 잦다면 Redo log file의 크기 또는 그룹 수를 증가시킬 수 있다.
\- 위의 이유가 아니라면 I/O 서브시스템이 느린 탓이다.

select round(100\*(1-rlsr/rent), 2) "Redo Nowait%"
from (select value rlsr from v$sysstat where name = 'redo log space requests'),
     (select value rent from v$sysstat where name = 'redo entries');

**Buffer Hit%**
\- 디스크 읽기를 수반하지 않고 버퍼 캐시에서 블록 찾기에 성공한 비율

select round(100\*(1-(phyr-phyrd-nvl(phyrdl, 0))/gets), 2) "Buffer Hit%"
from (select value phyr from v$sysstat where name = 'physical reads')
    ,(select value phyrd from v$sysstat where name = 'physical reads direct')
    ,(select value phyrdl from v$sysstat where name = 'physical read direct (lob)')
    ,(select value gets from v$sysstat where name = 'session logical reads');

**Latch Hit%**
\- 래치 경합 없이 첫 번째 시도에서 곧바로 래치를 획득한 비율을 말한다

select found(100\*(1-sum(misses)/sum(gets), 2) "Latch Hit%"
from v$latch;

**Library Hit%**
\- 라이브러리 캐시 히트율

Pin 히트율
select round(100 \* sum(pinhits)/sum(pins), 2) "Library Cache Pin Hit%"
from v$librarycache;

Get 히트율

select round(100 \* sum(gethits)/sum(gets), 2) "Library Cache Get HIt"
from v$librarycache;

**Soft Parse%**
\- 실행계획이 라이브러리 캐시에서 찾아져 하드파싱을 일으키지 않고 SQL을 수행한 비율
\- 이 비율이 낮다면 바인드 변수를 사용하도록 애플리케이션을 개선해야 한다.

select round(100 \* (1-hprs/prse), 2) "Soft Parse%"
from (select value hprs from v$sysstat where name = 'parse count (hard)')
    ,(select value prse from v$sysstat where name = 'parse count (total)');

**Execute to Parse%** 
\- Parse Call 없이 곧바로 SQL을 실행한 비율
\- 애플리케이션 커서 캐싱한 채 반복수핸한 비율, n-Tier에서는 일반적으로 비율이 낮다.

select round((1-prse/exe) \* 100, 2) "Execute to Parse%"
from (select value prse from v$sysstat where name = 'parse count (total)')
    ,(select value exe from v$sysstat where name = 'execute count');

**Parse CPU to Parse Elapsed%**
\- 파싱 총 소요시간 중 CPU time이 차지한 비율. 
\- 파싱에 소요된 시간 중 실제 일을 수행한 시간 비율
\- 이 값이 낮다면 파싱 도중 대기가 많이 발생했음을 알 수 있다.
  - Shared Pool과 라이브러리 캐시에 경합이 많다는 것을 의미
\- 대개 하드 파싱 부하때문에 나타나지만 Soft Parse%가 98%경우도 있다.
  - 이 수치가 50%이어도 Soft Parse%가 98%이라는 건 100개 중 2개만 하드파싱이 발생했다는 이야기이다.
  - 하지만 2개의 하드파싱에 걸린 시간의 합이 나머지 98개를 소프트파싱하는데 걸린 시간과 같아 이 수치가 50%가 되었다.

select decode(prsela, 0, to_number(null)
                    , round(prscpu/prsela \* 100, 2)) "Parse CPU to Parse Elapsed%"
from (select value prsela from v$sysstat where name = 'parse time elapsed')
    ,(select value prscpu from v$sysstat where name = 'parse time cpu');

**%Non-Parse CPU**
\- SQL을 수행하면서 사용한 전체 CPU time 중 파싱 이외의 작업이 차지한 비율. 
\- 이 비율이 낮다면 파싱 과정에서 소비되는 CPU time 비율이 높은 것이므로
  파싱 부하를 줄이도록 애플리케이션을 개선해야 한다.

select decode(tcpu
             ,0, to_number(null)
             ,round(100\*(1-(prscpu/tcpu)), 2)) "%Non-Parse CPU"
from (select value tcpu from v$sysstat where name = 'CPU used by this session')
    ,(select value prscpu from v$sysstat where name = 'parse time cpu');

**In-memory Sort%**
\- 전체 소트 수행 횟수 중에서 In Memory 소트 방식으로 수행한 비율을 말한다.

select decode((srtm + srtd)
              ,0 ,to_number(null)
              ,round(100\*srtm/(srtd + srtm), 2)) "In-Memory Sort %"
from (select value srtm from v$sysstat where name = 'sorts (memory)')
    ,(select value srtd from v$sysstat where name = 'sorts (disk)');

**Memory Usage %**
\- Shared Pool 내에서 현재 사용 중인 메모리 비중을 말한다.

select 100\*(1-sum(decode(name, 'free memory',bytes)) / sum(bytes)) "Memory Usage %"
from v$sgastat
where pool = 'shared pool';

**% SQL with executions>1**
\- 전체 SQL 개수에서 두 번 이상 수행된 SQL이 차지하는 비율
\- 이 비율이 낮다면 조건절에 바인드 변수를 사용하지 않고 literal 상수 값을 이용하는 쿼리의 
  수행빈도가 높다는 것

**% Memory for SQL w/exec>1**
\- 전체 SQL이 차지하는 메모리 중 두 번 이상 수행된 SQL이 차지하는 메모리 비중
\- 이 값이 낮게 나타난다면 조건절에 바인드 변수를 사용하지 않고 Literal 상수 값을 사용하는 쿼리에 의해
  Shared Pool이 낭비되고 있음을 의미한다.
