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
