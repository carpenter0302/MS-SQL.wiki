### [tran_log_writes]
* 並不是所有的 update、insert 都會產生交易紀錄，當[tran_log_writes]顯示 NULL 代表 update、insert 的 where值是空的，並沒有任何資料被更新

### 查看 [session_id] 源自於哪個 ip
* 當[hostname]看不懂時(可能是docker)，透過 sys.dm_exec_connections 可查詢 Source ip