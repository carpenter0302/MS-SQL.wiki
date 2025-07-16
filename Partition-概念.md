## 情境

* 2025年底做歷史歸檔，把 EDADB 資料庫裡的 2025 資料歸檔至 EDADB2025，再清空 EDADB 且依月份切 Partition，2026 的資料只會寫進 EDADB <br>
* 歸檔資料庫不區分 Partition，並做一次性的 rebuild index + update statistics <br>
* 資料表: AVI.DFIMG_GRP，其中有個欄位: CLAIM_TIME 型態 datetime2 <br>
* 僅使用一個 Filegroups + 一個 .ndf 來儲存2026整年度資料 <br>

### 1. 停機後，完整備份 EDADB，並還原至 EDADB2025 資料庫

### 2. 刪除資料表
`DROP TABLE AVI.DFIMG_GRP;`

### 3. 建立 Filegroups (名稱:FG_2026)
`ALTER DATABASE EDADB ADD FILEGROUP FG_2026;`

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

### 5. 建立 Partition Function，依據月份切割 (名稱:Partition_Function_CLAIM_TIME)
`USE EDADB;` <br>
`GO`<br>
`CREATE PARTITION FUNCTION PF_CLAIM_TIME_2026 (datetime2(6))` <br>
`AS RANGE RIGHT FOR VALUES (` <br>
`'2026-02-01 00:00:00.000000',` <br>
`'2026-03-01 00:00:00.000000',` <br>
`'2026-04-01 00:00:00.000000',` <br>
`'2026-05-01 00:00:00.000000',` <br>
`'2026-06-01 00:00:00.000000',` <br>
`'2026-07-01 00:00:00.000000',` <br>
`'2026-08-01 00:00:00.000000',` <br>
`'2026-09-01 00:00:00.000000',` <br>
`'2026-10-01 00:00:00.000000',` <br>
`'2026-11-01 00:00:00.000000',` <br>
`'2026-12-01 00:00:00.000000'` <br>
`);`  <br>

觀念: <br>
RIGHT 的分割區都會包含最小值 <br>
舉例: (2026-02-01 00:00:00.000000,2026-03-01 00:00:00.000000)來說會建立3個 Partition <br>
Partition 1 : < 2026-02-01 00:00:00.000000 <br>
Partition 2 : 2026-02-01 00:00:00.000000 <= data < 2026-03-01 00:00:00.000000 <br>
Partition 3 : >= 2026-03-01 00:00:00.000000 

### 6. 建立 Partition Scheme，對所有分區對應同一 filegroup (名稱:Partition_Scheme_CLAIM_TIME)
`CREATE PARTITION SCHEME PS_CLAIM_TIME_2026` <br>
`AS PARTITION PF_CLAIM_TIME_2026` <br>
`ALL TO ([FG_2026]);` <br>

觀念: <br>
TO ( , , ) 指的是每個 Partition 所對應的 Filegroup，而 Partition 是前面 Function 所建立出來

### 7. 建立 Partition Table，結構要與原始的表一致
`CREATE TABLE AVI.DFIMG_GRP (` <br>
`GROUP_NAME VARCHAR(64) NOT NULL,` <br>
`TARGET_PATH VARCHAR(1024) NOT NULL,` <br>
`CLAIM_TIME datetime2(6) NULL` <br>
`)` <br>
`ON PS_CLAIM_TIME_2026 (CLAIM_TIME);`

## 之後維護，也就是2026年底完成2026的歸檔，要讓EDADB收2027的資料

清除 EDADB 舊的 Partition <br>
`DROP TABLE AVI.DFIMG_GRP;` <br>
`DROP PARTITION SCHEME PS_CLAIM_TIME_2026;` <br>
`DROP PARTITION FUNCTION PF_CLAIM_TIME_2026;` <br>
再由步驟3~步驟7，把 2026 改成 2027 即可
