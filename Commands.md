# Commands
Commands are powerful tools which allow you to build and play more efficiently, make the game harder or easier, and much more. Because if their power, they require Cheats to be enabled, so you can know whether a world is legitimate or not.

Commands can currently only be run from the serial console of a connected computer. On-device command entering will be available in the future.

# Syntax
Commands, like lines of code, have to follow very specific rules to be valid. If not entered correctly, they may do unexpected things, or cause an error message. 

Knowing the *syntax* (the set of rules) of Mine++ commands is important if you want to use them.
## Command Names
Each command has a name. This name must be typed exactly and with no capital letters to work.
 
    fill ~-5 ~—5 ~5 ~5 43
    ^^^^
    command name
## Arguments
Arguments are the numbers or options given to a command to give it more information about what to do. These arguments can be coordinates, IDs, numbers of items, and more. Every function requires a specific number of arguments. If the wrong number is given, the command will return an error message: either

    (Command Name): Not enough arguments

or

    (Command Name): Too many arguments

Arguments are separated by spaces. If spaces are not included, multiple arguments may be interpreted as one.

Some types of arguments may allow special characters (like `~` and / or `-` for coordinates, and `b` or `B` for IDs), and will be deemed valid if the special characters are in the right places. Including the wrong special characters, or including them in parameters which don’t allow them, will cause an error message:

    (Command Name): Argument (number) is invalid

## Special Characters
As described in the last section, special characters can add special meaning to a number.
### Hyphen `-`
Including a hyphen before a number denotes that the following number is negative. This only works in coordinate arguments. It must be included *after* a `~`.
### Tilde `~`
Including a tilde before a coordinate number makes it a relative coordinate. 
> `~7~` as an x-coordinate will be interpreted as 7 blocks to the right of the player.
> 
> `~-2` as a y-coordinate will be interpreted as 2 blocks below the player.
### `b` or `B`
A `b` or a `B` before an ID causes it to be interpreted as binary. 
> `setblock 7 8 6` and `setblock 7 8 b110` do the same thing (`b110` is equal to 6 in decimal).