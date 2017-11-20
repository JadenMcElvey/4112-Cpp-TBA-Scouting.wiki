# District Documentation
**All District function are defined in TBAdistrict.hpp and thus require `#include TBAdistrict.hpp` before use.**
## General
The district functions are used for gathering data on specific FRC districts. They generally gather data concerning a districts events or teams. The functions themselves have examples [here](https://github.com/JadenMcElvey/4112-Cpp-TBA-Scouting/tree/master/Examples) that demonstrate their use by writing the data they gather to the standard output stream. The status functions are used in examples 4-5. 
## Required Input
These functions require district keys which can be obtained by going [here](https://www.thebluealliance.com/events), selecting your district at the top left, and checking the portion of the URL after the last slash. Your district key is the year plus the characters found in the URL. For instance the URL after selecting peachtree as your district is https://www.thebluealliance.com/events/pch so the district key for the peachtree district in 2017 is 2017pch. All district keys are listed below.
* Chesapeake: year + chs
* Indiana: year + in
* Israel: year + isr
* Michigan: year + fim
* Mid-Atlantic: year + mar
* New England: year + ne
* North Carolina: year + nc
* Ontario: year + ont
* Pacific Northwest: year + pnw
* Peachtree: year + pch