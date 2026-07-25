# YouTube-Video-Downloader
YouTube Video Downloader
Microsoft Windows [Version 10.0.18362.239]
(c) Корпорация Майкрософт (Microsoft Corporation), 2019. Все права защищены.

C:\Windows\system32>systeminfo | findstr /C:"OS Name" /C:"System Type" /C:"Total Physical Memory" /C:"Processor"
OS Name:                   Майкрософт Windows 10 Pro
System Type:               x64-based PC
Processor(s):              1 Processor(s) Installed.
Total Physical Memory:     12 168 MB

C:\Windows\system32>yt-dlp --version
'yt-dlp' is not recognized as an internal or external command,
operable program or batch file.

C:\Windows\system32>mkdir C:\yt-dlp

C:\Windows\system32>curl -L -o C:\yt-dlp\yt-dlp.exe https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
100 17.3M  100 17.3M    0     0  2542k      0  0:00:07  0:00:07 --:--:-- 4249k

C:\Windows\system32>C:\yt-dlp\yt-dlp.exe --version
2026.07.04

C:\Windows\system32>
