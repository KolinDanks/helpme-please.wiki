cd ..\Windows Preinstallation Environment

copype.cmd amd64 C:\bootcd

dism /mount-image /imagefile:C:\bootcd\media\sources\boot.wim /mountdir:c:\bootcd\mount /index:1

dir C:\bootcd\mount

dir C:\bootcd\mount\dism.exe /s

dism /unmount-image /mountdir:C:\bootcd\mount /discard

MakeWinPEMedia.cmd /iso C:\bootcd C:\winpe.iso