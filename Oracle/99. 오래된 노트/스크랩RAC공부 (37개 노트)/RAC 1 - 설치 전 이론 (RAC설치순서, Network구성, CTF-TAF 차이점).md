---
source: http://dinggur.tistory.com/207
---
1\. RAC의 구조

![[1429A9474F58D2330D73CB.png|720]]

**OPS**

O racle 오라클

P arallel 병렬     → 8i

S erver 서버

단점 : 낭비가 심함 (오류 없을시 standby가 논다)

              핵심 : 데이터의 동기화

                      **↓**  개선

                  **RAC**

           (Real Application Cluster)

2\. RAC 설치 순서
![[1529A9474F58D2330EFD57.png|720]]

**RAC 설치 순서**

1\. clusterware 설치 → 패치

↓

2\. 엔진설치 → 패치

↓

3\. 네트워크 설정

↓

4\. ASM 설치 → 패치

↓ (Raw device로 설치시 생략)

5\. DBCA

※ 참고

패치는 한파일로 함 (패치시 경로 설정만 잘해주면 된다.)

※ **Clusterware** 설치하면 **CRS** 설치됨 -10g 

CRS : 사용자 수를 적절히 배분하는 프로그램. 노드1에서 작업중 장애나면 노드2로 옮겨서 계속 수행한다.

 

Network 설정

 : 머신당 IP가 3개필요

 : 물리적 랜카드 2개

   (관리&외부용 + 내부용)

Public : 관리용

Private : #1↔#2 간 통신(정보교환)용

            interconnect

Virtual IP : 서비스용

              각 노드마다의 IP

※ Public과 VIP는 일반적으로 같은대역사용

(끝자리만 다름) 

3\. 노드1, 노드2 시간 동기화 및
    노드2 생성과정중 셋팅참고사항
![[1729A9474F58D2340F3CF2.png|720]]

※ 노드 1, 2의 시간을 맞춰야 서로 공유가능

\# rdate -s time.bora.net  (양쪽모두 실행)

※ 노드는 두개지만 DB 이름은 rac로 줘야함
※ 참고 : VMware에서 RAC2 설치과정 중..
VMware에서 rac1 에서 rac2 로 복사후

처음 rac2 켤때... 파란화면뜬다(랜카드설정). 기존 rac1의 설정은 초기화 해주고(삭제2번) 다시 설정해준다(설정2번후 자동설정사용체크)

4\. CTF 와 TAF의 차이점
![[1729A9474F58D2351018BF.png|720]]

**CTF  : 신규접속자**

\- 한쪽 Instance 가 장애가 나더라도  자동으로 다른 Instance로 접속할  수 있게 함
\- RAC 설치시 기본으로 됨
**TAF  : 기존접속자**
\- 기존 접속자를 넘겨주는 기술
\- 별도로 설정해야 사용가능 

<http://dinggur.tistory.com/toolbar/popup/abuseReport/?entryId=207>

- [[#|카카오스토리]]

- [[#|트위터]]
- [[#|페이스북]]

#### '[Oracle](http://dinggur.tistory.com/category/Oracle) > [Oracle - RAC](http://dinggur.tistory.com/category/Oracle/Oracle%20-%20RAC)' 카테고리의 다른 글

|     |     |
| :--- | ---: |
| [RAC - 백업 및 복구 (간단Ver. Cold backup 및 복구)](http://dinggur.tistory.com/215)  (0) | 2012.03.09 |
| [RAC - Archive log mode 로 변경하기](http://dinggur.tistory.com/214)  (0) | 2012.03.08 |
| [RAC - VMware 환경, RAC 모드일때 디스크 추가하기](http://dinggur.tistory.com/213)  (1) | 2012.03.08 |
| [RAC 3 - RAC 구성 완료 후 테스트 하기](http://dinggur.tistory.com/212)  (1) | 2012.03.07 |
| [RAC 2 - RAC 구성하기 (패치 및 에러조치)](http://dinggur.tistory.com/211)  (0) | 2012.03.06 |
| [RAC 1 - 설치 전 이론 (RAC설치순서, Network구성, CTF/TAF 차이점)](http://dinggur.tistory.com/207)  (1) | 2012.03.02 |
