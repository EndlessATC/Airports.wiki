Some initial ideas on how to test airports, along with a resultant grade, which can determine whether or not a PR is completed:

Scoring: Any review starts at 0 points. Add or remove points at each step and check the table at the end for a score and grade.
1. Does the airport load? If it's doesn't, stop testing.
1. Does the airport load without any error messages? +0
1. Is the airport in the correct folder? +0
1. Does the airport have the correct ICAO code? Does it end with .txt? +0
1. Is there a properly-named <ICAO>_readme.txt in the same folder? +5
1. Does the airport graphically match the provided charts? +10
1. Are there appropriate '[configurations]' blocks? +5
1. Are the `airlines` region-specific? +5
1. Are the `sids` customized for the region? +5
1. Are `approach` and `transition` blocks utilized for appropriate STAR routes? +10
1. Does `[airport1]` match provided charts perfectly, as inside the game's [limitations](https://github.com/AdamJCavanaugh/EndlessATCAirports/wiki/Limitations)? +10
1. Do any secondary `[airport]`s match those charts? +5

Maximum available points: 55
Grade scale:
* F - 0-15 Generally, the airport has major errors that need immediate fixing
* D - 20-25 The airport is an improvement over the auto-generated one
* C - 30-35 The airport is somewhat realistic, but a little more work could go a long way
* B - 40-45 The airport is well done and it's clear extra effort has been put forth
* A - 50 All that remains is minor polishing work
* A+ - 55 No further improvements can be made without game engine updates.