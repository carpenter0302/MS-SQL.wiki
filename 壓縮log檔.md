### 提供所有資料庫如何使用交易記錄空間的統計資料
DBCC SQLPERF(logspace)

### 查詢 ldf file Logic Name
USE #DATABASE#<br>
SELECT name FROM sys.database_files WHERE type = 1

### 壓縮ldf檔
DBCC SHRINKFILE (#ldf_Logic_Name#, #Size_MB# ,TRUNCATEONLY)