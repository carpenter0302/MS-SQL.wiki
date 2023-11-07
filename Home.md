# 如何移動DB檔案(MDF、LDF)的位置
### 方法1
SELECT name, physical_name AS currentlocation, state_desc
FROM SYS.master_files
WHERE database_id = DB_ID(N'#DB_NAME#')

ALTER DATABASE #DB_NAME# SET OFFLINE WITH ROLLBACK IMMEDIATE

在作業系統下，將DB檔案(MDF、LDF)移到新位置

ALTER DATABASE #DB_NAME# 
MODIFY FILE ( NAME = #MDF Logical Name#,
              FILENAME = '#MDF Physical Name#'
			  )
			  
ALTER DATABASE #DB_NAME# 
MODIFY FILE ( NAME = #LDF Logical Name#,
              FILENAME = '#LDF Physical Name#'
			  )

ALTER DATABASE #DB_NAME# SET ONLINE
### 方法2
1.Table右鍵>工作>卸離
2.在作業系統下，將DB檔案(MDF、LDF)移到新位置
3.資料庫右鍵>附加，選新路徑的檔案，加入