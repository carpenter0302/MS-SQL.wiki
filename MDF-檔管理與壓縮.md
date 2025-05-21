## MDF 的壓縮介紹
* MDF 直接壓縮會導致頁面碎裂 (logical fragmentation)，影響查詢效能。所以壓縮後要進行索引重建 (rebuild) 解決碎裂問題。
## MDF 的壓縮/重建索引步驟
### 1. 檢視 MDF 與 LDF 所占的空間與實際使用的空間，發現 MDF 實際使用的空間很小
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
