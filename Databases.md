### Useful query to fine a field in a data base

```
select COLUMN_NAME, TABLE_NAME, OWNER from ALL_TAB_COLUMNS 
where  lower(COLUMN_NAME) like '%provid%name%';
```

### Vertica
* Find open sessions   
  dbadmin=> select user_name,count(*) as cnt from  V_MONITOR.SESSIONS group by user_name order by cnt desc;