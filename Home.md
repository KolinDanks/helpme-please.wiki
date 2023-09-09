rd “C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment” /s /q

dir “C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit”


md “\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment”

dism /apply-image /imagefile:C:\images\Win10ADK.wim /name:WinPE /applydir:“C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment”

dir “C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment”
