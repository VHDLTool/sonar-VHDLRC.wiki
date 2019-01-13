### Build environment  
java 1.8  
[maven](https://maven.apache.org)

### Donwload the source code
```console
git clone https://github.com/Linty-Services/VHDL-RC.git
```
or get the source code in [the lastest release](https://github.com/Linty-Services/VHDL-RC/releases)  

### Load your own configuration for zamiacad
In `$VHDL_RC_HOME/sonar-vhdlrc-plugin/src/main/resources/configuration` put your own :  
* rc_config_selected_rules.xml
* rc_handbook_parameters.xml
* In `/HANDBOOK` :  
Replace existing files with the content of your handbook  
**The handbook xml ruleset must be named `handbook.xml`**    
![image](https://user-images.githubusercontent.com/28067697/51088515-f66abb80-1760-11e9-838c-fc78e2edf587.png)

