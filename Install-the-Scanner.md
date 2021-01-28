### Install the scanner  
[_-> But I already have a sonar-scanner!_](#i-already-have-a-sonar-scanner-on-my-computer)
1. Expand the downloaded rc-scanner into the directory of your choice except `Programmes x86` or `Programmes Files`. We'll refer to it as `<install_directory>` in the next steps.
2. Update the global settings to point to your SonarQube server by editing `<install_directory>/conf/sonar-scanner.properties`:
```properties
#----- Default SonarQube server
#sonar.host.url=http://localhost:9000
```
3. Add the `<install_directory>/bin` directory to your path.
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

### Advanced usages
You can then [install Yosys](Install-Yosys-GHDL) and [install Gcov/GHDL](Install-Gcov-GHDL).

Yosys framework and GHDL enable advanced rules checking and Gcov GHDL provides code coverage of simulation test bench.

