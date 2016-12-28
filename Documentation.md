# Using IFuzzer
## Configuration
### Fuzzer Configurations  
Configure following in run.sh (bash script)  
* Parser Generation options (Place target language grammar files in langparser folder)
* JVM Options
* Add new options
* Remove/Modify existing options  

**run [options]** - run.sh has three options (default):  
"-g" Generation Fragments  
"-s" Target  
"-c < grammar spec file >" Generate Parser  

### Code Generation Configurations  
* All code generation related configurations must be updated or added in "ConfigFile.properties"
* Configuration file is mapped in "GECodeGenerator.py"

-- will be updated soon