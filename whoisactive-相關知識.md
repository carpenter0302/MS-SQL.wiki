### [tran_log_writes]
* 並不是所有的 update、insert 都會產生交易紀錄，當[tran_log_writes]顯示 NULL 代表 update、insert 的 where值是空的，並沒有任何資料被更新

### 查看 [session_id] 源自於哪個 ip
* 當[hostname]看不懂時(可能是docker)，透過 sys.dm_exec_connections 可查詢 Source ip

### 透過 [sql_text] 查看 (xml要轉換)

SELECT TOP(100) [start_time] </br>
      ,CAST([sql_text] AS NVARCHAR(MAX)) AS sql_text
      ,[login_name]
      ,[wait_info]
      ,[tran_log_writes]
      ,[CPU]
      ,[reads]
      ,[writes]
      ,[status]
      ,[tran_start_time]
      ,[host_name]
      ,[database_name]
      ,[program_name]
      ,[login_time]
  FROM [DBA].[dbo].[WhoIsActive]
  WHERE [database_name] = 'HRHCP' AND CAST(sql_text AS NVARCHAR(MAX)) LIKE '%DELETE%'
  ORDER BY [collection_time] DESC;

