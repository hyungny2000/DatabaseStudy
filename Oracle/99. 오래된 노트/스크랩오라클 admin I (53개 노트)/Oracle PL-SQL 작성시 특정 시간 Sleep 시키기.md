---
source: http://fdsblog.tistory.com/entry/Oracle-PLSQL-%EC%9E%91%EC%84%B1%EC%8B%9C-%ED%8A%B9%EC%A0%95-%EC%8B%9C%EA%B0%84-Sleep-%EC%8B%9C%ED%82%A4%EA%B8%B0
---
가끔 PL/SQL를 작성하다 보면 특정 시간 만큼 Sleep 하기를 원할 경우가 있습니다.

dbms_lock Package를 사용하면 간단하게 처리할 수가 있다.

혹 일반 user가 execute 권한이 없을 경우 SYS user로 접속하여 권한 부여하여야 한다.

SQL> grant execute on dbms_lock to public;
권한이 부여되었습니다.
  1  declare
  2    tmp  varchar2(10);
  3  begin
  4   tmp := to_char(sysdate, ′hh24:mi:ss′);
  5   dbms_output.put_line(tmp);
  6  dbms_lock.sleep(5);
  7   tmp := to_char(sysdate, ′hh24:mi:ss′);
  8   dbms_output.put_line(tmp);
  9\* end;

SQL> /
16:51:00
16:51:05
PL/SQL 처리가 정상적으로 완료되었습니다.

<http://fdsblog.tistory.com/toolbar/popup/abuseReport/?entryId=30>
