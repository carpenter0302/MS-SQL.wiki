# SQL Server 層級 (加入複本)
* 適用於該節點要重新部署，該副本磁碟爆掉或出問題 <br>
* 重新接回需做完整+交易還原

### 1. 完整還原
RESTORE DATABASE [FDCDB] FROM  DISK = N'\\10.xx.xx.xx\dbs_sqldbbak\TYCEAPDB03\FDCDB\FDCDB_backup.bak' WITH  FILE = 1,  NORECOVERY,  NOUNLOAD,  REPLACE,  STATS = 5
### 2. 交易還原(用powershell產出還原SQL)
$path = "\\10.xx.xx.xx\dbs_sqldbbak\TYCEAPDB03\FDCDB" <br>
 $items = Get-ChildItem -Path $path -File FDCDB_backup_2024_05_31_*.trn | Sort-Object <br>
 foreach ( $item in $items ) { <br>
    echo "RESTORE LOG [FDCDB] FROM  DISK = N'$path\$item' WITH  FILE = 1,  NORECOVERY,  NOUNLOAD,  STATS = 10" <br>
 }  
### 3. 移除舊複本
SSMS → Always On 可用性群組 → 可用性副本 → 右鍵移除
### 4. add replica to BAG (UI)

## Hint

### 架設 AlwaysON 時候的常見問題
* https://dotblogs.com.tw/jamesfu/2020/11/02/troubleshoot-always-on


# Windows Failover Cluster 層級 (加入複本)
* 適用於要 Window OS 升級
* 重新接回不需做還原

### 1. [Standby] SQL Server 服務暫停
到 mmc. 點選暫停服務

### 2. [Primary] 把 [Standby] 先清空角色再撤出

`Suspend-ClusterNode -Name tycdbsdbt05` <br>
`Remove-ClusterNode -Name tycdbsdbt05` <br>

### 3. [Primary] 重新接回 [Standby]
`Add-ClusterNode -Name tycdbsdbt05 -Cluster tycdbsclu06`


# 升級 Windows Failover Cluster 層級
### 1. 確認 Cluster Level
PS C:\WINDOWS\system32> `Get-Cluster | Select ClusterFunctionalLevel`

### 2. 升級 Cluster Level
PS C:\WINDOWS\system32> `Update-ClusterFunctionalLevel`
