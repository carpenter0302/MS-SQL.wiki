## MDF 的壓縮介紹
* MDF 直接壓縮會導致頁面碎裂 (logical fragmentation)，影響查詢效能。所以壓縮後要進行索引重建 (rebuild) 解決碎裂問題。
## MDF 的壓縮/重建索引步驟
### 1. 查詢
SET NOCOUNT ON<br>