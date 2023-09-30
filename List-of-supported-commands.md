This is broken down in to 3 categories:

* Commands which can be run by themselves, for example `say`.
* Commands which are used to set a variable, for example `.length()`.
* Everything else (e.g. conditionals, setting variables).

# Command which can be run by themselves

## var

Creates / initialises a variable.

* Usage: `var myVarName`

## say

Says the variable or given text out in the message channel the user sent the command from.

* Usage (static): `say "Hello World!"`
* Usage (dynamic): `say myVariableHere`
* Usage (array): `say ["My static text here: ",myDynamicVarHere]`

## embedsay

Says the variable or given text out in the message channel the user sent the command from, using a neat embed.

* Usage (static): `embedsay "Hello World!"`
* Usage (dynamic): `embedsay myVariableHere`
* Usage (array): `embedsay ["My static text here: ",myDynamicVarHere]`

## dm

Sends a direct message to the user mentioned in the input message, or if there isn't one, the user who ran the command.

* Usage (static): `dm "Hello World!"`
* Usage (dynamic): `dm myVariableHere`
* Usage (array): `dm ["My static text here: ",myDynamicVarHere]`

# Commands which are used to set a variable

## random()

Gets a random number between 2 given values. These given values can either be static or dynamic.

* Usage: `myNumber = random(minvalue,maxvalue)`

If `minvalue` was 0 and `maxvalue` was 10. The `random` output could be anywhere between 0 and 9.

## context.guildname()

Gets the guild name of the guild (server) where the command was run.

* Usage: `serverName = context.guildname()`

## arg.username()

Gets the username of the user who ran the command (with no discriminator).

* Usage: `username = arg.username()`

## arg.userjoinedat()

Gets the date & time the user, who ran the command, joined the guild.

* Usage: `userjoined = arg.userjoinedat()`

## arg.usercreatedat()

Gets the date & time the user, who ran the command, created their account.

* Usage: `usercreated = arg.usercreatedat()`

## array.length()

Gets the length of a given array.

* Usage: `arrayLength = arrayVarName.length()`

If `arrayVarName` above had 10 items, this would store `10` in `arrayLength`.

# Everything else

## Setting a variable

Sets a variable to a given static or dynamic piece of data.

* Usage (static): `testVar = "Hello World!"`
* Usage (dynamic): `testText = testVar`
* Usage (command-based): `arrayLength = arrayVarName.length()`

## Conditional / if statements.

Checks for a specific condition, and then runs the code block if returns true.

Usage:
```
if {myVar = "Hello World!"}
    say "Hi my condition passed!"
endif
```

In the above example, if `myVar` is equal exactly to `Hello World!`, then it will say `Hi my condition passed!` in the server channel.