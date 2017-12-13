# teamQualsAtEvents
**This function is used in Example16.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes all the match keys for all of a team's qualifier matches at an event to a vector of strings. Returns true on success and false on failure.
## Definition
`bool teamQualsAtEvent(curlpp::Easy& request, const std::string& AuthKey, const std::string& teamKey, const std::string& eventKey, std::vector<std::string>& matches);`  
**Defined in TBAteam.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. teamKey: the team key
3. eventKey: the event key
4. matches: the vector that match keys will be written to