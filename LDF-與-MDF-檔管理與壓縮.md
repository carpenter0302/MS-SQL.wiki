## LDF 的介紹
* 所有的資料庫交易紀錄，一定都先寫入 LDF 再傳送至 MDF
* LDF 的運作會因為不同的復原模式而不一樣
1. 簡單復原模式 : 每一筆交易紀錄都會從頭寫至 LDF 直到 commit 至 MDF ，並且會覆蓋掉前一筆交易紀錄，LDF會一直重複被使用
2. 完整復原模式 : 當交易紀錄 commit 至 MDF，新的交易紀錄並不會覆蓋掉前一筆資料，而且會接續寫在前一筆資料後，才能達成特定時間點復原 (point in recovery)，直到做 log backup 才會「清空」檔案空間並從頭寫至 LDF 
## LDF 的壓縮步驟
### 1. 提供所有資料庫如何使用交易記錄空間的統計資料
SET NOCOUNT ON<br>
DECLARE @tLogSize TABLE<br>
(DBName sysname, logsize float, used float, status int)<br>
<br>
INSERT INTO @tLogSize<br>
EXECUTE ('DBCC SQLPERF(LOGSPACE)')<br>
<br>
SELECT DBName '資料庫', ROUND(logsize,1) N'交易記錄檔整體使用的硬碟空間(MB)',ROUND(used,0) N'交易記錄檔使用率'<br>
FROM @tLogSize<br>
ORDER BY 2 DESC<br>

### 2. 查詢 LDF file Logic Name
USE #DATABASE#<br>
SELECT name FROM sys.database_files WHERE type = 1

### 3. 壓縮 LDF 檔
DBCC SHRINKFILE (#ldf_Logic_Name#, #Size_MB# ,TRUNCATEONLY)

## 檢視 MDF 與 LDF 所占的空間與實際使用的空間
SELECT name, size * 8 / 1024 AS Size_MB, <br>
       FILEPROPERTY(name, 'SpaceUsed') * 8 / 1024 AS Used_MB<br>
FROM sys.master_files<br>

## MDF 的壓縮介紹
* MDF 直接壓縮會導致頁面碎裂 (logical fragmentation)，影響查詢效能。所以壓縮後要進行索引重建 (rebuild) 解決碎裂問題。
## MDF 的壓縮/重建索引步驟
### 1. 檢視 MDF 與 LDF 所占的空間與實際使用的空間
SELECT name, size * 8 / 1024 AS Size_MB, <br>
       FILEPROPERTY(name, 'SpaceUsed') * 8 / 1024 AS Used_MB<br>
FROM sys.master_files<br>

### 2. 檢視資料頁面碎裂程度
USE Target_DB; <br>
GO <br>
<br>
SELECT  <br>
    object_name(ips.object_id) AS [Table Name], <br>
    i.name AS [Index Name], <br>
    ips.index_type_desc AS [Index Type], <br>
    ips.avg_fragmentation_in_percent AS [Fragmentation (%)], <br>
    ips.page_count AS [Page Count] <br>
FROM <br>
    sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, NULL) ips <br>
INNER JOIN <br>
    sys.indexes i ON ips.object_id = i.object_id AND ips.index_id = i.index_id <br>
WHERE <br>
    ips.database_id = DB_ID() AND <br>
    ips.avg_fragmentation_in_percent > 10 <br>
ORDER BY <br>
    ips.avg_fragmentation_in_percent DESC; <br>

### 3. 壓縮 MDF
DBCC SHRINKFILE (#mdf_Logic_Name#, #MDF 實際使用的空間#);

### 4. 重建索引
USE Target_DB; <br>
GO <br>
<br>
EXEC sp_MSforeachtable 'ALTER INDEX ALL ON ? REBUILD';



## 顯示每張 Table 的 log 數量
WITH LogUsage AS ( <br>
    SELECT  <br>
        [Transaction ID] AS TransactionID, <br>
        [AllocUnitId] AS AllocUnitID, <br>
        COUNT(*) AS LogRecords <br>
    FROM sys.fn_dblog(NULL, NULL) <br>
    WHERE [AllocUnitId] IS NOT NULL <br>
    GROUP BY [Transaction ID], [AllocUnitId] <br>
) <br>
SELECT  <br>
    o.name AS TableName, <br>
    ISNULL(SUM(lu.LogRecords), 0) AS LogRecordCount <br>
FROM LogUsage lu <br>
JOIN sys.allocation_units au ON lu.AllocUnitID = au.allocation_unit_id <br>
JOIN sys.partitions p ON au.container_id = p.hobt_id <br>
JOIN sys.objects o ON p.object_id = o.object_id <br>
WHERE o.type = 'U' <br>
GROUP BY o.name <br>
ORDER BY LogRecordCount DESC; <br>
