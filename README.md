# Menu Version

## Description
Menu for choosing online dictionaries to look up words and phrases (through the Google Chrome console command). <br>
Run with ```python get_dicts.py```.

## Requirements 
- The [ConsoleListInterface](https://github.com/MihneaZar/ConsoleListInterface) for the MenuInterface class;
- The [PyYAML](https://pypi.org/project/PyYAML/) library for the main menu structure and the list of dictionary options.


## Dictionaries Menu
In the menu, the following options will be listed:
- 'Search': search a word or phrase on the selected online dictionaries, with the selected chrome options;
- Dictionary groups and chrome arguments: the list of dictionary groups and chrome command-line arguments, which can be selected or deselected to be active in the searches;
- 'Save selection': save the selected dictionary and chrome options to be auto-selected next time the program runs;
- 'Stop/Keep running after search': by default it is 'Stop' and the program will end after the first non-empty search; by switching it to 'Keep', the program will keep running after any search;
- 'Edit options': remove or add dictionary groups and chrome arguments from or to the list of selectable options; 
- 'Exit': quit application.


## Adding Dictionaries and Chrome Options
In the ```options.yaml``` file, additional dictionary groups and chrome command-line arguments can be added. <br>
For dictionary groups, a list of dictionary links needs to be provided (in YAML, a list item begins with "- "), with the ```{query}``` string in the place where the search query should be. <br>
For chrome arguments, a string with the chrome argument should be added (the entire list of arguments is [here](https://peter.sh/experiments/chromium-command-line-switches/)). <br>
A few examples are already present, with an entry for three English dictionaries, an entry for two Romanian ones, an entry for the [Reverso](https://context.reverso.net/traducere/engleza-romana/) English-Romanian translator, and one entry each for the ```-incognito``` and the ```/new_window``` chrome options.<br>

A few notes:
- the order of the entries in the ```options.yaml``` determines their order in the menu, and the order of dictionaries in a group determines the order in which they will be opened;
- as is shown with the ```_example```, entries can be removed from the menu by adding an ```_``` at the beginning of their name, without having to actually erase them;
- multiple chrome options can be added in the same entry simply by adding them with spaces in between.

## Direct Search from Command-Line
Adding ```--search``` (or simply ```-s```) as a command-line argument to the python script will prompt a direct search within the saved group of dictionaries, with the saved chrome arguments. <br>
On top of that, the argument ```--clear``` (or simply ```-c```) will clear the screen and prompt the direct search query at the same position as from the selection menu. 

## Additional Information
Only tested on Windows 11.

-------------------------------------------------------------------------

*Copyright (c) 2026 Mihnea Bogdan Zarojanu*
