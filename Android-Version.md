# androidVer
**This function is used in Example01.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes the current version of the TBA android app to a string. Returns true on success and false on failure.
## Definition
`bool androidVer(curlpp::Easy& request, const std::string& AuthKey, std::string& version);`  
**Defined in TBAstatus.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. version: the string that will be written to