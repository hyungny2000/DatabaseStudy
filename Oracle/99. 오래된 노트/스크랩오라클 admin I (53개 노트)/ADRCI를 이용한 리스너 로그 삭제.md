PRD2BILLDB02의 /oracle 파일 시스템의 여유가 얼마 없어 확인 해본 결과 리스너 로그(xml)가 30기가를 넘게 차지하고 있었습니다.
따라서 해당 로그를 ADRCI를 이용해 Purge하였습니다.

오라클에서 제공해주는 ADR(Automatic Diagnostic Repository) CI를 이용해서 purge하면 rm으로 지우는것보다 훨씬 깔끔하게 정리할 수 있습니다.

또한 일정 주기마다 관련 로그를 자동으로 삭제합니다. 기본 값은 SHORTP 30일 LONGP 1년 입니다.

SHORTP_POLICY(30일) : TRACE, CDUMP, UTSCDMP, IPS
LONGP_POLICY(1년) : ALERT, INCIDENT, SWEEP, STAGE, HM

ALERT은 보관주기가 1년이므로 수동으로 PURGE 처리해주었습니다.
purge -age 43200 -type CDUMP
※ age는 분단위로 43200 = 30일

\-----------------------------------------------------------------------------------------------------------------------------
\[실제 수행\] - grid 계정에서 수행

\[grid:prd2billdb02:BILLDB2|$ /oracle/app/grid/diag/tnslsnr/prd2billdb02/lsnr_billdb\] adrci

ADRCI: Release 12.1.0.2.0 - Production on Thu Apr 20 11:15:21 2017

Copyright (c) 1982, 2014, Oracle and/or its affiliates.  All rights reserved.

ADR base = "/oracle/app/grid"
adrci>
adrci> show home
ADR Homes:
diag/tnslsnr/prd2billdb02/lsnr_billdb
adrci> show control

ADR Home = /oracle/app/grid/diag/tnslsnr/prd2billdb02/lsnr_billdb:
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
ADRID      SHORTP_POLICY  LONGP_POLICY  LAST_MOD_TIME                     LAST_AUTOPRG_TIME LAST_MANUPRG_TIME                  ADRDIR_VERSION  ADRSCHM_VERSION  ADRSCHMV_SUMMARY  ADRALERT_VERSION  CREATE_TIME                     
\---------- -------------- ------------- --------------------------------- ----------------- ---------------------------------- --------------- ---------------- ----------------- ----------------- ---------------------------------
761272811  720            8760          2016-03-21 10:21:03.662028 +09:00                   2017-04-20 11:20:05.749014 +09:00  1               2                82                1                 2016-03-21 10:21:03.662028 +09:00
1 rows fetched

adrci> purge -age 1440 -type TRACE
\-----------------------------------------------------------------------------------------------------------------------------

또한, ADRCI auto purge의 동작은 MMON에서 처리를 하며 아래와 같은 로직으로 움직입니다.

"인스턴스가 기동되고난 이후 2일째 최초 수행하며 그 이후는 7일마다 수행"
이는 고정로직이며 변경할 수 없으므로 purge 주기를7일 이내로 좁히고 싶다면 crontab 등에 아래 같은 쉘을 만들어 등록해주면 됩니다.

adrci exec="set home <리스너경로→diag/tnslsnr/prd2billdb02/lsnr_billdb>;purge -age 43200 -type ALERT"

로그 보관 주기의 정책이 결정되면 그에 따라서 설정할 필요가 있어보입니다.

※ 참고문서
How To Filter ADRCI 'Show Alert Output By Date and Time\[ID. 1221773.1\]
How To Purge Listener Log.Xml File? \[ID. 816871.1\]
Automatic Diagnostic Cleanup - Auto purge \[ID.1996437.1\]
Retention Policy for ADR \[ID. 564269.1\]
Which Files Are Part Of SHORTP_POLICY And  LONGP_POLICY in ADR? \[ID. 975448.1\]
Is there a way to control Auto_Purge Frequency done by the MMON? \[ID. 1446242.1\]

이상입니다.
