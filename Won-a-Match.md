# didWin
**This function is used in Example28.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes whether or not a team won a match to a boolean variable. Returns true on success and false on failure.
## Definition
`bool didWin(curlpp::Easy& request, const std::string& AuthKey, const std::string& matchKey, const std::string& teamKey, bool& win);`  
**Defined in TBAmatch.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. matchKey: the match key
4. teamKey: the team key
5. win: the boolean variable that the outcome will be written to; true if the team won false if the team lost