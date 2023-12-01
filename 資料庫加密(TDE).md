* 1~4步驟都是建立主要金鑰與憑證，然後來加密資料庫
* 5~7步驟都是備份主要金鑰與憑證
### 1. 建立資料庫主要金鑰 (DMK)
USE master;<br>
GO<br>
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '#密碼#';<br>
GO<br>
>確認DMK<br>
SELECT name, algorithm_desc FROM sys.symmetric_keys;
### 2. 建立憑證 (Certificate)
CREATE CERTIFICATE #憑證名稱# WITH SUBJECT = 'TDECertificate';<br>
GO<br>
>確認Certificate<br>
SELECT name, pvt_key_encryption_type_desc, issuer_name FROM sys.certificates WHERE issuer_name = 'TDECertificate';
### 3. 建立資料庫加密金鑰 (DEK)
USE #DB#;<br>
GO<br>
CREATE DATABASE ENCRYPTION KEY <br>
WITH ALGORITHM = AES_256 <br>
ENCRYPTION BY SERVER CERTIFICATE #憑證名稱#;<br>
GO
### 4. 設定資料庫使用加密
ALTER DATABASE #DB#<br>
SET ENCRYPTION ON;<br>
GO<br>
>確認TDE是否已經啟用了 (Encryption State: 1 = OFF, 3 = ON)<br>
USE #DB#;<br>
GO<br>
SELECT DB_NAME(database_id)db_name, encryption_state, key_algorithm, key_length, encryptor_type<br>
FROM sys.dm_database_encryption_keys;
### 5. 備份服務主要金鑰 (SMK)
USE master;<br>
GO<br>
BACKUP SERVICE MASTER KEY<br>
TO FILE = 'D:\SQLBU\SMK.key'<br>
ENCRYPTION BY PASSWORD = '#密碼#';
### 6. 備份資料庫主要金鑰 (DMK)
BACKUP MASTER KEY<br>
TO FILE = D:\SQLBU\DMK.key<br>
ENCRYPTION BY PASSWORD = '#密碼#';
### 7. 備份憑證
BACKUP CERTIFICATE #憑證名稱# <br>
TO FILE = 'D:\SQLBU\TDECERT.cer'<br>
WITH PRIVATE KEY (<br>
FILE = 'D:\SQLBU\TDECERT.key',<br>
ENCRYPTION BY PASSWORD = '#密碼#'<br>
);