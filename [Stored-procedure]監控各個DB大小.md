ALTER PROCEDURE [dbo].[MonitorDBFileSize] <br>
AS <br>
BEGIN <br>
SET NOCOUNT ON;  <br>

**sys.database_files.UsedMB只顯示當前所在DB，建立暫存表目的是要放所有DB** <br>
CREATE TABLE #database_files_temp( <br>
		DatabaseName VARCHAR(50), <br>
		UsedMB NUMERIC(18,0) <br>
); <br>

**--訪問所有的DB，並填入暫存表** <br>
EXEC  sp_msforeachdb  ' 
		USE ? 
		INSERT INTO #database_files_temp
		SELECT 
				name N''邏輯名稱'' , 
				CAST(FILEPROPERTY(name, ''SpaceUsed'') AS int)/128.0 N''資料實際上使用的空間(MB)''
		FROM sys.database_files;
';

--插入每個DB的MDF、LDF資料
INSERT INTO dbo.DatabaseFileSize (DatabaseName, FileName, FileType, PhysicalFileName, SizeMB, CreateTime, UsedMB)
SELECT  
		db.name AS DatabaseName,  
		mf.name AS FileName,
		CASE 
				WHEN mf.type_desc = 'ROWS' THEN 'MDF'
				WHEN mf.type_desc = 'LOG' THEN 'LDF'
				ELSE mf.type_desc
		END AS FileType,
		mf.physical_name AS PhysicalFileName,
		CAST(ROUND(mf.size * 8.0 / 1024, 2) AS NUMERIC(18,0)) AS SizeMB,
		CONVERT(varchar(19), GETDATE(),120)  AS CreateTime,
		dbt.UsedMB
FROM sys.master_files mf
INNER JOIN sys.databases db ON db.database_id = mf.database_id
INNER JOIN #database_files_temp dbt ON dbt.DatabaseName= mf.name
WHERE mf.type IN (0, 1) -- 0 = Data file, 1 = Log file
ORDER BY db.name, mf.type_desc;

-- 刪除暫存表
DROP TABLE #database_files_temp

-- 刪除超過90天的資料
DELETE FROM [dbo].[DatabaseFileSize] 
WHERE CreateTime < DateAdd(dd, -90, GetDate());

SET NOCOUNT OFF;  
END
GO