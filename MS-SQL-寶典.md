### MDF空間 vs D槽空間
* 今天要加東西(例如:index)要查詢空間是否充足，不能單看D槽空間<br>
SELECT db_name() database_name,c.groupname filegroup_name, <br>
CONVERT (Decimal(15,2),ROUND(SUM(c.size)/128.000,2)) [Allocated space(MB)], <br>
CONVERT (Decimal(15,2),ROUND(SUM(c.maxsize)/128.000,2)) [Max Allocate space(MB)],<br>
CONVERT (Decimal(15,2),ROUND(SUM(c.sizeused)/128.000,2)) [Used space(MB)],<br>
CONVERT (Decimal(15,2),CAST(SUM(c.sizeused) AS FLOAT)/CAST(SUM(c.maxsize) AS FLOAT))*100 [Percent Used]<br>
FROM<br>
(<br>
SELECT b.groupname,a.name,a.filename,a.size,case when a.maxsize=-1 and a.growth=0 then a.size<br>
	 when a.maxsize=-1 and a.growth<>0 then NULL<br>
	 when a.maxsize<>-1 then a.maxsize end maxsize,FILEPROPERTY(a.Name,'SpaceUsed') sizeused<br>
FROM dbo.sysfiles a (NOLOCK)<br>
JOIN sysfilegroups b (NOLOCK) ON a.groupid = b.groupid<br>
) c<br>
GROUP BY c.groupname<br>
* Max Allocate space(MB) 欄位如果是 _NULL_ 表示該MDF檔大小沒有設上限，因此看D槽空間<br>
* Max Allocate space(MB) 欄位如果 _有值_  表示該MDF檔大小有設上限，因此看該值<br>

### 查看執行中的SQL進度
`SELECT command, percent_complete, start_time FROM sys.dm_exec_requests WHERE command = 'RESTORE DATABASE';`

### 檢視 SQL Server 是不是用 SSL 來連線
`SELECT encrypt_option FROM sys.dm_exec_connections WHERE session_id = @@SPID;`

### 顯示 DB 底下每張 Table 的 log 數量，代表使用率
`WITH LogUsage AS ( `<br>
`    SELECT`  <br>
`        [Transaction ID] AS TransactionID,` <br>
`        [AllocUnitId] AS AllocUnitID,` <br>
`        COUNT(*) AS LogRecords` <br>
`    FROM sys.fn_dblog(NULL, NULL)` <br>
`    WHERE [AllocUnitId] IS NOT NULL` <br>
`    GROUP BY [Transaction ID], [AllocUnitId]` <br>
`) `<br>
`SELECT`  <br>
`    o.name AS TableName,` <br>
`    ISNULL(SUM(lu.LogRecords), 0) AS LogRecordCount` <br>
`FROM LogUsage lu` <br>
`JOIN sys.allocation_units au ON lu.AllocUnitID = au.allocation_unit_id` <br>
`JOIN sys.partitions p ON au.container_id = p.hobt_id` <br>
`JOIN sys.objects o ON p.object_id = o.object_id` <br>
`WHERE o.type = 'U'` <br>
`GROUP BY o.name` <br>
`ORDER BY LogRecordCount DESC;` <br>

### 資料庫的效能監視器
* Page Life Expectancy : 資料平均停留在記憶體的時間(秒)，越小代表資料庫必須常將資料趕出記憶體，實務上 >300 <br>
* Buffer Cache Hit Ratio : 代表有多少比例的資料，資料庫可直接在記憶體上取得，實務上 > 95%




