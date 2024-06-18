truncate會清除全部資料，因此當我們只想清除部分資料時，用以下作法:
### 1. 建立暫存表
Select * into [#Table_name] from [資料表名稱] where 條件