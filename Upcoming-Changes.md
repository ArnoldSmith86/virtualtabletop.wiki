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