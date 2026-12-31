---
source: https://sql1.wordpress.com/2015/05/13/enq-cr-block-range-reuse-ckpt-when-purge-recyclebin/
---
# “enq: CR – block range reuse ckpt” When Purge Recyclebin

Posted by [antonionavarror](https://sql1.wordpress.com/author/antonionavarror/) on [May 13, 2015](https://sql1.wordpress.com/2015/05/13/enq-cr-block-range-reuse-ckpt-when-purge-recyclebin/)

This morning I cleaned the recycle bin with the command below. This statement tells Oracle to empty all the “trash”.

> purge dba_recyclebin;

During the execution of the statement and because it has taken a long time, I’ve been monitoring it to. I have seen very many expect the type;

> enq: CR – range block reuse ckpt

Before you delete or truncate a table, we need a level segment checkpoint. This is because it must maintain the consistency of the there may be in the buffer memory and what’s on the disc. Of course, do not seem to make much sense that something that is in the Recycle Bin is in memory, unless it has been recently deleted.

HTH – Antonio NAVARRO

Advertisements

Report this ad

Report this ad

### Share this:

- [Twitter](https://sql1.wordpress.com/2015/05/13/enq-cr-block-range-reuse-ckpt-when-purge-recyclebin/?share=twitter&nb=1)

- [Facebook](https://sql1.wordpress.com/2015/05/13/enq-cr-block-range-reuse-ckpt-when-purge-recyclebin/?share=facebook&nb=1)

[ Like](https://widgets.wp.com/likes/#)
Be the first to like this.

### _Related_

[Control File Is Growing](https://sql1.wordpress.com/2015/08/14/control-file-is-growing/)In "General"

[Several Processes Waiting for "enq: DX – contention" Event](https://sql1.wordpress.com/2014/12/02/several-processes-waiting-for-enq-dx-contention-event/)

[Scheduling Tasks On Windows With Schtasks](https://sql1.wordpress.com/2017/02/02/scheduling-tasks-on-windows-with-schtasks/)In "General"

This entry was posted in [General](https://sql1.wordpress.com/category/general/). Bookmark the [permalink](https://sql1.wordpress.com/2015/05/13/enq-cr-block-range-reuse-ckpt-when-purge-recyclebin/).
