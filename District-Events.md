# districtEvents
**This function is used in Example04.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes all the event keys of a district to a vector of strings. Returns true on success and false on failure.
## Definition
`bool districtEvents(curlpp::Easy& request, const std::string& AuthKey, const std::string& District, std::vector<std::string>& events);`  
**Defined in TBAdistrict.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. District: the district key
4. events: the vector that the event keys will be written to