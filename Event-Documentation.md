# Event Documentation
**All Event function are defined in TBAevent.hpp and thus require `#include TBAevent.hpp` before use.**
## General
The event functions are used for gathering data on specific FRC events. They generally gather data concerning an events matches or teams. The functions themselves have examples [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples) that demonstrate their use by writing the data they gather to the standard output stream. The event functions are used in examples 6-10. 
## Required Input
These functions require event keys which can be obtained by going [here](https://www.thebluealliance.com/events), selecting your event, and checking the portion of the URL after the last slash. For instance the URL after selecting 2017 gainseville GA as your event is https://www.thebluealliance.com/event/2017gagai so the event key for the 2017 gainseville GA event is 2017gagai.