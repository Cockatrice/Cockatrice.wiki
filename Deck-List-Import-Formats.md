When using the <kbd>Load Deck from Clipboard</kbd> option in Cockatrice, there are certain formats that you must follow to get expected results.

How the parser works:
* Empty lines are ignored
* Lines that begin with <kbd>//</kbd> are ignored
* You may denote the start of the sideboard by typing <kbd>Sideboard</kbd>
* You may denote sideboard cards by beginning the line with <kbd>SB:</kbd>
* You may denote the number of cards by either typing <kbd>Z</kbd> or <kbd>Zx</kbd>, where <kbd>Z</kbd> is any integer

***

How a line can be formatted: **[SB:] Z[x] CardName**<br>
Examples:
* 2 Plains
* 3x Forest
* SB: 1 Island
* SB: 3x Mountain

***
Example Valid Deck Lists

```
3 Island
2 Mountain
Sideboard
1 Forest
2 Mountain
```
```
3 Island
2 Mountain
SB: 1 Forest
SB: 2 Mountain
```
```
3x Island
2x Mountain
Sideboard
1x Forest
2x Mountain
```
```
3x Island
2x Mountain
SB: 1x Forest
SB: 2x Mountain
```

