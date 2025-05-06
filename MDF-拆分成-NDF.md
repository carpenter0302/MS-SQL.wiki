### 情境
一個叫MLB_Players的資料庫，其中有個欄位叫year以datetime型態存放。把2022的資料拆分存放在ndf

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