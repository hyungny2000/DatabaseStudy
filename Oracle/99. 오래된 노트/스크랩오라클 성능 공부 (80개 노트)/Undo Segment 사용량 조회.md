---
source: http://shadow961010.tistory.com/entry/Undo-Segment-%EC%82%AC%EC%9A%A9%EB%9F%89-%EC%A1%B0%ED%9A%8C
---
 SELECT TO_CHAR(s.sid)||',' ||TO_CHAR(s.serial#) sid_serial,
         NVL(s.username, 'None') orauser,
         s.program,
         r.name undoseg,
         t.used_ublk \* TO_NUMBER(x.value)/1024||'K' "Undo"
FROM   sys.v\_$rollname    r,
        sys.v\_$session     s,
        sys.v\_$transaction t,
        sys.v\_$parameter   x
WHERE s.taddr = t.addr
AND r.usn   = t.xidusn(+)
AND x.name  = 'db_block_size'
SID_SERIAL ORAUSER    PROGRAM
\---------- ---------- ------------------------------------------------
UNDOSEG                        Undo
\------------------------------ -----------------------------------------
145,7      SCOTT      [sqlplus@localhost.localdomain](http://shadow961010.tistory.com/entry/Undo-Segment-%EC%82%AC%EC%9A%A9%EB%9F%89-%EC%A1%B0%ED%9A%8Cmailto:sqlplus@localhost.localdomain) (TNS V1-V3)
\_SYSSMU10$                     8K
