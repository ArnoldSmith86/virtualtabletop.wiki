# Button operation COMPUTE

[Pull Request #26](https://github.com/ArnoldSmith86/virtualtabletop/pull/26)

Adds a new operation `COMPUTE`. Can be used to change the contents of variables and looks like this:

```JSON
{
  "func": "COMPUTE",
  "operation": "+",
  "operand1": 2,
  "operand2": 3,
  "operand3": 3,
  "variable": "result"
}
```
## Valid operations

<details>


<summary>Operators</summary>

- `+`
- `-`
- `*`
- `**`
- `/`
- `%`
- `<`
- `<=`
- `==`
- `!=`
- `>=`
- `>`
- `&&`
- `||`
- `!`

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators>
</details>

<details>
<summary>Math</summary>

- hypot
- max
- min
- pow
- sin
- cos
- tan
- abs
- cbrt
- ceil
- exp
- floor
- log
- log10
- log2
- round
- sign
- sqrt
- trunc
- E
- LN2
- LN10
- LOG2E
- LOG10E
- PI
- SQRT1_2
- SQRT2

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math>
</details>

<details>
<summary>String</summary>

- length
- toLowerCase
- toUpperCase
- trim
- trimStart
- trimEnd
- charAt
- charCodeAt
- codePointAt
- concat
- includes
- endsWith
- indexOf
- lastIndexOf
- localeCompare
- match
- padEnd
- padStart
- repeat
- search
- split
- startsWith
- toLocaleLowerCase
- toLocaleUpperCase
- replace
- replaceAll
- substr

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String>
</details>

<details>
<summary>Array</summary>

- getIndex
- setIndex
- length
- from
- isArray
- concatArray
- pop
- reverse
- shift
- sort
- findIndex
- includes
- indexOf
- join
- lastIndexOf
- slice
- push
- unshift

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array>
</details>

# Holder property dropLimit

[Pull Request #38](https://github.com/ArnoldSmith86/virtualtabletop/pull/38)

Adds a new property `dropLimit` to holders. If the player drags a widget the holder will not be a valid drop target if it already contains more or equal the amount of widgets than what is defined in `dropLimit`.

The default is `-1` and treated as "no limit".

Example:

```JSON
{
  "type": "holder",
  "dropLimit": 1
}
```

# Card property faceCycle

[Pull Request #39](https://github.com/ArnoldSmith86/virtualtabletop/pull/39)

Adds a new property `faceCycle` to cards. It's the same as already implemented for BasicWidgets.

Example:

```JSON
{
  "type": "card",
  "faceCycle": "random"
}
```

# Reverse initial order of SORT

[Pull Request #40](https://github.com/ArnoldSmith86/virtualtabletop/pull/40)

This changes the behaviour of `SORT`. The difference is that if multiple widgets have the same value in the property referenced by `key`, their order relative to each other shouldn't be reversed after sorting anymore.

# Widget property owner supports arrays

[Pull Request #43](https://github.com/ArnoldSmith86/virtualtabletop/pull/43)

Changes the `owner` property to allow multiple owners (for example two people press a button "I'm Spymaster" in Codenames and they both see the secret card).

This only becomes useful in combination with pull request #26 because that includes array operations.

Example:

```JSON
{
  "owner": [ "Arnold", "Raphael" ]
}
```

# CLICK parameter count

[Pull Request #48](https://github.com/ArnoldSmith86/virtualtabletop/pull/48)

If you use buttons as functions, you can use this parameter to click them multiple times. This makes it possible to read the count of clicks from a variable.

Example:

```JSON
{
  "func": "CLICK",
  "count": 4
}
```

# "Split pile"

[Pull Request #49](https://github.com/ArnoldSmith86/virtualtabletop/pull/49)

Click the number on top of a pile, enter the desired number of cards and click `Split pile`. The selected number of cards will be separated from the pile and moved 60px above it.
