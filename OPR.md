# opr
**This function is used in Example07.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes pairs of team keys and oprs to a map that has first and second as strings. Returns true on success and false on failure.
## Definition
`bool opr(curlpp::Easy& request, const std::string& AuthKey, const std::string& eventKey, std::map<std::string, std::string>& oprs);`  
**Defined in TBAdistrict.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. eventKey: the event key
4. oprs: the map that teamkeys and oprs will be written to