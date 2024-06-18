truncate會清除全部資料，因此當我們只想清除部分資料時，用以下作法:
### 1. 建立暫存表
Select * into [#暫存表] from [資料表名稱] where 條件<br>
* 如果沒有加#的話，就會創一個真正的資料表出來
### 2. 確認暫存表是否存在
Select * from [#暫存表]
### 3. 插入要保留的資料
INSERT INTO #Table_name ([欄位1],[欄位2])