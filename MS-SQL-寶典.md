### 釐清觀念
* 搬移DB使用MDF檔
* 還原DB使用BAK檔
### 可查看TABLE創建時間
SELECT * FROM  SYS.TABLE <br>
ORDER BY modify_date DESC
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
* Max Allocate space(MB)欄位如果是`NULL`表示該MDF檔大小沒有設上限，因此看D槽空間<br>
* Max Allocate space(MB)欄位如果`有值`表示該MDF檔大小有設上限，因此看該值<br>
### 新建的 DB 一定要先做完整備份才能做交易備份
* 錯訊 : BACKUP LOG cannot be performed because there is no current database backup
### 查看執行中的SQL進度
SELECT command, percent_complete, start_time FROM sys.dm_exec_requests WHERE command = 'RESTORE DATABASE'
### 檢視 SQL Server 是不是用 SSL 來連線
SELECT encrypt_option FROM sys.dm_exec_connections WHERE session_id = @@SPID
### 檢視 MDF 與 LDF 所占的空間與實際使用的空間
SELECT name, size * 8 / 1024 AS Size_MB, <br>
       FILEPROPERTY(name, 'SpaceUsed') * 8 / 1024 AS Used_MB<br>
FROM sys.master_files<br>
WHERE database_id = DB_ID('MyDatabase');<br>



