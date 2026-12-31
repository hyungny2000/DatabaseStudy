---
source: http://geeyoming.tistory.com/3
---
# 기요밍의 게임&IT 이야기!!

* * *

**▣ ORA-30036: unable to extend segment by 8 in undo tablespace**

해당 에러는 Undo TableSpace가 부족해서 발생하는 에러이다.

아마 대부분의 경우는 Rollback Segment가 부족해서 발생하는 에러일 것이다.

Oracle 9i 이상부터는 Undo TableSpace를 AUM에서 관리 하기 때문에, Rollback Segment관련 문제들이 종종 발생 한다.

해당 에러의 해결 방법은 2가지가 있다.

**Undo TableSpace 재생성(확대)**

**2\. Update/Insert/Delete등의 로직 수정(작은 단위로 잘라서 처리)**

이 두가지 방법 중, 두번 째 방법을 추천 한다.

그 이유는 일회성 작업 이라면, Undo TableSpace를 늘려주는 것만으로 해결이 될 것 같지만..

대용량 작업을 하게 되면 DB에 무리도 주게되고, 만약 실제 운영 중인 서버라면 Undo TableSpace를 늘리는데 몇주 또는 한달 이상이 걸리 수도 있기 때문이다.

그리고 1회성 작업을 위해 TableSpace를 늘리는 것은 자원 낭비가 될수도 있다.

게다가 서버 로직상 드물지만 다시 대용량 작업이 이루워 질 수 있다면, 다음에 동일한 에러가 또 발생 하거나 성능상 이슈가 발생할 수 있으니 로직 수정을 통해 몇만건 또는 몇십만건 단위로 잘라서 처리하도록 하는게 좋다.

필자는 1회성 작업으로 500만건 이상의 데이터를 Delete 하다 해당 에러가 발생 했으며, 50만건씩 나눠서 Delete 하도록 로직을 수정해 해당 작업을 마무리 했다.
