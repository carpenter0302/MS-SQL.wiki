`INSERT INTO DatabaseFileSize (DatabaseName, FileName, FileType, PhysicalFileName, SizeMB, CreateTime)<br>
SELECT <br>
    db.name AS DatabaseName,<br>
    mf.name AS FileName,<br>
    CASE <br>
        WHEN mf.type_desc = 'ROWS' THEN 'MDF'
        WHEN mf.type_desc = 'LOG' THEN 'LDF'
        ELSE mf.type_desc
    END AS FileType,
    mf.physical_name AS PhysicalFileName,
    CAST(ROUND(mf.size * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS SizeMB,
    CONVERT(varchar(19), GETDATE(),120)  AS CreateTime
FROM 
    sys.master_files mf
INNER JOIN 
    sys.databases db ON db.database_id = mf.database_id
WHERE 
    mf.type IN (0, 1) -- 0 = Data file, 1 = Log file
ORDER BY 
    db.name, mf.type_desc;
`


### --------
DELETE FROM [dbo].[DatabaseFileSize] 
WHERE CreateTime < DATEADD(dd,-30,GETDATE()) ;

