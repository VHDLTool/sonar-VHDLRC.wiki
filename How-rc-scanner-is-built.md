The rc-scanner is a modified sonar-scanner.  
It has been modified to embed an eclipse IDE instance and a workspace in a portable way.  
It is recommended to read [how the rc-scanner works](wiki/How-it-works) before making one.

# Build rc-scanner-windows
## 1-The rc-scanner.bat
<img src="https://user-images.githubusercontent.com/28067697/51551722-58b57180-1e6f-11e9-9d83-8d93ed5d532f.png" width="200">  
   
Create a batch file in the bin folder next to sonar-scanner.bat, name it rc-scanner.bat:   
> rc-scanner.bat 
```batch  
:: This script launches sonar-scanner.bat giving it its current location
@ECHO OFF
%~dp0sonar-scanner.bat  -Dsonar.vhdlrc.scanner.home=%~dp0.. %*  
```  
  
## 2-Assemble a portable eclipse
### Install Portable Eclipse
Eclipse is not portable natively, you need to assemble a portable instance:  
Download Portable Eclipse and Portable Java at [SourceForge](https://sourceforge.net/projects/eclipse-neon-portable/)  
and install it following [this procedure](https://www.youtube.com/watch?v=mpVrj0Bf13Y)  
### The rc directory
Create a rc directory and put the content of the portable eclipse in it:   
<img src="https://user-images.githubusercontent.com/28067697/51553526-5d7c2480-1e73-11e9-8dd2-e267a1da9695.png" width="150">  
  
## 3-Install the ZamiaCad plugin
Launch the Exlipse.exe located in `rc\App\eclipse` and set the default workspace at `..\..\Data\workspace`.  
⚠️ Do not launch the EclipsePortable.exe  
Install the ZamiaCad plugin following [this procedure](https://github.com/VHDLTool/Zamiacad-Rulechecker/wiki/Installation).

## [4-Configure the project in the workspace](Wiki/Configure-the-Zamia-workspace)  
## 5-The eclipsec.bat
Create a batch file eclipsec.bat that calls eclipsec.exe :  
> rc/App/eclipse/eclipsec.bat
```batch
@ECHO OFF
taskkill /IM eclipsec.exe
call %~dp0eclipsec.exe -clean -nosplash -application org.zamia.plugin.Check %*
```

Victory! you made it. 🏅 





