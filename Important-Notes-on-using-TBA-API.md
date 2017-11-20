# Access Token/Auth Key
An access token(also called an authorization key) is needed to use the TBA read API and detailed instructions for getting one are located [here](https://www.thebluealliance.com/apidocs#apiv3). When using the key in your project it should be written to a string variable as  
`?X-TBA-Auth-Key=YourKeyHere` so that it can be passed to the necessary functions.
# Documentation
## TBA API 
The full documentation on TBA API V3 is located [here](https://www.thebluealliance.com/apidocs) and [here](https://www.thebluealliance.com/apidocs/v3). This information is useful but most of it is unnecessary when using this project.
### Conventions
TBA API V3 returns data in JSON format.
## This Project
This project is documented throughout this wiki with in depth explanation of all parts of this project and how to use them. Also examples of each functions use have been written and are located [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples).
### Conventions
#### Functions
Most functions in this project change values directly because they are passed references to each variable instead of making copies. Keep this in mind when designing applications around this project. Also most functions in this project return boolean values. Because these functions get data from the internet it is possible for them to fail for a variety of reasons such as not having an internet connection or The Blue Alliance servers being down. Functions return boolean values based on whether or not they were successful at retrieving their data. If a function returns false it has failed to gather data; if a function returns true it has successfully retrieved and written data.
##### Examples
All examples use the following placeholder values except where otherwise stated. These value need to be replaced if you wish to use the examples to get data for yourself.

* 2017 Peachtree District (2017pch)
* 2017 Gainsevile, GA Event (2017gagai)
* 2017 Gainseville Match 9 (2017gagai_qm9)
* FRC Team 4112 (frc4112)
# Acknowledgments
* [jpbarrette](https://github.com/jpbarrette) - creator of cURLpp
* [Daniel Stenberg](https://daniel.haxx.se) - head of the curl project