# SELECT resolves piles

[Pull Request #87](https://github.com/ArnoldSmith86/virtualtabletop/pull/87)

When a SELECT points to a pile widget, it doesn't add a pile reference to the Collection, but instead references the cards within the pile.

# ROTATE allows to add or set the rotation of a widget

[Pull Request #66](https://github.com/ArnoldSmith86/virtualtabletop/pull/66)

New Parameter:
* mode: _add_ / _set_ - specifies whether the current rotation is set to the given angle or increased/decreased by the angle (defaults to add)
{
  "func": "ROTATE",
  "holder": "<holderID>",
  "mode": "set",
  "angle": 90
}

# SELECT mode defaults to "set"

[Pull Request #83](https://github.com/ArnoldSmith86/virtualtabletop/pull/83)

The current default "add" caused a lot of confusion, so the default is going to be changed to "set" instead.

# Improvements to the order in which widgets are moved with MOVE and MOVEXY

[Pull Request #84](https://github.com/ArnoldSmith86/virtualtabletop/pull/84)

This PR deals with the question whether cards should be moved one by one or in bulk, as the outcome is quite different in terms of the resulting stacking order. Quite likely, a _mode_ parameter will be introduced to allow for more flexibility.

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

# ROTATE parameter mode

[Pull Request #74](https://github.com/ArnoldSmith86/virtualtabletop/pull/74)

`ROTATE` can now be set to `add` to (default) or `set` the rotation of a widget.

Example:

```JSON
{
  "func": "ROTATE",
  "holder": "myHolder",
  "mode": "set",
  "angle": 90
}
```

# SELECT now supports relation in, SELECT parameter type

[Pull Request #75](https://github.com/ArnoldSmith86/virtualtabletop/pull/75)

With `SELECT` you can now specify `"relation": "in"` and it will select all widgets that have their given `property` in the array you specify with parameter `value`.

There's also a new shortcut parameter `type` that let's you quickly filter by widget type **in addition** to the `property`-`relation`-`value` combo.

Example:

```JSON
{
  "func": "SELECT",
  "type": "card",
  "property": "cardType",
  "relation": "in",
  "value": [ "type1", "type2" ]
}
```
