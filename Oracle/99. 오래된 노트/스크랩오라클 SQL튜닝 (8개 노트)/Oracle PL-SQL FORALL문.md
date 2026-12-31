---
source: http://deviant86.tistory.com/464
---
**1\. FORALL문**
FORALL은 SQL엔진에 내용을 보내기 전에 하나 또는 그 이상의 컬렉션의 모든 요소를 SQL문장에 대량 바인드하게 PL/SQL실행 엔진에 알려준다.
 
PL/SQL과 SQL 엔진 사이에 제어의 이전을 문맥전환(context switch)이라고 부른다. 전환될 때마다 추가적인 오버헤드가 있으며 전환이 많이 일어나고 성능이 저하되는 경우가 많이 있다.
다중 문맥 전환을 하나의 전환으로 함께 통합하여 성능을 향상 시켰으며 이 기능 중 하나가 FORALL이다.

대량 바인드되고 SQL에 넘겨질때 각 인덱스 번호에 대해 문장을 한번씩 실행시킨다. 즉, 동일한 SQL문이 실행되나 문맥전환을 최소화하며 동일한 방식으로 모두 수행된다.

  **1.1 문법**
반복 체계를 포함하지만 FOR루프는 아니다.

**FORALL** index_row **IN** lower_bound ... upper_bound
  sql_statement; 

index_row - FORALL이 반복하는 지정된 컬렉션
lower_bound/upper_bound - 연산의 시작과 끝 인덱스 번호(행이나 컬렉션 요소)
sql_statement - 각 컬렉션 요소에 수행되는 SQL문

**FORALL문 사용 규칙**
\- FORALL문의 바디는 단일 DML문이어야 한다.
\- DML문은 FORALL문에 있는 index_row 변수에 의해 인덱스되는 컬렉션 요소를 참조해야한다.(index_row 변수의 범위는 FORALL문으로만 제한)
\- index_row에 대한 변수를 선언하지 않는다. PL/SQL 엔진이 PLS_INTEGER로 암시적으로 선언한다.
\- 상위와 하위 경계는 SQL문에서 참조되는 컬렉션에 유효한 범위의 연속되는 인덱스 번호를 지정해야 한다.

ex) 기본 FORALL 예제

CREATE OR REPLACE PROCEDURE order_books(
  isbn_in IN name_varray,
  new_count_in IN number_varray)
IS
BEGIN
  FORALL indx IN isbn_in.FIRST .. isbn_in.LAST
    UPDATE books
    SET page_count = new_count_in(indx)
    WHERE isbn = isbn_in(indx);
END;

ex) **하나 이상의 컬렉션을 참조하는 FORALL문**

**FORALL** indx **IN** denial.FIRST .. denial.LAST
  INSERT INTO health_coverage
    VAUES (denial(indx), patient_name(indx), illnesses); 

ex) 독립된 delete문 정보를 검색하기 위해 **FORALL문에서 RETURNING절을 이용**
FORALL에서 RETURNING절은 BULK COLLECT INTO(질의에 대해 대응되는 '대량' 연산)을 사용해야 한다.
CREATE OR REPLACE FUNCTION remove_emps_by_dept(deptlist dlist_t)
  RETURN enolist_t
IS
  enolist enolist_t;
BEGIN
  **FORALL** aDept IN deptlist.FIRST .. deptlist.LAST
    DELETE FROM emp WHERE deptno IN deptlist(aDept)
      **RETURNING** empno **BULK COLLECT INTO** enolist;
  RETURN enolist;
END;  
  **1.2 FORALL에 대한 커서 속성**FORALL 내에서 수행된 DML연산에 관한 정보를 얻기 위해 실행 후 커서 속성을 이용할 수 있다. 오라클은 대량의 DML문의 결과에 대해 좀 더 세분화된 정보를 주기위해 추가 속성인 %BULK_ROWCOUNT를 제공한다.

|     |     |
| --- | --- |
| **이름** | **설명** |
| SQL%FOUND | 마지막 SQL문의 실행에서 하나 또는 그 이상의 행들을 수정하였으면 TRUE가 반환 |
| SQL%NOTFOUND | 마지막 SQL문의 실행에서 수정한 행이 없으면 TRUE 반환 |
| SQL%ROWCOUNT | 마지막 문이 아닌 모든 SQL문의 실행으로 처리된 행의 총 수를 반환 |
| SQL%ISOPEN | 항상 FALSE를 반환하고 사용되지 않아야 한다 |
| SQL%BULK_ROWCOUNT | FORALL을 통해 대응되는 각 SQL문에 의해 처리된 행의 수를 알려주는 컬렉션을 반환. (%BULK_ROWCOUNT(i)DL 0이면 %FOUND와 %NOTFOUND는 각각 FALSE와 TURE가 된다) |

ex) **%BULK_ROWCOUNT 사용 예**
DECLARE
  TYPE isbn_list IS TABLE OF VARCHAR2(13);
  my_books isbn_list := isbn_list(
'1-56592-375-8', '0-596-00121-5', '1-56592-849-0',
'1-56592-335-9', '1-56592-674-9', '1-56592-675-7',
'0-596-00180-0', '1-56592-457-6' );
BEGIN
  FORALL book_index IN my_books.FIRST..my_books.LAST
    UPDATE books
    SET page_count
    WHERE isbn = my_books(book_index);

  --예상되는 책의 총 수를 업데이트하였는가?
  IF SQL%ROWCOUNT != 8
  THEN
    DBMS_OUTPUT.PUT_LINE('We are missing a book!');
  END IF;

  --4번째 UPDATE문이 어떠한 행을 변경했는가?
  IF SQL%BULK_ROWCOUNT(4) = 0
  THEN
    DBMS_OUTPUT.PUT_LINE('What happened to Oracle PL/SQL Programming?');
  END IF;
END; 

**FORALL에서 ROLLBACK**
FORALL문의 DML중 하나가 실패하면 다음과 같이 진행된다.
\- FORALL문은 실행을 멈춘다.
\- 실행되는 DML문은 문장이 실행되기 전에 PL/SQL엔진이 표시한 암시적 세이브포인트까지 롤백한다.
\- 이미 오류없이 실행된 FORALL문에 있는 이전의 DML연산은 롤백되지 않는다.

**FORALL에서 SAVE EXCEPTIONS**
FORALL문 내부에서 SAVE EXCEPTOINS절을 사용할 수 있다. 이 절이 포함되면 오류가 발생해도 프로세싱이 지속된다. 이때 오라클은 예외를 저장하며 DML문이 완료되면 ORA-24381 예외가 발생한다. 예외 절에서 예외 정보를 얻기 위해 **SQL%BULK_EXCEPTIONS** 의사 컬렉션을 액세스 할 수 있다.

CREATE OR REPLACE PROCEDURE bulk_exceptions(
  whr_in IN VARCHAR2 := NULL)
IS
  TYPE namelist_t IS TABLE OF VARCHAR2(100);
  enames_with_errors namelist_t := --Max of 10 characters in emp.
      namelist_t('LITTLE', 'BIGBIGGERBIGGEST', 'SMITHIE', '');
  bulk_errors EXCEPTION;
  PRAGMA EXCEPTION_INIT (bulk_errors, -24381);
BEGIN
  FORALL indx IN enames_with_errors.FIRST..enames_with_errors.LAST
    SAVE EXCEPTIONS
    EXECUTE IMMEDIATE
      'UPDATE emp SET ename = :newname'
      USING enames_with_errors(indx);
EXCEPTION
  WHEN bulk_errors
  THEN
    FOR indx IN 1 .. SQL%BULK_EXCEPTIONS.COUNT  
   -- 정의된 행의 수를 확인하기 위해 COUNT메소드를 호출 할 수 있으나
   -- FIRST,LAST같은 다른 메소드는 호출할 수 없다.
    LOOP
      DBMS_OUTPUT.PUT_LINE('Error '|| indx || ' occurred during ' ||
                             'iteration ' || SQL%BULK_EXCEPTIONS(indx).ERROR_INDEX));
      DBMS_OUTPUT.PUT_LINE('Oracle error is ' ||      
                              SQLERRM(-1\*SQL%BULK_EXCEPTIONS(indx).ERROR_CODE));
  -- error_code 필드는 발생된 예외 오류 수를 반환하며
  -- 이는 양의 정수로 저장되므로 SQLERRM으로 넘겨주기 전에 -1을 곱해야한다.
    END LOOP;
END;

\=> 결과
SQL> exec bulk_exceptions
Error 1 occurred during iteration 2 updating name to BIGBIGGERBIGGEST
Oracle error is ORA-01401: inserted value too large for column

Error 2 occurred during iteration 3 updating name to 
Oracle error is ORA-01407: cannot update ( ) to NULL 
두가지 예외가 발생되며 첫번째 예외로 중단되지 않고 세번째 목록을 작성하면서 계속진행된다.

sns신고
[저작자표시비영리변경금지](http://creativecommons.org/licenses/by-nc-nd/4.0/deed.ko)
