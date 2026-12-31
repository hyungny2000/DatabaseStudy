DB_MASTER  = "[altibase://migtest:migtest@DSN=192.168.0.151](altibase://migtest:migtest@DSN=192.168.0.151/);PORT_NO=20300;NLS_USE=MS949"

DB_SLAVE   = "[altibase://migtest:migtest@DSN=192.168.0.152](altibase://migtest:migtest@DSN=192.168.0.152/);PORT_NO=20300;NLS_USE=MS949"
OPERATION  = DIFF              # SYNC/DIFF
#CHECK_INTERVAL = 10000        # ms

MAX_THREAD = -1                # if value is in excess of 1,
                               # it can operate on multi threads (-1 : unlimit)

DELETE_IN_SLAVE     = OFF
INSERT_TO_SLAVE     = ON

INSERT_TO_MASTER    = ON
UPDATE_TO_SLAVE     = ON
AUTODETECT_UNIQ_INX = ON
LOG_DIR  = "."
LOG_FILE = "audit_testtable.log"

\[TESTTABLE\]
TABLE = TESTTABLE
SCHEMA = MIGTEST
####################################################################
###    Table information to operate

#\[ T1 \]                # MASTER'S TABLE NAME
#TABLE   = T1          # SLAVE'S TABLE NAME
#SCHEMA  = SYS         # SLAVE'S USER NAME
\# EXCLUDE = { I6 }
\# WHERE   = { i1 >= 0 AND i1 <= 100  order by i1 limit 10 }
#           comment can't be written after WHERE property

###    Each table writes log into $LOG_DIR/"T1-SYS.T1"."log"
###    See Audit manual for more information
####################################################################
