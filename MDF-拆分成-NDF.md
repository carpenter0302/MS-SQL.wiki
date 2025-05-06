### 情境
一個叫MLB_Players的資料庫，其中有個欄位叫year以datetime型態存放。把2022的資料拆分存放在ndf

## 1. 建立新的檔案群組
`ALTER DATABASE MLB_Players` <br>
`ADD FILEGROUP FG_2022; `
