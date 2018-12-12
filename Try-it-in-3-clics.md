### Required environment 
Windows 7/10 64 bit  &nbsp; &nbsp; &nbsp;   Linux Ubuntu 64 bit  
java 1.8  
  
**1**- [From the latest release]()  
Download `SonarQube-with-demo.zip`  
Donwload `rc-scanner.zip`  
     
**2**- [Launch the server](https://docs.sonarqube.org/7.4/setup/get-started-2-minutes/)  
  
**3**- Open a terminal in `sonarqube-x.x/demo_project/` and launch  
Windows  
```batch  
%SCANNER_HOME%\bin\rc-scanner.bat
```
Linux
```bash  
%SCANNER_HOME%/bin/rc-scanner
```
where %SCANNER_HOME% is the path to rc-scanner directory.    
You can check the project at [http://localhost:9000](http://localhost:9000)

