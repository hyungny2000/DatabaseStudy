---
source: https://docs.oracle.com/cd/B28359_01/server.111/b28320/initparams218.htm#REFRN10195
---
# SESSION_CACHED_CURSORS

| Property | Description |
| :--- | :--- |
| **Parameter type** | Integer |
| **Default value** | `50` |
| **Modifiable** | `ALTER SESSION` |
| **Range of values** | 0 to operating system-dependent |
| **Real Application Clusters** | Multiple instances can have different values. |

`SESSION_CACHED_CURSORS` specifies the number of session cursors to cache. Repeated parse calls of the same SQL statement cause the session cursor for that statement to be moved into the session cursor cache. Subsequent parse calls will find the cursor in the cache and do not need to reopen the cursor. Oracle uses a least recently used algorithm to remove entries in the session cursor cache to make room for new entries when needed.

This parameter also constrains the size of the PL/SQL cursor cache which PL/SQL uses to avoid having to reparse as statements are re-executed by a user.

See Also:

_[Oracle Database Performance Tuning Guide](https://docs.oracle.com/cd/B28359_01/server.111/b28274/toc.htm)_ for more information on setting this parameter and its uses
