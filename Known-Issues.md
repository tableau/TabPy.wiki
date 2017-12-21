## Tabpy installation fails with _"Anaconda-Installer.exe not found"_

During Tabpy-Server install by setup.exe provided from Git-Hub: 
If Windows Power Shell BitsTransfer is not allowed by network proxy, Anaconda-Installer.exe will not be download.

In setup.bat following command is issued:
•	64bit
powershell -Command "Import-Module BitsTransfer; Start-BitsTransfer https://repo.continuum.io/archive/Anaconda-2.3.0-Windows-x86_64.exe $PWD\Anaconda-Installer.exe"
•	32bit
powershell -Command "Import-Module BitsTransfer; Start-BitsTransfer https://repo.continuum.io/archive/Anaconda-2.3.0-Windows-x86.exe $PWD\Anaconda-Installer.exe"
 
it fails with error:
_Start-BitsTransfer : HTTP status 407 : Proxy Certification Required_


## Resolution
Change proxy setting to allow BitsTransfer or, install Anaconda first and install tabpy-server referring  to Manual Installation of following link:

Manual Installation
[https://github.com/tableau/TabPy/blob/master/server.md#manual-installation](https://github.com/tableau/TabPy/blob/master/server.md#manual-installation)

## Additional Links
- [https://www.tableau.com/about/blog/2017/1/building-advanced-analytics-applications-tabpy-64916 ](https://www.tableau.com/about/blog/2017/1/building-advanced-analytics-applications-tabpy-64916 )
- For  the Japanese Community: [https://community.tableau.com/docs/DOC-10160](https://community.tableau.com/docs/DOC-10160)

