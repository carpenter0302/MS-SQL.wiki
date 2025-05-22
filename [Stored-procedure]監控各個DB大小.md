ALTER PROCEDURE [dbo].[MonitorDBFileSize] <br>
AS <br>
BEGIN <br>
SET NOCOUNT ON;  <br>

**--sys.database_files.UsedMB只顯示當前所在DB，建立暫存表目的是要放所有DB** <br>
CREATE TABLE #database_files_temp( <br>
		DatabaseName VARCHAR(50), <br>
		UsedMB NUMERIC(18,0) <br>
); <br>

**--訪問所有的DB，並填入暫存表** <br>
EXEC  sp_msforeachdb  '  <br>
		USE ?  <br>
		INSERT INTO #database_files_temp <br>
		SELECT  <br>
				name N''邏輯名稱'' ,  <br>
				CAST(FILEPROPERTY(name, ''SpaceUsed'') AS int)/128.0 N''資料實際上使用的空間(MB)'' <br>
		FROM sys.database_files; <br>
'; <br>

**--插入每個DB的MDF、LDF資料** <br>
INSERT INTO dbo.DatabaseFileSize (DatabaseName, FileName, FileType, PhysicalFileName, SizeMB, CreateTime, UsedMB) <br>
SELECT  <br>
		db.name AS DatabaseName,  <br>
		mf.name AS FileName, <br>
		CASE  <br>
				WHEN mf.type_desc = 'ROWS' THEN 'MDF' <br>
				WHEN mf.type_desc = 'LOG' THEN 'LDF' <br>
				ELSE mf.type_desc
		END AS FileType, <br>
		mf.physical_name AS PhysicalFileName, <br>
		CAST(ROUND(mf.size * 8.0 / 1024, 2) AS NUMERIC(18,0)) AS SizeMB, <br>
		CONVERT(varchar(19), GETDATE(),120)  AS CreateTime, <br>
		dbt.UsedMB <br>
FROM sys.master_files mf <br>
INNER JOIN sys.databases db ON db.database_id = mf.database_id <br>
INNER JOIN #database_files_temp dbt ON dbt.DatabaseName= mf.name <br>
WHERE mf.type IN (0, 1) -- 0 = Data file, 1 = Log file <br>
ORDER BY db.name, mf.type_desc; <br>

**-- 刪除暫存表** <br>
DROP TABLE #database_files_temp <br>

**-- 刪除超過90天的資料** <br>
DELETE FROM [dbo].[DatabaseFileSize]  <br>
WHERE CreateTime < DateAdd(dd, -90, GetDate()); <br>

SET NOCOUNT OFF;  <br>
END <br>
GO