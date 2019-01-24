The rc-scanner is a modified sonar-scanner.  
It has been modified to embed an eclipse IDE instance and a workspace in a portable way.  
It is recommended to read [[how the rc-scanner works | How it works]] before making one.  
  
First, download [sonar-scanner](https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner) for your system.    
### Build rc-scanner  
[For Windows](#Build-rc-scanner-windows)  
[For Linux](#Build-rc-scanner-linux)  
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
Download Portable Eclipse at [SourceForge](https://sourceforge.net/projects/eclipse-neon-portable/)
and Portable Java:
* 64 Bit: https://portableapps.com/apps/utilities/java_portable_64
* 32 Bit: http://portableapps.com/apps/utilities/java_portable   

and install it following [this procedure](https://www.youtube.com/watch?v=mpVrj0Bf13Y).  
Basically unzip everything and copy portable java into /app/eclipse/java folder
### The rc directory
Create a rc directory and put the content of the portable eclipse in it:   
<img src="https://user-images.githubusercontent.com/28067697/51553526-5d7c2480-1e73-11e9-8dd2-e267a1da9695.png" width="150">  
  
## 3-Install the ZamiaCad plugin
Launch the Exlipse.exe located in `rc\App\eclipse` and set the default workspace at `..\..\Data\workspace`.  
⚠️ Do not launch the EclipsePortable.exe  
Install the ZamiaCad plugin following [this procedure](https://github.com/VHDLTool/Zamiacad-Rulechecker/wiki/Installation).

## [[4-Configure the project in the workspace | Configure the Zamia workspace]]  
## 5-The eclipsec.bat
Create a batch file eclipsec.bat that calls eclipsec.exe :  
> rc/App/eclipse/eclipsec.bat
```batch
@ECHO OFF
taskkill /IM eclipsec.exe
call %~dp0eclipsec.exe -clean -nosplash -application org.zamia.plugin.Check %*
```

Victory! you made it. 🏅 

# Build rc-scanner-linux
## 1-The rc-scanner
<img src="https://user-images.githubusercontent.com/28067697/51556670-227def00-1e7b-11e9-93a9-057b41e66d3a.png" width="100">  
   
Create a bash file in the bin folder next to sonar-scanner, name it rc-scanner:   
> rc-scanner 
```bash  
#!/bin/bash
DIR="$(cd "$(dirname "$0")" && pwd)"
$DIR/sonar-scanner -Dsonar.vhdlrc.scanner.home=$DIR/.. "$@" 
```
  
  
## 2-Assemble eclipse  
Download Eclipse Oxygen, which is natively portable.  
Create an `App `and a `Data `directory in an `rc` directory :  
  
<img src="https://user-images.githubusercontent.com/28067697/51556929-cff10280-1e7b-11e9-9f07-c189d2a4a5ad.png" width="150">  
  
Put the Eclipse Oxygen content in `rc/App/eclipse/`. (You should have eclispe runnable and eclipse.ini in `rc/App/eclipse/`)  

## 3-Install the ZamiaCad plugin
Launch the Exlipse.exe located in `rc\App\eclipse` and set the default workspace at `..\..\Data\workspace`.   
Install the ZamiaCad plugin following [this procedure](https://github.com/VHDLTool/Zamiacad-Rulechecker/wiki/Installation).  

## [[4-Configure the project in the workspace | Configure the Zamia workspace]] 

## 5-The eclipse_rc
Create a bash file eclipse_rc that calls eclipse :  
> rc/App/eclipse/eclipse_rc
```bash
#!/bin/bash
DIR="$(cd "$(dirname "$0")" && pwd)"
$DIR/eclipse -clean -nosplash -application org.zamia.plugin.Check "$@"
```  

Victory! you made it. 🏅 




