---
source: https://asktom.oracle.com/pls/asktom/f?p=100:11:0::::P11_QUESTION_ID:9532078200346069221
---
![[Evernote/스크랩오라클 SQL튜닝 (8개 노트)/img/unknown_filename.png|64x64]]

Thanks for the question, Xiaohe.

Asked: October 21, 2016 - 3:04 am UTC

Answered by: Chris Saxon - Last updated: October 25, 2016 - 12:56 pm UTC

Category: SQL\*Plus - Version: 12.1.0.2.0

Whilst you are here, check out some content from the AskTom team: [Table Functions, Part 5a: An introduction to pipelined table functions](http://stevenfeuersteinonplsql.blogspot.com.au/2015/08/table-functions-part-5a-introduction-to.html)

[](https://asktom.oracle.com/pls/asktom/asktom.search?tag=sp2-0743-and-sp2-0042) [](https://asktom.oracle.com/pls/asktom/f?p=100:11:0::::P11_QUESTION_ID:9532078200346069221#)

## You Asked

Hi Sir,
From the doc:
SP2-0042 unknown command command_name - rest of line ignored
Cause: The command entered was not valid.
Action: Check the syntax of the command you used for the correct options.
SP2-0734 Unknown command beginning command_name ... - rest of line ignored
Cause: The command entered was invalid.
Action: Check the syntax of the command you used for the correct options.
They seems to be the same error, why there are two error codes (0042 and 0734) ?
SQL> foobar a
SP2-0042: unknown command "foobar a" - rest of line ignored.
SQL> foobar a.sql
SP2-0734: unknown command beginning "foobar a.s..." - rest of line ignored.
SQL>

How does SQL\*Plus handle the two unknown commands "foobar a" and "foobar a.sql" ?
Thanks,
Xiaohe

## and we said...

I reached out to Luan Nim, one of our internal SQL\*Plus experts about this. He had this to say:
_The reason for the different between these errors is that for SP-743, it tries to indicate there are more text in the command line, but ignored, where as for SP2-0042 is for less than 10 characters.
Some commands might be longer, and we don't want to print out the whole text, therefore, SP2-00743 is to truncate command lines that > 10 characters and SP2-0042 is for < 10 characters. (This behavior as resulted of bug 812337 fixed back in 8.1)_

Is this answer out of date? If it is, please let us know via a Review
