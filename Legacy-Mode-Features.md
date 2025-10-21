# This page is still being drafted. Nothing in here is effective yet

PR #2581 will improve buggy code and will create a Legacy Mode to prevent existing games from breaking. This page will be updated when that PR is merged.



# List of Legacy Mode Features
Review the wiki for [[Legacy Mode]]. Click on the list below or scroll down to see a list of the available Legacy Mode features. They are listed in the order they were added to Legacy Mode.

* [Convert numeric var parameters to numbers](#Convert-numeric-var-parameters-to-numbers)
* [Use 1 as default for var parameters](#Use-1-as-default-for-var-parameters)

## Convert numeric `var` parameters to numbers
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

## Use 1 as default for `var` parameters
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
