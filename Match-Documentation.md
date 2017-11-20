# Match Documentation
**All Match function are defined in TBAmatch.hpp and thus require `#include TBAmatch.hpp` before use.**
## General
The match functions are used for gathering data on specific FRC events. They generally gather data concerning a matches outcome or participants. The functions themselves have examples [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples) that demonstrate their use by writing the data they gather to the standard output stream. The event functions are used in examples 16-26. 
## Required Input
### Match Key
These functions require match keys which can be obtained by going [here](https://www.thebluealliance.com/events), selecting your event, selecting your match, and checking the portion of the URL after the last slash. For instance the URL after selecting the first qualifier match at the 2017 gainseville GA event is https://www.thebluealliance.com/match/2017gagai_qm1 so the event key for the first qualifier match at the 2017 gainseville GA event is gagai_qm1.
### Team Key
Some of these functions require team keys which can be obtained by adding "frc" to the beginning of a team number. For instance the team key for FRC team 4112 is "frc4112".