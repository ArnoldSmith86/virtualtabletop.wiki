# Complete overhaul of COMPUTE and applyVariables
Pull Request: [#307](https://github.com/ArnoldSmith86/virtualtabletop/pull/307)

The COMPUTE operation as well as the `applyVariables` parameter are removed and replaced by a new format that is very compact as well as easier to read and write. The RANDOM operation is replaced by the `randInt`function which behaves identically.

```JS
  "var a = 2 + 2 // simple compute for variable a",
  "var r = randInt 1 ${myLimit} // compute with randInt function using a variable",
{
  "func": "LABEL",
  "label": "abcd",
  "value": "hello ${playerName}"
},
  "var difference = ${PROPERTY y of widgetId} - ${PROPERTY y} // compute with two properties, one of them of another widget"
```

See [[Dynamic Expressions]] for further details

# Collections for MOVE and MOVEXY
[Pull Request #373](https://github.com/ArnoldSmith86/virtualtabletop/pull/373)

This allows the use of the `collection` parameter as an alternative to the `holder` parameter and is part of an on-going effort to support collections in all operations.

# Card properties include properties of active face
[Pull Request #348](https://github.com/ArnoldSmith86/virtualtabletop/pull/348)

This allows to make use of properties in faceTemplates of cards, so you can for instance get a specific property for the currently active face of a Card. Also, this allows to set the `enlarge` property to true for the front and false for the back side of a card, so only the card front side gets enlarged on hover.

# Piles are no longer widgets
[Pull Request #174](https://github.com/ArnoldSmith86/virtualtabletop/pull/174)

This removes piles from the widget hierarchy and instead puts a property pile with the same value to each widget within a pile. It also introduces new widget properties:
```
      allowPiles: true, // set to false on a holder would prevent piles inside the holder
      pile: null,       // the reference to the pile
      pilesWith: null,  // cards have this set to { type: 'card' } and it can be used to make other things pileable
      pileOptions: {    // also "css" to customize the handle
        xOffset: 10,
        yOffset: 10
      }
```
