login as: oracle
Using keyboard-interactive authentication.
Password:
Last login: Mon Apr  3 19:51:11 2017 from 10.222.111.2
Oracle Corporation      SunOS 5.11      11.3    November 2016

                Product          Characterset
                =============================
                1. BILLDB1        KO16MSWIN949
                2. MIGBILL1       KO16MSWIN949

Select >
2
selected MIGBILL1
\[oracle:billdb01:MIGBILL1|$ /export/home/oracle\] export TMOUT=0
\[oracle:billdb01:MIGBILL1|$ /export/home/oracle\] srvctl config database -d BILLDB
PRCD-1120 : The resource for database BILLDB could not be found.
PRCR-1001 : Resource ora.billdb.db does not exist
\[oracle:billdb01:MIGBILL1|$ /export/home/oracle\] srvctl config database -d MIGBILL
Database unique name: MIGBILL
Database name:
Oracle home: /oracle/app/oracle/product/12.1.0
Oracle user: oracle
Spfile: +BMIG_SDATA/MIGBILL/PARAMETERFILE/spfile.380.940090213
Password file:
Domain:
Start options: open
Stop options: immediate
Database role: PRIMARY
Management policy: AUTOMATIC
Server pools:
Disk Groups: BMIG_REDO,BMIG_SDATA,BMIG_STAG,BMIG_UDATA,BMIG_TEMP
Mount point paths:
Services:
Type: RAC
Start concurrency:
Stop concurrency:
OSDBA group: dba
OSOPER group: dba
Database instances: MIGBILL1,MIGBILL2,MIGBILL3,MIGBILL4
Configured nodes: billdb01,billdb02,billdb03,billdb04
Database is administrator managed
\[oracle:billdb01:MIGBILL1|$ /export/home/oracle\] su - grid
Password:
Oracle Corporation      SunOS 5.11      11.3    November 2016
\[grid:billdb01:+ASM1|$ /export/home/grid\] kfod disks=all status=true ds=true
\--------------------------------------------------------------------------------
 Disk          Size Header    Path                                     Disk Group   User     Group   
\================================================================================
   1:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001075d0s1 BMIG_SDATA   grid     dba     
   2:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001076d0s1 BMIG_SDATA   grid     dba     
   3:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001077d0s1 BMIG_SDATA   grid     dba     
   4:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001078d0s1 BMIG_SDATA   grid     dba     
   5:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001079d0s1 BMIG_SDATA   grid     dba     
   6:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000107Ad0s1 BMIG_SDATA   grid     dba     
   7:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000107Bd0s1 BMIG_SDATA   grid     dba     
   8:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000107Cd0s1 BMIG_SDATA   grid     dba     
   9:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000107Dd0s1 BMIG_SDATA   grid     dba     
  10:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000107Ed0s1 BMIG_SDATA   grid     dba     
  11:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000107Fd0s1 BMIG_SDATA   grid     dba     
  12:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001080d0s1 BMIG_SDATA   grid     dba     
  13:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001081d0s1 BMIG_SDATA   grid     dba     
  14:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001082d0s1 BMIG_SDATA   grid     dba     
  15:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001083d0s1 BMIG_SDATA   grid     dba     
  16:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001084d0s1 BMIG_SDATA   grid     dba     
  17:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001085d0s1 BMIG_SDATA   grid     dba     
  18:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001086d0s1 BMIG_SDATA   grid     dba     
  19:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001087d0s1 BMIG_SDATA   grid     dba     
  20:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001088d0s1 BMIG_SDATA   grid     dba     
  21:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001089d0s1 BMIG_SDATA   grid     dba     
  22:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000108Ad0s1 BMIG_SDATA   grid     dba     
  23:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000108Bd0s1 BMIG_SDATA   grid     dba     
  24:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000108Cd0s1 BMIG_SDATA   grid     dba     
  25:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000108Dd0s1 BMIG_SDATA   grid     dba     
  26:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000108Ed0s1 BMIG_SDATA   grid     dba     
  27:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000108Fd0s1 BMIG_SDATA   grid     dba     
  28:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001090d0s1 BMIG_SDATA   grid     dba     
  29:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001091d0s1 BMIG_SDATA   grid     dba     
  30:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001092d0s1 BMIG_SDATA   grid     dba     
  31:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001093d0s1 BMIG_SDATA   grid     dba     
  32:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001094d0s1 BMIG_SDATA   grid     dba     
  33:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001095d0s1 BMIG_SDATA   grid     dba     
  34:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001096d0s1 BMIG_SDATA   grid     dba     
  35:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001097d0s1 BMIG_SDATA   grid     dba     
  36:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001098d0s1 BMIG_SDATA   grid     dba     
  37:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001099d0s1 BMIG_SDATA   grid     dba     
  38:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000109Ad0s1 BMIG_SDATA   grid     dba     
  39:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000109Bd0s1 BMIG_SDATA   grid     dba     
  40:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000109Cd0s1 BMIG_SDATA   grid     dba     
  41:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000109Dd0s1 BMIG_SDATA   grid     dba     
  42:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000109Ed0s1 BMIG_SDATA   grid     dba     
  43:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000109Fd0s1 BMIG_SDATA   grid     dba     
  44:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A0d0s1 BMIG_SDATA   grid     dba     
  45:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A1d0s1 BMIG_SDATA   grid     dba     
  46:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A2d0s1 BMIG_SDATA   grid     dba     
  47:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A3d0s1 BMIG_SDATA   grid     dba     
  48:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A4d0s1 BMIG_SDATA   grid     dba     
  49:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A5d0s1 BMIG_SDATA   grid     dba     
  50:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A6d0s1 BMIG_SDATA   grid     dba     
  51:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A7d0s1 BMIG_SDATA   grid     dba     
  52:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A8d0s1 BMIG_SDATA   grid     dba     
  53:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010A9d0s1 BMIG_SDATA   grid     dba     
  54:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010AAd0s1 BMIG_SDATA   grid     dba     
  55:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010ABd0s1 BMIG_SDATA   grid     dba     
  56:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010ACd0s1 BMIG_SDATA   grid     dba     
  57:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010ADd0s1 BMIG_SDATA   grid     dba     
  58:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010AEd0s1 BMIG_UDATA   grid     dba     
  59:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010AFd0s1 BMIG_UDATA   grid     dba     
  60:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B0d0s1 BMIG_UDATA   grid     dba     
  61:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B1d0s1 BMIG_UDATA   grid     dba     
  62:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B2d0s1 BMIG_UDATA   grid     dba     
  63:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B3d0s1 BMIG_UDATA   grid     dba     
  64:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B4d0s1 BMIG_UDATA   grid     dba     
  65:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B5d0s1 BMIG_UDATA   grid     dba     
  66:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B6d0s1 BMIG_UDATA   grid     dba     
  67:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B7d0s1 BMIG_UDATA   grid     dba     
  68:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B8d0s1 BMIG_UDATA   grid     dba     
  69:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010B9d0s1 BMIG_UDATA   grid     dba     
  70:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010BAd0s1 BMIG_UDATA   grid     dba     
  71:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010BBd0s1 BMIG_UDATA   grid     dba     
  72:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010BCd0s1 BMIG_UDATA   grid     dba     
  73:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010BDd0s1 BMIG_UDATA   grid     dba     
  74:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010BEd0s1 BMIG_UDATA   grid     dba     
  75:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010BFd0s1 BMIG_UDATA   grid     dba     
  76:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C0d0s1 BMIG_UDATA   grid     dba     
  77:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C1d0s1 BMIG_UDATA   grid     dba     
  78:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C2d0s1 BMIG_UDATA   grid     dba     
  79:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C3d0s1 BMIG_UDATA   grid     dba     
  80:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C4d0s1 BMIG_UDATA   grid     dba     
  81:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C5d0s1 BMIG_UDATA   grid     dba     
  82:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C6d0s1 BMIG_UDATA   grid     dba     
  83:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C7d0s1 BMIG_UDATA   grid     dba     
  84:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C8d0s1 BMIG_UDATA   grid     dba     
  85:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010C9d0s1 BMIG_UDATA   grid     dba     
  86:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010CAd0s1 BMIG_UDATA   grid     dba     
  87:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010CBd0s1 BMIG_UDATA   grid     dba     
  88:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010CCd0s1 BMIG_UDATA   grid     dba     
  89:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010CDd0s1 BMIG_UDATA   grid     dba     
  90:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010CEd0s1 BMIG_UDATA   grid     dba     
  91:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010CFd0s1 BMIG_UDATA   grid     dba     
  92:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D0d0s1 BMIG_UDATA   grid     dba     
  93:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D1d0s1 BMIG_UDATA   grid     dba     
  94:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D2d0s1 BMIG_UDATA   grid     dba     
  95:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D3d0s1 BMIG_UDATA   grid     dba     
  96:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D4d0s1 BMIG_UDATA   grid     dba     
  97:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D5d0s1 BMIG_UDATA   grid     dba     
  98:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D6d0s1 BMIG_UDATA   grid     dba     
  99:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D7d0s1 BMIG_UDATA   grid     dba     
 100:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D8d0s1 BMIG_UDATA   grid     dba     
 101:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010D9d0s1 BMIG_UDATA   grid     dba     
 102:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010DAd0s1 BMIG_UDATA   grid     dba     
 103:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010DBd0s1 BMIG_UDATA   grid     dba     
 104:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010DCd0s1 BMIG_UDATA   grid     dba     
 105:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010DDd0s1 BMIG_UDATA   grid     dba     
 106:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010DEd0s1 BMIG_UDATA   grid     dba     
 107:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010DFd0s1 BMIG_UDATA   grid     dba     
 108:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E0d0s1 BMIG_UDATA   grid     dba     
 109:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E1d0s1 BMIG_UDATA   grid     dba     
 110:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E2d0s1 BMIG_UDATA   grid     dba     
 111:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E3d0s1 BMIG_UDATA   grid     dba     
 112:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E4d0s1 BMIG_UDATA   grid     dba     
 113:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E5d0s1 BMIG_UDATA   grid     dba     
 114:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E6d0s1 BMIG_UDATA   grid     dba     
 115:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E7d0s1 BMIG_UDATA   grid     dba     
 116:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E8d0s1 BMIG_TEMP    grid     dba     
 117:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010E9d0s1 BMIG_TEMP    grid     dba     
 118:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010EAd0s1 BMIG_TEMP    grid     dba     
 119:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010EBd0s1 BMIG_TEMP    grid     dba     
 120:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010ECd0s1 BMIG_TEMP    grid     dba     
 121:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010EDd0s1 BMIG_TEMP    grid     dba     
 122:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010EEd0s1 BMIG_TEMP    grid     dba     
 123:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010EFd0s1 BMIG_TEMP    grid     dba     
 124:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F0d0s1 BMIG_TEMP    grid     dba     
 125:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F1d0s1 BMIG_TEMP    grid     dba     
 126:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F2d0s1 BMIG_TEMP    grid     dba     
 127:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F3d0s1 BMIG_TEMP    grid     dba     
 128:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F4d0s1 BMIG_TEMP    grid     dba     
 129:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F5d0s1 BMIG_TEMP    grid     dba     
 130:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F6d0s1 BMIG_TEMP    grid     dba     
 131:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F7d0s1 BMIG_UDATA   grid     dba     
 132:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F8d0s1 BMIG_UDATA   grid     dba     
 133:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010F9d0s1 BMIG_UDATA   grid     dba     
 134:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010FAd0s1 BMIG_UDATA   grid     dba     
 135:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF000010FBd0s1 BMIG_UDATA   grid     dba     
 136:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF000010FCd0s1 #            grid     dba     
 137:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF000010FDd0s1 #            grid     dba     
 138:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF000010FEd0s1 #            grid     dba     
 139:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF000010FFd0s1 #            grid     dba     
 140:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001100d0s1 #            grid     dba     
 141:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001101d0s1 #            grid     dba     
 142:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001102d0s1 #            grid     dba     
 143:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001103d0s1 #            grid     dba     
 144:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001104d0s1 #            grid     dba     
 145:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001105d0s1 #            grid     dba     
 146:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001106d0s1 #            grid     dba     
 147:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001107d0s1 #            grid     dba     
 148:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001108d0s1 #            grid     dba     
 149:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001109d0s1 #            grid     dba     
 150:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF0000110Ad0s1 #            grid     dba     
 151:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF0000110Bd0s1 #            grid     dba     
 152:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF0000110Cd0s1 #            grid     dba     
 153:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF0000110Dd0s1 #            grid     dba     
 154:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF0000110Ed0s1 #            grid     dba     
 155:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF0000110Fd0s1 #            grid     dba     
 156:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001110d0s1 #            grid     dba     
 157:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001111d0s1 #            grid     dba     
 158:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001112d0s1 #            grid     dba     
 159:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001113d0s1 #            grid     dba     
 160:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001114d0s1 #            grid     dba     
 161:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001115d0s1 #            grid     dba     
 162:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001116d0s1 #            grid     dba     
 163:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001117d0s1 INV_UDATA    grid     dba     
 164:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001118d0s1 INV_UDATA    grid     dba     
 165:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001119d0s1 INV_UDATA    grid     dba     
 166:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000111Ad0s1 INV_UDATA    grid     dba     
 167:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000111Bd0s1 INV_UDATA    grid     dba     
 168:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000111Cd0s1 INV_UDATA    grid     dba     
 169:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000111Dd0s1 INV_UDATA    grid     dba     
 170:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000111Ed0s1 INV_UDATA    grid     dba     
 171:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000111Fd0s1 INV_UDATA    grid     dba     
 172:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001120d0s1 INV_UDATA    grid     dba     
 173:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001121d0s1 INV_UDATA    grid     dba     
 174:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001122d0s1 INV_UDATA    grid     dba     
 175:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001123d0s1 INV_UDATA    grid     dba     
 176:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001124d0s1 INV_UDATA    grid     dba     
 177:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001125d0s1 INV_UDATA    grid     dba     
 178:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001126d0s1 INV_UDATA    grid     dba     
 179:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001127d0s1 INV_UDATA    grid     dba     
 180:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001128d0s1 INV_UDATA    grid     dba     
 181:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001129d0s1 INV_UDATA    grid     dba     
 182:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000112Ad0s1 INV_UDATA    grid     dba     
 183:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000112Bd0s1 INV_UDATA    grid     dba     
 184:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000112Cd0s1 INV_UDATA    grid     dba     
 185:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000112Dd0s1 INV_UDATA    grid     dba     
 186:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000112Ed0s1 INV_UDATA    grid     dba     
 187:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000112Fd0s1 INV_UDATA    grid     dba     
 188:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001130d0s1 INV_UDATA    grid     dba     
 189:     409575 Mb CANDIDATE /dev/rdsk/c0t60060E8007C8CF000030C8CF00001131d0s1 #            grid     dba     
 190:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001132d0s1 BILL_FRA     grid     dba     
 191:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001133d0s1 BILL_FRA     grid     dba     
 192:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001134d0s1 BILL_FRA     grid     dba     
 193:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001135d0s1 BILL_FRA     grid     dba     
 194:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001136d0s1 BILL_FRA     grid     dba     
 195:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001137d0s1 BILL_FRA     grid     dba     
 196:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001138d0s1 BILL_FRA     grid     dba     
 197:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001139d0s1 BILL_FRA     grid     dba     
 198:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000113Ad0s1 BILL_FRA     grid     dba     
 199:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000113Bd0s1 BILL_FRA     grid     dba     
 200:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000113Cd0s1 BILL_FRA     grid     dba     
 201:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000113Dd0s1 BILL_FRA     grid     dba     
 202:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000113Ed0s1 BILL_FRA     grid     dba     
 203:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000113Fd0s1 BILL_FRA     grid     dba     
 204:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001140d0s1 BILL_FRA     grid     dba     
 205:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001141d0s1 BILL_FRA     grid     dba     
 206:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001142d0s1 BILL_FRA     grid     dba     
 207:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001143d0s1 BILL_FRA     grid     dba     
 208:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001144d0s1 BILL_FRA     grid     dba     
 209:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001145d0s1 BILL_FRA     grid     dba     
 210:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001146d0s1 BILL_FRA     grid     dba     
 211:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001147d0s1 BILL_FRA     grid     dba     
 212:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001148d0s1 BILL_FRA     grid     dba     
 213:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001149d0s1 BILL_FRA     grid     dba     
 214:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000114Ad0s1 BILL_FRA     grid     dba     
 215:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000114Bd0s1 BILL_FRA     grid     dba     
 216:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000114Cd0s1 BILL_FRA     grid     dba     
 217:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000114Dd0s1 BILL_FRA     grid     dba     
 218:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000114Ed0s1 BILL_FRA     grid     dba     
 219:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000114Fd0s1 BILL_FRA     grid     dba     
 220:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001150d0s1 BILL_FRA     grid     dba     
 221:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001151d0s1 BILL_FRA     grid     dba     
 222:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001152d0s1 BILL_FRA     grid     dba     
 223:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001153d0s1 BILL_FRA     grid     dba     
 224:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001154d0s1 BILL_FRA     grid     dba     
 225:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001155d0s1 BILL_FRA     grid     dba     
 226:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001156d0s1 BILL_FRA     grid     dba     
 227:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001157d0s1 BILL_FRA     grid     dba     
 228:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001158d0s1 BILL_FRA     grid     dba     
 229:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001159d0s1 BILL_FRA     grid     dba     
 230:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000115Ad0s1 BILL_FRA     grid     dba     
 231:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000115Bd0s1 BILL_FRA     grid     dba     
 232:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000115Cd0s1 BILL_FRA     grid     dba     
 233:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000115Dd0s1 BILL_FRA     grid     dba     
 234:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000115Ed0s1 BILL_FRA     grid     dba     
 235:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000115Fd0s1 BILL_FRA     grid     dba     
 236:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001160d0s1 BILL_FRA     grid     dba     
 237:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001161d0s1 BILL_FRA     grid     dba     
 238:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001162d0s1 BILL_FRA     grid     dba     
 239:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001163d0s1 BILL_FRA     grid     dba     
 240:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001164d0s1 BILL_FRA     grid     dba     
 241:      51187 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001165d0s1 BILL_FRA     grid     dba     
 242:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001166d0s1 BMIG_REDO    grid     dba     
 243:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001167d0s1 BMIG_REDO    grid     dba     
 244:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001168d0s1 BMIG_REDO    grid     dba     
 245:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001169d0s1 BMIG_REDO    grid     dba     
 246:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000116Ad0s1 BMIG_REDO    grid     dba     
 247:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000116Bd0s1 BMIG_REDO    grid     dba     
 248:      10226 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000116Cd0s1 BMIG_REDO    grid     dba     
 249:       5107 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001638d0s1 BILL_OCRV    grid     dba     
 250:       5107 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF00001639d0s1 BILL_OCRV    grid     dba     
 251:       5107 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000163Ad0s1 BILL_OCRV    grid     dba     
 252:       5107 Mb MEMBER    /dev/rdsk/c0t60060E8007C8CF000030C8CF0000163Bd0s1 BILL_OCRV    grid     dba     
 253:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010F8d0s1 BMIG_STAG    grid     dba     
 254:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010F9d0s1 BMIG_STAG    grid     dba     
 255:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010FAd0s1 BMIG_STAG    grid     dba     
 256:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010FBd0s1 BMIG_STAG    grid     dba     
 257:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010FCd0s1 BMIG_STAG    grid     dba     
 258:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010FDd0s1 BMIG_STAG    grid     dba     
 259:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010FEd0s1 BMIG_STAG    grid     dba     
 260:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD68000010FFd0s1 BMIG_STAG    grid     dba     
 261:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001100d0s1 BMIG_STAG    grid     dba     
 262:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001101d0s1 BMIG_STAG    grid     dba     
 263:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001102d0s1 BMIG_STAG    grid     dba     
 264:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001103d0s1 BMIG_STAG    grid     dba     
 265:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001104d0s1 BMIG_STAG    grid     dba     
 266:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001105d0s1 BMIG_STAG    grid     dba     
 267:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001106d0s1 BMIG_STAG    grid     dba     
 268:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001107d0s1 BMIG_STAG    grid     dba     
 269:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001108d0s1 BMIG_STAG    grid     dba     
 270:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001109d0s1 BMIG_STAG    grid     dba     
 271:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000110Ad0s1 BMIG_STAG    grid     dba     
 272:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000110Bd0s1 BMIG_STAG    grid     dba     
 273:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000110Cd0s1 BMIG_STAG    grid     dba     
 274:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000110Dd0s1 BMIG_STAG    grid     dba     
 275:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000110Ed0s1 BMIG_STAG    grid     dba     
 276:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000110Fd0s1 BMIG_STAG    grid     dba     
 277:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001110d0s1 BMIG_STAG    grid     dba     
 278:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001111d0s1 BMIG_STAG    grid     dba     
 279:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001112d0s1 BMIG_STAG    grid     dba     
 280:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001113d0s1 BMIG_STAG    grid     dba     
 281:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001114d0s1 BMIG_STAG    grid     dba     
 282:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001115d0s1 BMIG_STAG    grid     dba     
 283:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001116d0s1 BMIG_STAG    grid     dba     
 284:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001117d0s1 BMIG_STAG    grid     dba     
 285:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001118d0s1 BMIG_STAG    grid     dba     
 286:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001119d0s1 BMIG_STAG    grid     dba     
 287:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000111Ad0s1 BMIG_STAG    grid     dba     
 288:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000111Bd0s1 BMIG_STAG    grid     dba     
 289:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000111Cd0s1 BMIG_STAG    grid     dba     
 290:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000111Dd0s1 BMIG_STAG    grid     dba     
 291:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000111Ed0s1 BMIG_STAG    grid     dba     
 292:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000111Fd0s1 BMIG_STAG    grid     dba     
 293:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001120d0s1 BMIG_STAG    grid     dba     
 294:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001121d0s1 BMIG_STAG    grid     dba     
 295:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001122d0s1 BMIG_STAG    grid     dba     
 296:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001123d0s1 BMIG_STAG    grid     dba     
 297:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001124d0s1 BMIG_STAG    grid     dba     
 298:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001125d0s1 BMIG_STAG    grid     dba     
 299:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001126d0s1 BMIG_STAG    grid     dba     
 300:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001127d0s1 BMIG_STAG    grid     dba     
 301:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001128d0s1 BMIG_STAG    grid     dba     
 302:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001780d0s1 BMIG_STAG    grid     dba     
 303:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001781d0s1 BMIG_STAG    grid     dba     
 304:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001782d0s1 BMIG_STAG    grid     dba     
 305:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001783d0s1 BMIG_STAG    grid     dba     
 306:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001784d0s1 BMIG_STAG    grid     dba     
 307:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001785d0s1 BMIG_STAG    grid     dba     
 308:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001786d0s1 BMIG_STAG    grid     dba     
 309:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001787d0s1 BMIG_STAG    grid     dba     
 310:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800001788d0s1 BMIG_STAG    grid     dba     
 311:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800002164d0s1 BMIG_STAG    grid     dba     
 312:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800002165d0s1 BMIG_STAG    grid     dba     
 313:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800002166d0s1 BMIG_STAG    grid     dba     
 314:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800002167d0s1 BMIG_STAG    grid     dba     
 315:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800002168d0s1 BMIG_STAG    grid     dba     
 316:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD6800002169d0s1 BMIG_STAG    grid     dba     
 317:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000216Ad0s1 BMIG_STAG    grid     dba     
 318:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000216Bd0s1 BMIG_STAG    grid     dba     
 319:     409575 Mb MEMBER    /dev/rdsk/c0t60060E8007DD68000030DD680000216Cd0s1 BMIG_STAG    grid     dba     
\--------------------------------------------------------------------------------
ORACLE_SID ORACLE_HOME                                                         
\================================================================================
     +ASM1 /oracle/app/12.1.0/grid                                                         
     +ASM2 /oracle/app/12.1.0/grid                                                         
     +ASM4 /oracle/app/12.1.0/grid                                                         
     +ASM3 /oracle/app/12.1.0/grid                                                         
\[grid:billdb01:+ASM1|$ /export/home/grid\]
\[grid:billdb01:+ASM1|$ /export/home/grid\] sqlplus "/as sysasm"

SQL\*Plus: Release 12.1.0.2.0 Production on Mon Apr 3 20:55:57 2017

Copyright (c) 1982, 2014, Oracle.  All rights reserved.

Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Real Application Clusters and Automatic Storage Management options

SQL> quit
Disconnected from Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Real Application Clusters and Automatic Storage Management options
\[grid:billdb01:+ASM1|$ /export/home/grid\]
