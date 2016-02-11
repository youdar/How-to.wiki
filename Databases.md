### Useful query to fine a field in a data base

```
select COLUMN_NAME, TABLE_NAME, OWNER from ALL_TAB_COLUMNS 
where  lower(COLUMN_NAME) like '%provid%name%';
```