### 1.將 C:\Program Files\Git\usr\ssl\certs\ca-bundle.crt 複製至 C:\Users\AD帳號名稱\Documents

@echo off<br>
copy "C:\Program Files\Git\usr\ssl\certs\ca-bundle.crt" "C:\Users\AD帳號名稱\Documents"



### 2.用記事本編輯 C:\Users\AD帳號名稱\Documents\ca-bundle.crt ，把剛才複製的內容貼到最後


@echo off<br>
setlocal

set "source=C:\Program Files\Git\usr\ssl\certs\ca-bundle.crt"<br>
set "destination=C:\Users\AD帳號名稱\Documents\ca-bundle.crt"<br>
set "text=MIIFuTCCBKG"<br>

:: Copy the file<br>
copy "%source%" "%destination%"<br>

:: Append the text to the file<br>
echo %text% >> "%destination%"<br>

echo %text1% >> D:\ca-bundle.crt<br>

endlocal

### 3.打開 Git Bash，記得要兩個\
git config --global http.sslCAInfo C:\\Users\\AD帳號名稱\\Documents\\ca-bundle.crt<br>

@echo off<br>
start "" "C:\Program Files\Git\git-bash.exe" -c "git config --global http.sslCAInfo C:\\Users\\AD帳號名稱\\Documents\\ca-bundle.crt"


### 4.回家作業
1.把tpedbsgit01.crt放到C:\Users\%username%\Documents\<br>


:: 設置源文件和目標目錄<br>
set "sourceFile=tpedbsgit01.crt"<br>
set "destinationDir=C:\Users\%username%\Documents"<br>

:: 複製文件到目標目錄<br>
copy "%sourceFile%" "%destinationDir%\"<br>


2.tpedbsgit01.crt的內容共有10行字串，每一行分別寫入C:\Program Files\Git\usr\ssl\certs\ca-bundle.crt的最後面


