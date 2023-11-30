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
GO<br>
### 4. 設定資料庫使用加密
ALTER DATABASE #DB#<br>
SET ENCRYPTION ON;<br>
GO<br>
>確認TDE是否已經啟用了
USE #DB#;<br>
GO<br>