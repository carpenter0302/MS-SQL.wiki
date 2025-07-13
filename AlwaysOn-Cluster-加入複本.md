### 1. 完整還原
RESTORE DATABASE [FDCDB] FROM  DISK = N'\\10.xx.xx.xx\dbs_sqldbbak\TYCEAPDB03\FDCDB\FDCDB_backup.bak' WITH  FILE = 1,  NORECOVERY,  NOUNLOAD,  REPLACE,  STATS = 5
### 2. 交易還原(用powershell產出還原SQL)
$path = "\\10.xx.xx.xx\dbs_sqldbbak\TYCEAPDB03\FDCDB" <br>
 $items = Get-ChildItem -Path $path -File FDCDB_backup_2024_05_31_*.trn | Sort-Object <br>
 foreach ( $item in $items ) { <br>
    echo "RESTORE LOG [FDCDB] FROM  DISK = N'$path\$item' WITH  FILE = 1,  NORECOVERY,  NOUNLOAD,  STATS = 10" <br>
 }  
### 3. 移除舊複本
### 4. add replica to BAG (UI)

## Hint

### 架設 AlwaysON 時候的常見問題
* https://dotblogs.com.tw/jamesfu/2020/11/02/troubleshoot-always-on    
