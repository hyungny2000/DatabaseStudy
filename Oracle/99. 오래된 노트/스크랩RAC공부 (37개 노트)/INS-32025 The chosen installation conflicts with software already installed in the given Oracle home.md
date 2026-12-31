---
source: http://dba-story.blogspot.com/2014/04/ins-32025-chosen-installation-conflicts.html
---
### \[INS-32025\] The chosen installation conflicts with software already installed in the given Oracle home

Hi All ,
Some times we can got the following error :
**\[INS-32025\] The chosen installation conflicts with software already installed in the given Oracle home.**
while re-installing the  DB on the same machine.
[![[Evernote/스크랩RAC공부 (37개 노트)/img/1.png|400x290]]](http://4.bp.blogspot.com/-SgnJajm8nss/U1zsrwnsCyI/AAAAAAAAD_I/CIHz9aIYhY0/s1600/1.png)
**This is the step by step to fix the issue quickly:**
1. cat /etc/oraInst.loc 
2  cd <oraInventory path>/oraInventory/ContextXML (**In windows you can find the inventory.xml in C:\\Program Files\\Oracle\\Inventory\\ContentsXML**)
3. vi inventory.xml
4\. Remove the line that contain the new ORACLE Home
5\. Exit and re-run the installer.
Good Luck ...
[![[my_vote.gif|300x31]]](http://4.bp.blogspot.com/-lYXlq5ix2Ow/U1zsgKNquCI/AAAAAAAAD_A/MmN_-gC6EXM/s1600/my_vote.gif)

|     |     |
| --- | --- |
| This Article is: | [[#\|Like (58)]] [[#\|Useful (60)]] [[#\|Useless (0)]] |

<https://www.blogger.com/email-post.g?blogID=2731794711719472397&postID=2386274470096910439>

Labels: [Database](http://dba-story.blogspot.kr/search/label/Database), [Other](http://dba-story.blogspot.kr/search/label/Other), [Step By Step Guides](http://dba-story.blogspot.kr/search/label/Step%20By%20Step%20Guides)
