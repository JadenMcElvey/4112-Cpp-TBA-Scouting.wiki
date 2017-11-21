# districtTeams
**This function is used in Example05.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes all the team keys of a district to a vector of strings. Returns true on success and false on failure.
## Definition
`bool districtTeams(curlpp::Easy& request, const std::string& AuthKey, const std::string& District, std::vector<std::string>& teams););`  
**Defined in TBAdistrict.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. District: the district key
4. teams: the vector that the event keys will be written to