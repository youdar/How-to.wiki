### Useful query to fine a field in a data base


> select COLUMN_NAME, TABLE_NAME, OWNER   
> from ALL_TAB_COLUMNS   
> where  lower(COLUMN_NAME) like '%provid%name%';   


### Vertica
* Find open sessions   
  dbadmin=> select user_name,count(*) as cnt from  V_MONITOR.SESSIONS group by user_name order by cnt desc;   

* Look at queries that created errors   
>   select *      
>   from dc_requests_issued   
>   where   
>     request ilike 'insert%'   
>     and request ilike '%qos.enriched_acme_cdrs%'   
>   order by time desc;   


 >   select event_timestamp, error_level, message from error_messages where message ilike '%qos.enriched_acme_cdrs%' ;   

* Calculate the time a chat bot, that can make any number of parallel chats, is idle       
  Give data for every chat: `chat_start_ts` and `chat_end_ts`    
>   
>   
>   
>   

* Calculate the number of concurrent chats per minutes of a chat bot, that can make any number of parallel chats        
  Give data for every chat: `chat_start_ts` and `chat_end_ts`    
>   
>   
>   
>   


### Oracle
Finding information on a table
```
SELECT *
FROM ALL_OBJECTS 
where lower(object_name) like '%table_name%';
```   

Finding info on a field   
```
select owner, table_name, column_name   
from all_tab_columns   
where column_name like '%field_name%';
```   