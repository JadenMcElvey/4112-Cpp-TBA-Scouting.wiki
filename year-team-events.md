# yearTeamEvents
**This function is used in Example13.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes a team's event keys of a specific year to a vector of string. Returns true on success and false on failure.
## Definition
`bool yearTeamEvents(curlpp::Easy& request, const std::string& AuthKey, const std::string& teamKey, const std::string& year, std::vector<std::string>& events);`  
**Defined in TBAteam.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. teamKey: the team's team key
4. year: the year of the wanted events
4. events: the vector that the event keys will be written to