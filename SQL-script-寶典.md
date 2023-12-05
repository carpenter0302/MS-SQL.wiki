### 查尋資料庫的復原模式
SELECT name DB, recovery_model_desc RecoveryModel<br>
FROM sys.databases;<br>
GO
### 釐清觀念
* 搬移DB使用MDF檔
* 還原DB使用BAK檔
