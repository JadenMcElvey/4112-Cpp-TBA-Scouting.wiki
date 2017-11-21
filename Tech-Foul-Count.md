# techFoulCount
**This function is used in Example21.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes the number of tech fouls made by a team to a string. Returns true on success and false on failure.
## Definition
`bool techFoulCount(curlpp::Easy& request, const std::string& AuthKey, const std::string& matchKey, const std::string& teamKey, std::string& fouls);`  
**Defined in TBAmatch.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. matchKey: the match key
4. teamKey: the team key
5. fouls: the string that the number of tech fouls made will be written to