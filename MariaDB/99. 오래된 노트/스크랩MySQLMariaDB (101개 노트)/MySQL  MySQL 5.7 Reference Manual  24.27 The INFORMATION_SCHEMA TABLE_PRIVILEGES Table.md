---
source: https://dev.mysql.com/doc/refman/5.7/en/table-privileges-table.html
---
## 24.27 The INFORMATION_SCHEMA TABLE_PRIVILEGES Table

The [`TABLE_PRIVILEGES`](https://dev.mysql.com/doc/refman/5.7/en/table-privileges-table.html) table provides information about table privileges. This information comes from the `mysql.tables_priv` grant table.

| `INFORMATION_SCHEMA` Name | [`SHOW`](https://dev.mysql.com/doc/refman/5.7/en/show.html) Name | Remarks |
| --- | --- | --- |
| `GRANTEE` |     | ``'_`user_name`_'@'_`host_name`_'`` value |
| `TABLE_CATALOG` |     | `def` |
| `TABLE_SCHEMA` |     |     |
| `TABLE_NAME` |     |     |
| `PRIVILEGE_TYPE` |     |     |
| `IS_GRANTABLE` |     |     |

**Notes**:

		`PRIVILEGE_TYPE` can contain one (and only one) of these values: [`SELECT`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_select), [`INSERT`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_insert), [`UPDATE`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_update), [`REFERENCES`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_references), [`ALTER`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_alter), [`INDEX`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_index), [`DROP`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_drop), [`CREATE VIEW`](https://dev.mysql.com/doc/refman/5.7/en/privileges-provided.html#priv_create-view).
	

The following statements are _not_ equivalent:

    SELECT ... FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES
    
    SHOW GRANTS ...246
