### 1.將 C:\Program Files\Git\usr\ssl\certs\ca-bundle.crt 複製至 C:\Users\AD帳號名稱\Documents

@echo off<br>
copy "C:\Program Files\Git\usr\ssl\certs\ca-bundle.crt" "C:\Users\AD帳號名稱\Documents"

# certnew.cer的內容
-----BEGIN CERTIFICATE-----<br>
MIIFuTCCBKGgAwIBAgITewAABK7n1c0A8wQCJQAAAAAErjANBgkqhkiG9w0BAQsF<br>
ADBEMRMwEQYKCZImiZPyLGQBGRYDY29tMRowGAYKCZImiZPyLGQBGRYKd2luZm91<br>
bmRyeTERMA8GA1UEAxMId2luLXJvb3QwHhcNMjQwNzI2MDI0NTM2WhcNMjUwNzI2<br>
MDI0NTM2WjCBhDELMAkGA1UEBhMCVFcxDzANBgNVBAgTBlRhaXdhbjEPMA0GA1UE<br>
BxMGVGFpcGVpMSEwHwYDVQQKExhXaW4gU2VtaWNvbmR1Y3RvcnMgQ29ycC4xCzAJ<br>
BgNVBAsTAklUMSMwIQYDVQQDExp0cGVkYnNnaXQwMS53aW5mb3VuZHJ5LmNvbTCC<br>
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAO0Lawe0nzSQ8Jr34K9MmbsE<br>
gYbQVzISBlS8U9jBTKRez/e70IXkoS6nv1mvHCoMTJRhurdvqcrvpLC6y45BiF7n<br>
/k70iww1D+oHkC59UOD5JIohVk4Mvhuh/rVAdEflrZWaS4Ty3oClWF62vffd62WB<br>
3THtSwiY56IPf4Dg9WsEmDJBs/UjyV+yjJHjU6lvSGWdHHUctHzDOSIm86NvGc+H<br>
79VrirluPRDd4kPnbljUQuN5Vsv9Ia3JGp/Qu0oX+2hsJJ/rlqkmYQrc6Oc4IsPr<br>
MN/bqGsEdpBOeguuBOqxzdLN9ECY0sNOVXwXsI9OU0u90qAJdBtSQLGpYGn8kV8C<br>
AwEAAaOCAmEwggJdMCsGA1UdEQQkMCKCGnRwZWRic2dpdDAxLndpbmZvdW5kcnku<br>
Y29thwQKEgI5MB0GA1UdDgQWBBR0ICKiEgTCD4CuGUrVdGjgiT/q7TAfBgNVHSME<br>
GDAWgBR36ict8H099anmCUwUngHsbJHPyTCBzAYDVR0fBIHEMIHBMIG+oIG7oIG4<br>
hoG1bGRhcDovLy9DTj13aW4tcm9vdCxDTj1UUEVNSVNDQTAyLENOPUNEUCxDTj1Q<br>
dWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0<br>
aW9uLERDPXdpbmZvdW5kcnksREM9Y29tP2NlcnRpZmljYXRlUmV2b2NhdGlvbkxp<br>
c3Q/YmFzZT9vYmplY3RDbGFzcz1jUkxEaXN0cmlidXRpb25Qb2ludDCBvQYIKwYB<br>
BQUHAQEEgbAwga0wgaoGCCsGAQUFBzAChoGdbGRhcDovLy9DTj13aW4tcm9vdCxD<br>
Tj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049<br>
Q29uZmlndXJhdGlvbixEQz13aW5mb3VuZHJ5LERDPWNvbT9jQUNlcnRpZmljYXRl<br>
P2Jhc2U/b2JqZWN0Q2xhc3M9Y2VydGlmaWNhdGlvbkF1dGhvcml0eTASBgNVHRMB<br>
Af8ECDAGAQH/AgEAMA4GA1UdDwEB/wQEAwIBhjA7BgkrBgEEAYI3FQcELjAsBiQr<br>
BgEEAYI3FQiBk61yuZMihI2JMoTHkTeFqe8DDoGRlB/0xEYCAWQCAQkwDQYJKoZI<br>
hvcNAQELBQADggEBAFzUxmxXGq05Bl3D9gH2xf4VFapsIs94Otg9fvLxdfM8VgwC<br>
2VowilFF34cPzUpWMl6vA3uHmaljQlhw0T4Sdlj36OTQZQE2bGpLw0CLUhVStS3d<br>
SY+Pv9PT3Ifw3G95A4L7RUBuxXi+3jRtOgO7S5/SJrBf7WLurgPXvqGSkF/utVtE<br>
z4fgH8/aAIBmIwKCiu42zMmBRq+lYPaEMbFL3kYKf/tWnPEH1cgM0oe4Yjw+ysDP<br>
BXAHIjKPnUXP1hjVF48659R916SI2fcOHk7vMaFZUH/T9EblMyH8opX+nF55uqGc<br>
d9UAwlXjNRThvNVkUvV7j2MEdH+jkr8DCqppelE=<br>
-----END CERTIFICATE-----<br>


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
text1~text10<br>
echo %text1% >> D:\ca-bundle.crt<br>

有三個變數，text1、text2、text3值分別是1111、2222、3333，
用迴圈方式把這三個變數寫在D:\ca-bundle.crt的最後，一變數一行，
寫成bat檔

for %%i in (text1 text2 text3) do (<br>
    echo !%%i! >> "%filePath%"<br>
)


