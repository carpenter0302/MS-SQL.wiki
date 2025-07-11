### 情境
一個叫 EDADB 的資料庫，資料表: AVI.DFIMG_GRP，其中有個欄位: CLAIM_TIME 型態 datetime2。今天要把裡面的資料作歸檔後，清空 EDADB 且依月分切 Partition。

## 1 停機後，完整備份 EDADB，並還原至 EDADB2025 資料庫

## 2.清空 EDADB
`TRUNCATE TABLE AVI.DFIMG_GRP;`

## 3. 建立 Filegroups (名稱:FG_2025)
`ALTER DATABASE EDADB2025 ADD FILEGROUP FG_2025;`

## 4. 建立新的 NDF 對應剛建立的 Filegroup
`ALTER DATABASE EDADB2025` <br>
`ADD FILE (` <br>
    `NAME = N'EDADB2025_DATA',` <br>
    `FILENAME = N'D:\MSSQL\EDADB2025_DATA.ndf',` <br>
    `SIZE = 100GB,` <br>
    `MAXSIZE = UNLIMITED,` <br>
    `FILEGROWTH = 1GB` <br>
`)` <br>
`TO FILEGROUP FG_2025;`

## 3. 建立 Partition Function，依據月份切割 (名稱:Partition_Function_CLAIM_TIME)
`USE EDADB;` <br>
`GO`<br>
`CREATE PARTITION FUNCTION Partition_Function_CLAIM_TIME (datetime2)`<br>
`AS RANGE LEFT FOR VALUES (` <br>
` '2025-01-31' 23:59:59.9999999' ` <br>
` '2025-02-28' 23:59:59.9999999' ` <br>

### 觀念:
因為 Partition Key 不允許使用運算函示 (例如:year())，因此用 INT 來作為 Partition Key。<br>
對(2021,2022)來說會建立3個 Partition:<br>
Partition 1 : <= 2021<br>
Partition 2 : == 2022<br>
Partition 3 : >= 2023<br>

## 4. 建立 Partition Scheme (名稱:Scheme_YearRange)
`CREATE PARTITION SCHEME Scheme_YearRange` <br>
`AS PARTITION Function_YearRange` <br>
`TO ([PRIMARY],FG_2022,[PRIMARY]);` <br>
### 觀念:
TO ( , , ) 指的是每個 Partition 所對應的 Filegroup，而 Partition 是前面 Function 所建立出來

## 5. 建立 Partition Table (名稱:Players_Stats_Partition)，結構要與原始的表一致
`CREATE TABLE Players_Stats_Partition (` <br>
 `PlayerID INT PRIMARY KEY,` <br>
 `Name NVARCHAR (50),` <br>
 `Team  NVARCHAR (30),` <br>
 `Year INT` <br>
`)` <br>
`ON Scheme_YearRange (year);`

## 6. 將2022年的資料搬到 NDF
`INSERT INTO Players_Stats_Partition (PlayerID, Name, Team, Year)`<br>
`SELECT PlayerID, Name, Team, Year FROM Players_Stats;`

