## 情境

*  2025年底做歷史歸檔，把 EDADB 資料庫裡的 2025 資料歸檔至 EDADB2025，再清空 EDADB 且依月分切 Partition <br>
* 資料表: AVI.DFIMG_GRP，其中有個欄位: CLAIM_TIME 型態 datetime2 <br>
* 僅使用一個 Filegroups + 一個 .ndf 來儲存整年度資料 <br>

### 1 停機後，完整備份 EDADB，並還原至 EDADB2025 資料庫

### 2.清空 EDADB
`TRUNCATE TABLE AVI.DFIMG_GRP;`

### 3. 建立 Filegroups (名稱:FG_2026)
`ALTER DATABASE EDADB2025 ADD FILEGROUP FG_2026;`

### 4. 建立新的 NDF 對應剛建立的 Filegroup
`ALTER DATABASE EDADB` <br>
`ADD FILE (` <br>
    `NAME = N'EDADB2026_DATA',` <br>
    `FILENAME = N'D:\MSSQL\EDADB2026_DATA.ndf',` <br>
    `SIZE = 100GB,` <br>
    `MAXSIZE = UNLIMITED,` <br>
    `FILEGROWTH = 1GB` <br>
`)` <br>
`TO FILEGROUP FG_2026;`

### 3. 建立 Partition Function，依據月份切割 (名稱:Partition_Function_CLAIM_TIME)
`USE EDADB;` <br>
`GO`<br>
`CREATE PARTITION FUNCTION Partition_Function_CLAIM_TIME (datetime2)`<br>
`AS RANGE LEFT FOR VALUES (` <br>
` '2026-01-31' 23:59:59.9999999', ` <br>
` '2026-02-29' 23:59:59.9999999', ` <br>
` '2026-03-31' 23:59:59.9999999', ` <br>
` '2026-04-30' 23:59:59.9999999', ` <br>
` '2026-05-31' 23:59:59.9999999', ` <br>
` '2026-06-30' 23:59:59.9999999', ` <br>
` '2026-07-31' 23:59:59.9999999', ` <br>
` '2026-08-31' 23:59:59.9999999', ` <br>
` '2026-09-30' 23:59:59.9999999', ` <br>
` '2026-10-31' 23:59:59.9999999', ` <br>
` '2026-11-30' 23:59:59.9999999', ` <br>
` '2026-12-31' 23:59:59.9999999', ` <br>
` );  `

觀念: <br>
舉例，對(2021,2022)來說會建立3個 Partition:<br>
Partition 1 : <= 2021<br>
Partition 2 : == 2022<br>
Partition 3 : >= 2023<br>

### 4. 建立 Partition Scheme，對所有分區對應同一 filegroup (名稱:Partition_Scheme_CLAIM_TIME)
`CREATE PARTITION SCHEME Partition_Scheme_CLAIM_TIME` <br>
`AS PARTITION Partition_Function_CLAIM_TIME` <br>
`ALL TO ([FG_2026]);` <br>

觀念: <br>
TO ( , , ) 指的是每個 Partition 所對應的 Filegroup，而 Partition 是前面 Function 所建立出來

### 5. 建立 Partition Table，結構要與原始的表一致 (名稱:Players_Stats_Partition)
`CREATE TABLE AVI.DFIMG_GRO (` <br>
`GROUP_NAME VARCHAR(64) NOT NULL,` <br>
`TARGET_PATH VARCHAR(1024) NOT NULL,` <br>
`CLAIM_TIME datetime2(6) NULL` <br>
`)` <br>
`ON Partition_Scheme_CLAIM_TIME (CLAIM_TIME);`
