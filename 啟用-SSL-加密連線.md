### 1.查看 SQL Server 帳戶名稱
打開 MMC > SQL SERVER組態管理員 > SQL SERVER 服務 > SQL SERVER (MSSQLSERVER) > 右鍵`內容`
### 2.啟動強制加密
打開 MMC > SQL SERVER組態管理員 > MSSQLSERVER的通訊協定 > 右鍵`內容` > Force Encryption 選 true
### 3.檢視 SQL Server 是不是用 SSL 來連線
SELECT encrypt_option FROM sys.dm_exec_connections WHERE session_id = @@SPID





