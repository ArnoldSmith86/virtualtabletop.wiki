# Collections for MOVE and MOVEXY
[Pull Request #373](https://github.com/ArnoldSmith86/virtualtabletop/pull/373)

This allows the use of the `collection` parameter as an alternative to the `holder` parameter and is part of an on-going effort to support collections in all operations.

# Bulk Uploading of Card Images
[Pull Request #369](https://github.com/ArnoldSmith86/virtualtabletop/pull/369)

This allows to bulk upload image files to create a custom deck. The "Add Widget" overlay shows a new "holder with empty deck" preset. In Edit Mode, you can edit the deck and find a "Upload Card Image(s)" button that allows you to select multiple files which will be automatically added to the deck.

# IF operation
[Pull Request #365](https://github.com/ArnoldSmith86/virtualtabletop/pull/365)

This introduces a new operation which checks a condition (a variable that is evaluated as true or false) and then branches into the corresponding thenRoutine or elseRoutine before continuing with the remaining operations in the current routine.

# Collections for ROTATE, SHUFFLE and SORT
[Pull Request #350](https://github.com/ArnoldSmith86/virtualtabletop/pull/350)

This allows the use of the `collection` parameter as an alternative to the `holder` parameter and is part of an on-going effort to support collections in all operations.

# Improved sorting for SORT and SELECT
[Pull Request #350](https://github.com/ArnoldSmith86/virtualtabletop/pull/350)

This allows the SELECT operations to sort the collection by some widget property, so you could for instance ensure that the widgets in the collection are sorted by their z-order. Additionally, this PR introduces new sorting options for alphanumeric values, so you can for instance ensure that the string values "1","2" and "10" are sorted in numerical order rather than letter-by-letter (which would result in "1","10","2").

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