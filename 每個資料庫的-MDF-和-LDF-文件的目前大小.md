USE master;
GO

SELECT 
    db.name AS DatabaseName,
    mf.name AS FileName,
    mf.type_desc AS FileType,
    mf.physical_name AS PhysicalFileName,
    CAST(ROUND(mf.size * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS SizeMB,
    CAST(ROUND(FILEPROPERTY(mf.name, 'SpaceUsed') * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS UsedSpaceMB,
    CAST(ROUND((mf.size - FILEPROPERTY(mf.name, 'SpaceUsed')) * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS FreeSpaceMB
FROM 
    sys.master_files mf
INNER JOIN 
    sys.databases db ON db.database_id = mf.database_id
WHERE 
    mf.type IN (0, 1) -- 0 = Data file, 1 = Log file
ORDER BY 
    db.name, mf.type_desc;


## ------------------------------
INSERT INTO DatabaseFileSizes (DatabaseName, FileName, FileType, PhysicalFileName, SizeMB, UsedSpaceMB, FreeSpaceMB)
SELECT 
    db.name AS DatabaseName,
    mf.name AS FileName,
    mf.type_desc AS FileType,
    mf.physical_name AS PhysicalFileName,
    CAST(ROUND(mf.size * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS SizeMB,
    CAST(ROUND(FILEPROPERTY(mf.name, 'SpaceUsed') * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS UsedSpaceMB,
    CAST(ROUND((mf.size - FILEPROPERTY(mf.name, 'SpaceUsed')) * 8.0 / 1024, 2) AS NUMERIC(18,2)) AS FreeSpaceMB
FROM 
    sys.master_files mf
INNER JOIN 
    sys.databases db ON db.database_id = mf.database_id
WHERE 
    mf.type IN (0, 1) -- 0 = Data file, 1 = Log file
ORDER BY 
    db.name, mf.type_desc;


