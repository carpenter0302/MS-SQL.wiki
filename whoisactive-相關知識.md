### tran_log_writes
* 並不是所有的 update、insert 都會產生交易紀錄，當[tran_log_writes]顯示 NULL 代表 update、insert 的 where值是空的，並沒有任何資料被更新