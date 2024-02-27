### 查尋資料庫的復原模式
SELECT name DB, recovery_model_desc RecoveryModel<br>
FROM sys.databases;<br>
GO
### 釐清觀念
* 搬移DB使用MDF檔
* 還原DB使用BAK檔
### 可查看TABLE創建時間
SELECT * FROM  SYS.TABLE <br>
ORDER BY modify_date DESC
### MDF空間 vs D槽空間