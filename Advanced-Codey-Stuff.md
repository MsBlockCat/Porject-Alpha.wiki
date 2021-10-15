Here's the framework stuff created to make making this game simpler, make the experience more consistent, and make the game take up less space!



# Display Stuff That Takes Up Part Of The Screen

## Stuff.HitEnter(int);
Hits enter on the player's screen "int" times.
### Example:
`Stuff.HitEnter(5);` hits enter 5 times.

## Stuff.Divider();
Puts a divider (made of 110 dashes) on the player's screen, taking up one line. The next on screen text will be on the next line.
### Example:
`Stuff.Divider();` puts 110 dashes on screen.

## Stuff.PotentialDebugMenu();
If debug mode (boolean `Stuff.DebugMode`) is enabled, this'll show a useful menu to help figure out why something isn't working right.
### Example:
`Stuff.PotentialDebugMenu();`, if `Stuff.DebugMode` is true, will show the debug menu on screen.


# Full Screen Menus

## Stuff.ScreenSizeRecommendation(boolean);
Shows the calibration screen, where the player can make sure their screen is adjusted to the right size so stuff in game looks right. If "boolean" is true, some basic game interaction stuff is explained to the player to help them if it's their first time playing. This takes up the whole screen.
### Example:
`Stuff.ScreenSizeRecommendation(false);` shows the player the screen calibration menu, without the built in gameplay tutorial.

## Stuff.SettingsMenu();
Pulls up the settings menu for the player. This will take up the whole screen.
### Example:
`Stuff.SettingsMenu();` shows the settings menu.

## Stuff.Credits();
Pulls up the credits for the player. This will take up the whole screen.
### Example:
`Stuff.Credits();` shows the credits.

## Stuff.AboutMenu();
Pulls up the about menu for the player, which gives info about the game. This will take up the whole screen.


# Saving and Loading Stuff

## Stuff.SaveGame();
Saves the player's progress (current story branch, location, items acquired, etc.) in game to "Game Code/Saves/Save.txt". It even creates the save file if it's missing! This can be loaded with `Stuff.LoadSaveFile();`.
### Example:
`Stuff.SaveGame();` saves the player's progress in the game.

## Stuff.ResetSave();
Resets the player's progress (current story branch, location, items acquired, etc.) in game by replacing data in "Game Code/Saves/Save.txt" with "Game Code/Default Save.txt".
### Example:
`Stuff.ResetSave();` resets the player's progress in the game.

## Stuff.LoadSaveFile();
Loads the player's progress from when they last saved. Saves are made with `Stuff.SaveGame();`.
### Example:
`Stuff.LoadSaveFile();` loads the player's progress in the game from when they most recently saved.


# Converters

## Stuff.StringToInt(string);
Converts "string" to an integer. The "string" can also be a char!
### Example:
`Stuff.StringToInt("22") - Stuff.StringToInt('5');` converts the string 22 and the char 5 into ints, allowing them to be subtracted and become 17.

## Stuff.BooleanToInt(boolean);
Converts "boolean" to an integer. true is 1, false is 0.
### Example:
`Stuff.BooleanToInt(false) - Stuff.BooleanToInt(true)` gives 0 - 1, or -1.

## Stuff.IntToBoolean(int);
Converts "int" to a boolean. 1 is true, 0 is false.
### Example:
`if (Stuff.IntToBoolean(1))` gives true.


# Story Stuff

## Stuff.PlayerChoice(string1, string2, string3, string4);
Supports 1 to 4 strings, aka choices. Shows the player these choices, and lets them choose one. It then returns the choice the player chooses. Has fancy dynamic grammar to have a natural feeling to it. Please note that only one of these can be used per story location.
### Example:
`switch (Stuff.PlayerChoice("potatoes", "cheese", "lasagna"))` might show to the player "You can decide between potatoes, cheese, or lasagna." It will only let the player and code move on when "potatoes", "cheese", or "lasagna" are typed in. Then, you would have `case "potatoes":`, `case "cheese":`, and `case "lasagna":` do stuff.

## Stuff.StoryEnding();
Properly ends the story, and gives the user an option to return to the menu when they're ready.
### Example:
`Stuff.StoryEnding();` would be used after an ending to the story.

# Typers

## Stuff.typeln(string);
Types out "string" on screen at the speed (integer `Stuff.FancyTypingSpeed`) chosen by the player. The next text displayed will be on the next line. Basically a fancier version of `System.out.println();`.
### Example:
'Stuff.typeln("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".

## Stuff.TypeLine(string);
Types out "string" on screen at the speed (integer `Stuff.FancyTypingSpeed`) chosen by the player. The next text displayed will be on the next line. Basically a fancier version of `System.out.println();`.
### Example:
'Stuff.TypeLine("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".

## Stuff.type(string);
Types out "string" on screen at the speed (integer `Stuff.FancyTypingSpeed`) chosen by the player. Basically a fancier version of `System.out.print();`.
### Example:
'Stuff.type("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".

## Stuff.Type(string);
Types out "string" on screen at the speed (integer `Stuff.FancyTypingSpeed`) chosen by the player. Basically a fancier version of `System.out.print();`.
### Example:
'Stuff.Type("My name is Bob and I like cheese");' will type "My name is Bob and I like cheese".


# Random Integer Picker

## Stuff.RandomInt(int1, int2);
Gives back a random integer between "int1" and "int2", inclusive. If nothing is inside the (), `Stuff.RandomInt()` defaults to a random number between 1 and 10, inclusive. Please note that only one of these can be used per story location, and it can't be used outside the story.
### Example:
`Stuff.RandomInt(1, 100)` will give back a random integer between 1 and 100, including the possibility of 1 and 100.


# Wait...er

## Stuff.Wait(int);
Waits "int" milliseconds before continuing along the code.
### Example:
`Stuff.Wait(500);` will stop stuff for half a second before continuing.