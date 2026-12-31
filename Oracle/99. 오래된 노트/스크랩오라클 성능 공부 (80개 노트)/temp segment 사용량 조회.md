---
source: http://shadow961010.tistory.com/entry/temp-segment-%EC%82%AC%EC%9A%A9%EB%9F%89-%EC%A1%B0%ED%9A%8C
---
SELECT b.tablespace,
          ROUND(((b.blocks\*p.value)/1024/1024),2)||'M' "SIZE",
          a.sid||','||a.serial# SID_SERIAL,
          a.username,
          a.program
FROM   sys.v\_$session a,
         sys.v\_$sort_usage b,
         sys.v\_$parameter p
WHERE p.name  = 'db_block_size'
AND a.saddr = b.session_addr
ORDER BY b.tablespace, b.blocks
TABLESPACE                      SIZE
\------------------------------- -----------------------------------------
SID_SERIAL USERNAME
\---------- ------------------------------
PROGRAM
\------------------------------------------------
TEMP                            292M
145,7      SCOTT
[sqlplus@localhost.localdomain](http://shadow961010.tistory.com/entry/temp-segment-%EC%82%AC%EC%9A%A9%EB%9F%89-%EC%A1%B0%ED%9A%8C?category=260042mailto:sqlplus@localhost.localdomain) (TNS V1-V3)
