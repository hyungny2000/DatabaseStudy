---
source: https://www.growin.co.kr/single-post/2015/10/02/metadata-lock-info
---
# **_metadata lock info_**

October 2, 2015

|

[DB기술팀](https://www.growin.co.kr/blog/author/DB%EA%B8%B0%EC%88%A0%ED%8C%80)

MariaDB / MySQL에서 DDL 구문을 실행할 때 해당 테이블이 open 되어 있거나, 선행 트랜잭션이 종료가 되지 않았을 경우 그 구문이 Close 될 때까지 DDL 구문 실행을 기다리게 됩니다. 이 때 processlist에서는 Waiting for metadata lock table 상태로 표시됩니다.

이럴 경우에는 대부분은 아래와 같은 방법으로 metadata lock을 유발하는 SQL문을 찾아 낼 수 있습니다.

\* SHOW ENGINE INNODB STATUS 의 TRANSACTION 단락

\* SELECT INNODB_LOCKS.\* FROM INNODB_LOCKS JOIN INNODB_LOCK_WAITS ON (INNODB_LOCKS.LOCK_TRX_ID = INNODB_LOCK_WAITS.BLOCKING_TRX_ID)

하지만, 위 명령어를 실행하더라도 metadata lock을 유발하는 SQL문을 tracking 할 수 없는 상황이 발생할 수 있습니다. 예를 들면, autocommit을 비활성화한 상태에서 커밋을 실행하지 않고 DDL을 실행하게 될 경우, 무엇때문에 metadata lock이 발생했는 지를 알 수 없게 됩니다.

MariaDB 10.0/MySQL 5.6 에서는 metadata lock info라는 별도의 플러그인을 제공하고, 이 플러그인을 통해서 숨겨진 metadata lock을 유발하는 Thread ID와 SQL문을 찾아 낼 수 있습니다.

**MariaDB \[none\] > INSTALL SONAME 'metadata_lock_info';**

**1\. 테이블에서 metadata lock을 발생하는 processlist id 확인**

MariaDB > select \* from information_schema.metadata_lock_info;

+-----------+-------------------------+-----------------+----------------------+--------------+------------+

| THREAD_ID | LOCK_MODE               | LOCK_DURATION   | LOCK_TYPE            | TABLE_SCHEMA | TABLE_NAME |

+-----------+-------------------------+-----------------+----------------------+--------------+------------+

|        29       | MDL_INTENTION_EXCLUSIVE | MDL_STATEMENT   | Global read lock     |              |            |

|        28       | MDL_SHARED_READ         | MDL_TRANSACTION | Table metadata lock  | test         | test6      |

|        29       | MDL_SHARED_UPGRADABLE   | MDL_TRANSACTION | Table metadata lock  | test         | test6      |

|        29       | MDL_INTENTION_EXCLUSIVE | MDL_TRANSACTION | Schema metadata lock | test         |            |

+-----------+-------------------------+-----------------+----------------------+--------------+------------+

위 쿼리를 실행하게 되면 29번 Processlist ID에서 발생한 메타데이터 락을 28번 processlist ID에서 발생시킨 것으로 확인할 수 있습니다.

해당 프로세스 ID를 kill하게 되면 29번에 걸려있던 메타데이터 락은 해제되고 바로 DDL이 실행됩니다.

**2\. 위에서 확인 한 Processlist id로 아래 쿼리를 실행하여 해당 SQL문 확인**

MariaDB > SELECT PCU.THREAD_ID, PCU.EVENT_ID, PCU.SQL_TEXT , PCU,ROWS_AFFECTED FROM

performance_schema.threads TH, performance_schema.events_statements_current PCU

WHERE TH.THREAD_ID=PCU.THREAD_ID AND TH.processlist_id= 28;

+------------------+---------------+------------------------------+-----------------------------+

| THREAD_ID | EVENT_ID  | SQL_TEXT                 | ROWS_AFFECTED  |

+------------------+---------------+------------------------------+-----------------------------+

|       114          |       12         | select \* from test6       |             0                     |

+------------------+---------------+------------------------------+-----------------------------+

1 row in set (0.00 sec)

또한 performance schema를 이용하여 1번에서 확인한 proceslist ID 를 대상으로 가장 최근에 실행한 SQL문 추적이 가능하며, 이를 통해서 메타데이터 락을 유발시킨 트랜잭션 또는 쿼리를 추적할 수 있습니다.

**물론, 가능하다면 DDL은 서비스를 모두 정지시킨 후에 작업을 하는 것이 가장 바람직한 방법입니다~~^^**
