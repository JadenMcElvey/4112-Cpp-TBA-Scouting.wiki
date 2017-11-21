# wasDisqualified
**This function is used in Example17.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes whether or not a team was disqualified from a match to a bool. Returns true on success and false on failure.
## Definition
`bool wasDisqualified(curlpp::Easy& request, const std::string& AuthKey, const std::string& matchKey, const std::string& teamKey, bool& disqualified);`  
**Defined in TBAmatch.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. matchKey: the match key
4. teamKey: the team key
5. disqualified: the bool that will be written true if the team was disqualified and false if they were not disqualified