# disqualifiedTeams
**This function is used in Example16.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes all the teams disqualified in a match to a vector of strings. Returns true on success and false on failure.
## Definition
`bool disqualifiedTeams(curlpp::Easy& request, const std::string& AuthKey, const std::string& matchKey, std::vector<std::string>& teams);`  
**Defined in TBAmatch.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. matchKey: the match key
4. teams: the vector that disqualified teams will be written to