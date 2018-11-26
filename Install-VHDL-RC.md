### Required environment 
Windows 7/10 64 bit  &nbsp; &nbsp; &nbsp;   Linux Ubuntu 64 bit  
java 1.8  
SonarQube 6.7 &nbsp; [_-> I don't have SonarQube 6.7_](https://www.sonarqube.org/downloads/)

[From the latest release](/releases/latest),  
Download `sonar-vhdlrc-plugin.jar.zip`  
Download `rc-scanner.zip`

Put the downloaded jar in `$SONARQUBE_HOME/extensions/plugins`, removing any previous versions of the same plugins.  

### Install the scanner  
[_-> But I already have a sonar-scanner!_](#i-already-have-a-sonar-scanner-on-my-computer)
1. Expand the downloaded rc-scanner into the directory of your choice except `Programmes x86` or `Programmes Files`. We'll refer to it as `<install_directory>` in the next steps.
2. Update the global settings to point to your SonarQube server by editing `<install_directory>/conf/sonar-scanner.properties`:
```properties
#----- Default SonarQube server
#sonar.host.url=http://localhost:9000
```
3. Add the <install_directory>/bin directory to your path.
4. You can verify your installation by opening a new shell and executing the command 
```console 
sonar-scanner -h
``` 
(on Windows platform the command is sonar-scanner.bat -h) . You should get output like this:
```console
usage: sonar-scanner [options]
  
Options:
 -D,--define <arg>     Define property
 -h,--help             Display help information
 -v,--version          Display version information
 -X,--debug            Produce execution debug output
```
You are set for [your first analysis](Use-VHDL-RC) !  
  
### I already have a sonar-scanner on my computer  
It is not a problem, your can replace it because rc-scanner contains a sonar-scanner.  
Don't forget to add the `<install_directory>/bin` directory to your path,  
and you can still use 
```console
sonar-scanner
```
for non VHDL projects like java.