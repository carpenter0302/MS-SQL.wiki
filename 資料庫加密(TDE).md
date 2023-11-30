### 1.建立資料庫主要金鑰 (DMK)
USE master;
GO
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '#密碼#';
GO
確認DMK
SELECT name, algorithm_desc FROM sys.symmetric_keys;

### 2.建立憑證 (Certificate)
CREATE CERTIFICATE #憑證名稱# WITH SUBJECT = 'TDECertificate';
GO