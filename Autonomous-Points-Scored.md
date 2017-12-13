# autoPoints
**This function is used in Example20.cpp found [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples)**
## Use
Writes the number of autonomous points scored to a strings. Returns true on success and false on failure.
## Definition
`bool autoPoints(curlpp::Easy& request, const std::string& AuthKey, const std::string& matchKey, const std::string& teamKey, std::string& points);`  
**Defined in TBAmatch.hpp**
## Paramaters
1. request: an object of type curlpp::Easy
2. AuthKey: the authorization Key as defined [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/wiki/Important-Notes-on-using-TBA-API#access-tokenauth-key)
3. matchKey: the match key
4. teamKey: the team key
5. points: the string that the number of points scored will be written to