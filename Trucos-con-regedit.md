****Welcome to the Trucos-regedit wiki!

**Deshabilitar y Habilitar los dispositivos USB**
Esta función hace imposible que se puedan conectar dispositivos al equipo usando los puertos USB.
Es una medida que permite extremar las medidas de seguridad en equipos con información delicada, al que tengan acceso varios usuarios.
DESHABILITAR USB
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\USBSTOR]
"Start"=dword:00000004
HABILITAR USB
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services\USBSTOR]
"Start"=dword:00000003


**Desinstalar programas directamente desde el Registro**
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
En el listado de carpetas numeradas busca la que contiene el programa a desinstalar, dos clic en el valor UninstallString y el contenido pégalo en la ventana de la consola de comandos, si la carpeta aun continua en el registro elimínala.