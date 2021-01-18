 ### CNE_02000 rule
* Identify fsms with fsm_detect command and dump the results in a file.
* Parse dump file to get the names of the fsms that yosys ignored.
* For each ignored fsm, set attribute "fsm_encoding" to "auto". Thus, they will be taken into account during the following steps.
* Extract and export fsms. Kiss2 files will be generated.
* By parsing the name of each kiss2 file, get the name of the corresponding fsm and the path of its source file.
* If the name of a fsm doesn't comply with the convention (defined by a regex), parse the source file to get the line where the signal encoding the fsm is declared, and raise an issue.

### STD_03900 rule
* 