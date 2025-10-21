# This page is still being drafted. Nothing in here is effective yet

PR #2581 will improve buggy code and will create a Legacy Mode to prevent existing games from breaking. This page will be updated when that PR is merged.



## Overview

Legacy Mode is one of the ways VTT is able to continuously evolve without breaking existing games. Many bug fixes are done behind the scenes and do not need any sort of explanation. Other changes are handled through [[Version Upgrades]]. For those, older games that use the deprecated behavior are automatically updated by VTT. But some bug fixes are more complicated and not easily handled through the versioning system. That is where Legacy Mode comes in. The basic idea is that each major bug fix will get a checkmark in the Game Settings. Game Settings are available in Edit mode in the menu on the right. Under Game Settings, you will see each of the bug fixes listed next to a checkbox that can be switched on or off. The default when creating a new game is to have the Legacy Mode settings disabled. All games created before (fill in the date of v18 due to [PR #2581](https://github.com/ArnoldSmith86/virtualtabletop/pull/2581)) have Legacy Mode enabled by default so they will not change behavior. When any Legacy Mode feature is active, there will be a badge with the number of active features indicated.

## User Actions

Be careful when copying or editing games that have one or more Legacy Mode features active. The changes can be subtle and difficult to detect when just copying and pasting code. Test and test again. If in doubt, it is okay to leave the same Legacy Mode features checked in the new or modified game.

If you have made changes to a game with Legacy Mode features, tested it, and are confident that it will work without Legacy Mode, uncheck the box for that mode under Game Settings and click the red and white Remove button. This will remove that Legacy Mode setting from the game forever. This cannot be undone.

## Legacy Mode Features

> ### Convert numeric `var` parameters to numbers
**Problem:** Whenever you used a string in a var expression that consisted of only digits, it was converted to a number.

A common pitfall was storing a widget `id` in an array and later trying to `SELECT` it using the stored `id`. Because `id`s are randomly generated alphanumeric strings, this would fail for some unlucky widgets that received an all-numeric `id`.

**Change:** Numbers in strings remain strings and are not converted to numbers. Exception: all basic math operations (`+`, `-`, `*`, `/`, `**`, and `%`) will still convert numbers as strings to numbers.

**Implemented:** (date) with [PR #2581](https://github.com/ArnoldSmith86/virtualtabletop/pull/2581))

_Example 1:_

```
var a = [],
var a = push '1'
```

_Old result:_ `[1]`<br>
_New result:_ `['1']`

_Example 2:_
```
var b = '12' + '34',
```

_Old result:_ `46`<br>
_New result:_ `46`<br>

Use `concat` when you want to combine one or more strings instead of using `+`. So in example 2, if you wanted the result to be 1234, then use: `var b = '12' concat '34'`.

> ### Use 1 as default for `var` parameters
**Problem:** When you called a function in a var expression, every parameter not provided was set to 1.

**Change:** Parameters that are not provided (or are null or undefined) are set to 0.

**Implemented:** (date) with [PR #2581](https://github.com/ArnoldSmith86/virtualtabletop/pull/2581))

_Example 1:_
```
var a = +,
```

_Old result:_ `2`<br>
_New result:_ `0` and an error message

_Example 2:_
```
var b = 'This is a string' slice ${someVariableThatDoesNotExist}
```

_Old result:_ `""`<br>
_New result:_ `"This is a string"`
