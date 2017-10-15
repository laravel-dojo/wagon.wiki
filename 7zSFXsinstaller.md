# 7-zip 建置自動解壓縮檔

## 7-zip 自動解壓縮程式
* https://blog.miniasp.com/post/2009/01/09/How-to-setup-7-zip-to-build-SFX-installer.aspx

## 自動解壓縮時遇到「7-zip : unsupported method」的問題
* https://stackoverflow.com/questions/20822163/why-sfx-sevenzipsharp-7-zip-unsupported-method-when-extract
* http://afeng.logdown.com/posts/774817-7zip-sfxmaker-unsupported-method-solutions-solutions

## 設定 7-zip 壓宿時使用 LZMA 參數
* https://www.ibm.com/developerworks/community/blogs/6e6f6d1b-95c3-46df-8a26-b7efd8ee4b57/entry/how_to_use_7zip_on_linux_command_line144?lang=en

```
$ 7za.exe a -t7z -m0=lzma -mx=9 -mfb=64 -md=32m -ms=on 檔名.7z 資料夾名
```
## sfx 檔
* https://github.com/alur/WinUnionFS
