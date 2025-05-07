`SELECT` <br>
`    t.NAME AS TableName,`<br>
`    p.rows AS RowCounts,` <br>
`    CAST(ROUND((SUM(a.total_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS TotalSpaceMB,` <br>
`    CAST(ROUND((SUM(a.used_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS UsedSpaceMB,` <br>
`    CAST(ROUND((SUM(a.data_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS DataSpaceMB` <br>
`FROM` <br>
    sys.tables t<br>
INNER JOIN <br>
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