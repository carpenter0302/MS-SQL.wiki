### 1. 使用whoisactive砍掉有問題的session

### 2. 壓縮tempdb
物件總管>tempdb>`右鍵` 工作>壓縮>檔案

### 3. 通常有幾個cpu就有幾個tempdb，因此要把每個tempdb去做壓縮
檔案類型:資料
勾選:釋放未使用的空間

### 4. 以上方法無效就重啟主機