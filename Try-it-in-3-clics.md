### Required environment 
Windows 10 WSL 64 bit  &nbsp; &nbsp; &nbsp;   Linux Ubuntu 64 bit  &nbsp; &nbsp; &nbsp; Java 11  
  
**1**- [From the latest release](https://github.com/Linty-Services/VHDL-RC/releases)     
  
Download [sonar-vhdlrc-plugin.jar](https://github.com/Linty-Services/VHDL-RC/releases)   
Download [rc-scanner-x.x-[OS].zip](https://github.com/Linty-Services/VHDL-RC/releases)   
Download [sonarqube-7.9.x LTS version](https://www.sonarqube.org/downloads/)  
Download [plasma_demo.zip](https://github.com/Linty-Services/VHDL-RC/releases)  

Put the downloaded jar in `sonarqube-7.9.x/extensions/plugins`, removing any previous versions of the same plugins. 
     
**2**- [Launch the Sonarqube server](https://docs.sonarqube.org/7.9/setup/get-started-2-minutes/)  
  
**3**- Unzip the plasma_demo VHDL project, open a terminal in the folder`plasma_demo/` and launch  
Windows 10 WSL or Linux
```bash  
<PATH_TO_rc-scanner-x.x-linux>/bin/rc-scanner
```  
:warning:  _The analysis uses eclipse to run, so make sure no other eclipse process is running_   
  
You can check the project at [http://localhost:9000](http://localhost:9000)  
LOGIN : `admin`   
PW : `admin`  

You can then [install the scanner properly](Install-the-Scanner) to scan your own projects
