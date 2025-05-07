`SELECT` <br>
`    t.NAME AS TableName,`<br>
`    p.rows AS RowCounts,` <br>
`    CAST(ROUND((SUM(a.total_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS TotalSpaceMB,` <br>
`    CAST(ROUND((SUM(a.used_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS UsedSpaceMB,` <br>
`    CAST(ROUND((SUM(a.data_pages) * 8.0) / 1024, 2) AS NUMERIC(36,2)) AS DataSpaceMB` <br>
`FROM` <br>
`    sys.tables t`<br>
`INNER JOIN` <br>
`    sys.indexes i ON t.OBJECT_ID = i.object_id` <br>
`INNER JOIN` <br>
`    sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id` <br>
`INNER JOIN` <br>
`    sys.allocation_units a ON p.partition_id = a.container_id` <br>
`WHERE` <br>
`    t.is_ms_shipped = 0` <br>
`GROUP BY` <br>
`    t.Name, p.Rows` <br>
`ORDER BY `<br>
`    TotalSpaceMB DESC;` <br>