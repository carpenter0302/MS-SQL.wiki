SELECT <br>
`    t.NAME AS TableName,`<br>
    p.rows AS RowCounts, 
    CAST(ROUND((SUM(a.total_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS TotalSpaceMB, 
    CAST(ROUND((SUM(a.used_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS UsedSpaceMB, 
    CAST(ROUND((SUM(a.data_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS DataSpaceMB 
FROM 
    sys.tables t
INNER JOIN 
    sys.indexes i ON t.OBJECT_ID = i.object_id
INNER JOIN
    sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id
INNER JOIN 
    sys.allocation_units a ON p.partition_id = a.container_id
WHERE
    t.is_ms_shipped = 0 
GROUP BY
    t.Name, p.Rows
ORDER BY 
    TotalSpaceMB DESC;