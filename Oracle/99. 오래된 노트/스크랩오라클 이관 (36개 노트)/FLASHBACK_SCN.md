---
source: https://docs.oracle.com/database/121/SUTIL/GUID-D408B112-1A81-4F68-BEFF-7403A9588DDB.htm#SUTIL849
---
# FLASHBACK_SCN

Default: There is no default

Purpose

Specifies the system change number (SCN) that Export will use to enable the Flashback Query utility.

Syntax and Description

FLASHBACK_SCN=_scn_value_

The export operation is performed with data that is consistent up to the specified SCN. If the `NETWORK_LINK` parameter is specified, then the SCN refers to the SCN of the source database.

Restrictions

		`FLASHBACK_SCN` and `FLASHBACK_TIME` are mutually exclusive.
	

		The `FLASHBACK_SCN` parameter pertains only to the Flashback Query capability of Oracle Database. It is not applicable to Flashback Database, Flashback Drop, or Flashback Data Archive.
	

Example

The following example assumes that an existing SCN value of `384632` exists. It exports the `hr` schema up to SCN 384632.

\> expdp hr DIRECTORY=dpump_dir1 DUMPFILE=hr_scn.dmp FLASHBACK_SCN=384632

Note:

If you are on a logical standby system and using a network link to access the logical standby primary, then the `FLASHBACK_SCN` parameter is ignored because SCNs are selected by logical standby. See [_Oracle Data Guard Concepts and Administration_](https://docs.oracle.com/database/121/SBYDB/standby.htm#SBYDB00102) for information about logical standby databases.

[Previous Page](https://docs.oracle.com/database/121/SUTIL/GUID-C11CA2A6-367A-40E6-A2D3-9E3775B1D4A2.htm)
Page 66 of 1019
[Next Page](https://docs.oracle.com/database/121/SUTIL/GUID-CB8386E5-CA76-4D4A-884E-F97BFC58B230.htm)
