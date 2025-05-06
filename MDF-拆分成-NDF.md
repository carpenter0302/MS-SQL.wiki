### 情境
一個叫MLB_Players的資料庫，資料表叫Players_Stats，其中有個欄位叫year以datetime型態存放。把2022的資料拆分存放在ndf

## 1. 建立新的檔案群組
`ALTER DATABASE MLB_Players` <br>
`ADD FILEGROUP FG_2022; `


## 2. 建立新的NDF檔案
`ALTER DATABASE MLB_Player` <br>
`ADD FILE (` <br>
    `NAME = N'MLB_Player_2022',` <br>
    `FILENAME = N'D:\MSSQL\MLB_Player_NDF_2022.ndf',` <br>
    `SIZE = 100MB,` <br>
    `MAXSIZE = UNLIMITED,` <br>
    `FILEGROWTH = 10MB` <br>
`)` <br>
`TO FILEGROUP FG_2022;`

## 3. 建立名叫:Function_YearRange 的 Partition Function
`CREATE PARTITION FUNCTION Function_YearRange (INT)`<br>
`AS RANGE LEFT FOR VALUES (2021,2022);`<br>
### 觀念:
因為 Partition Key 不允許使用運算函示 (例如:year())，因此用 INT 來作為 Partition Key。<br>
對(2021,2022)來說會建立3個 Partition:<br>
Partition 1 : <= 2021<br>
Partition 2 : == 2022<br>
Partition 3 : >= 2023<br>

## 4. 建立名叫:Scheme_YearRange 的 Partition Scheme
`CREATE PARTITION SCHEME Scheme_YearRange` <br>
`AS PARTITION Function_YearRange` <br>
`TO ([PRIMARY],FG_2022,[PRIMARY]);` <br>
### 觀念:
TO (,,) 指的是每個 Partition 所對應的 Filegroup，而 Partition 是前面 Function 所建立出來

## 5. 建立 Partition Table 並將資料搬過去

