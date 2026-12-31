---
source: https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/
---
# Troubleshooting restore OCR

[Leave a reply](https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/#respond)

So, as you know if you have problem with your diskgroup in ASM which contain OCR/Voting. You can re-create diskgroup and restore ocr from backup and make new voting files. But there are smaller nuance. You need to set attribute “compatible.asm” equal or greater 11.2.0.0 otherwise you will get an error.

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5 | `# /opt/oracle/product/grid/11.2.0.4/bin/ocrconfig -restore /opt/oracle/product/grid/11.2.0.4/cdata/cluster-``name``/backup00.ocr`<br>`PROT-35: The configured OCR locations are` `not` `accessible.`<br><br>`# /opt/oracle/product/grid/11.2.0.4/bin/crsctl` `replace` `votedisk +OCRVT`<br>`Oracle Cluster Registry initialization failed accessing Oracle Cluster Registry device: PROC-26: Error while accessing the physical storage` |

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | `ASMCMD> lsattr -l -G ocrvt`<br>`Name`  `Value`<br>`ASMCMD> setattr -G ocrvt compatible.asm 11.2.0.4.0` |

Advertisements

### Share this:

- [Twitter](https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/?share=twitter&nb=1)

- [Facebook1](https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/?share=facebook&nb=1)
- [LinkedIn](https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/?share=linkedin&nb=1)
- [Google](https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/?share=google-plus-1&nb=1)

[ Like](https://widgets.wp.com/likes/#)
Be the first to like this.

### _Related_

[Voting hack](https://maxfilatov.wordpress.com/2013/12/30/voting-hack/)In "GI"

[What we can do if we've lost all MGMTDB data.](https://maxfilatov.wordpress.com/2015/03/02/what-we-can-do-if-weve-lost-all-mgmtdb-data/)In "12c"

[ORA-15137: cluster in rolling patch](https://maxfilatov.wordpress.com/2015/06/17/ora-15137-cluster-in-rolling-patch/)In "12c"

This entry was posted in [Uncategorized](https://maxfilatov.wordpress.com/category/uncategorized/) and tagged [ASM](https://maxfilatov.wordpress.com/tag/asm/), [Automatic Storage Management](https://maxfilatov.wordpress.com/tag/automatic-storage-management/), [GI](https://maxfilatov.wordpress.com/tag/gi/), [OCR](https://maxfilatov.wordpress.com/tag/ocr/) on [January 21, 2015](https://maxfilatov.wordpress.com/2015/01/21/troubleshooting-restore-ocr/).
