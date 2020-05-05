Here's the framework stuff created to make making this game simpler, make the experience more consistent, and make the game take up less space!


# Display Stuff That Takes Up Part Of The Screen

## HitEnter(int);
Hits enter on the player's screen "int" times.
### Example:
`HitEnter(5);` hits enter 5 times.

## Divider();
Puts a divider (made of 110 dashes) on the player's screen, taking up one line. The next on screen text will be on the next line.
### Example:
`Divider();` puts 110 dashes on screen.

## PotentialDebugMenu();
If debug mode (boolean `DebugMode`) is enabled, this'll show a useful menu to help figure out why something isn't working right.
### Example:
`PotentialDebugMenu();`, if `DebugMode` is true, will show the debug menu on screen.


# Full Screen Menus

## ScreenSizeRecommendation(boolean);
Shows the calibration screen, where the player can make sure their screen is adjusted to the right size so stuff in game looks right. If "boolean" is true, some basic game interaction stuff is explained to the player to help them if it's their first time playing. This takes up the whole screen.
### Example:
`ScreenSizeRecommendation(false);` shows the player the screen calibration menu, without the built in gameplay tutorial.

## SettingsMenu();
Pulls up the settings menu for the player. This will take up the whole screen.
### Example:
`SettingsMenu();` shows the settings menu.

## Credits();
Pulls up the credits for the player. This will take up the whole screen.
### Example:
`Credits();` shows the credits.


# Saving and Loading Stuff

## SaveGame();
Saves the player's progress (current story branch, location, items acquired, etc.) in game to "Game Code/Saves/Save.txt". It even creates the save file if it's missing! This can be loaded with `LoadSaveFile();`.
### Example:
`SaveGame();` saves the player's progress in the game.

## LoadSaveFile();
Loads the player's progress from when they last saved. Saves are made with `SaveGame();`.
### Example:
`LoadSaveFile();` loads the player's progress in the game from when they most recently saved.


# Converters

## StringToInt(string);
Converts "string" to an integer. The "string" can also be a char!
### Example:
`StringToInt("22") - StringToInt('5');` converts the string 22 and the char 5 into ints, allowing them to be subtracted and become 17.

## BooleanToInt(boolean);
Converts "boolean" to an integer. true is 1, false is 0.
### Example:
`BooleanToInt(false) - BooleanToInt(true)` gives 0 - 1, or -1.

## IntToBoolean(int);
Converts "int" to a boolean. 1 is true, 0 is false.
### Example:
`if (IntToBoolean(1))` gives true.


# Fancy Choice Thing

## PlayerChoice(string1, string2, string3, string4);
Supports 1 to 4 strings, aka choices. Shows the player these choices, and lets them choose one. It then returns the choice the player chooses. Has fancy dynamic grammar to have a natural feeling to it.
### Example:
`PlayerChoice("potatoes", "cheese", "lasagna");` might show to the player "You can decide between potatoes, cheese, or lasagna." It will only let the player and code move on when "potatoes", "cheese", or "lasagna" are typed in.


# Typers

## typeln(string);
Types out "string" on screen at the speed (integer `FancyTypingSpeed`) chosen by the player. The next text displayed will be on the next line. Basically a fancier version of `System.out.println();`.
### Example:
'typeln("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".

## TypeLine(string);
Types out "string" on screen at the speed (integer `FancyTypingSpeed`) chosen by the player. The next text displayed will be on the next line. Basically a fancier version of `System.out.println();`.
### Example:
'TypeLine("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".

## type(string);
Types out "string" on screen at the speed (integer `FancyTypingSpeed`) chosen by the player.Basically a fancier version of `System.out.print();`.
### Example:
'type("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".

## Type(string);
Types out "string" on screen at the speed (integer `FancyTypingSpeed`) chosen by the player.Basically a fancier version of `System.out.print();`.
### Example:
'Type("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".


# Random Integer Picker

## RandomInt(int1, int2);
Gives back a random integer between "int1" and "int2", inclusive. If nothing is inside the (), `RandomInt()` defaults to a random number between 1 and 10, inclusive.
### Example:
`RandomInt(1, 100)` will give back a random integer between 1 and 100, including the possibility of 1 and 100.


# Wait...er

## Wait(int);
Waits "int" milliseconds before continuing along the code.
### Example:
`Wait(500);` will stop stuff for half a second before continuing.