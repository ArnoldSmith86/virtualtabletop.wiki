# ExImprovements to click routines
[Pull Request #197](https://github.com/ArnoldSmith86/virtualtabletop/pull/197)

This allows any widget to have a `clickRoutine` and allows to use new routines (`changeRoutine`, `enterRoutine`, `leaveRoutine`) that are executed when a widget's property is changed or when a widget is added/removed (for holders). It also allows widgets to have additional custom Routines (e.g. `myRoutine`) that can be called using the new `CALL` operation. 

The `CALL` operation allows to run another routine in the same (or some other) widget. The called routine inherits variables and collections and can be executed in a loop (imitating a `for i=1 to n` command). It can be used as a function that eventually returns (optionally with a value) to the calling routine or as a jumping point to another routine (imitating if/else branches with the use of the skip parameter).

# New JSON Editor
[Pull Request #176](https://github.com/ArnoldSmith86/virtualtabletop/pull/176)

This introduces a new editing mode, initiated by pressing CTRL+J. More info to come.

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

# Widgets preserve text white space

[Pull Request #178](https://github.com/ArnoldSmith86/virtualtabletop/pull/178)
This presents white space characters on all widget text using css property `white-space:pre-wrap`.

# Skip supports variable names and changes to skipIF and doIF
[Pull Request #140](https://github.com/ArnoldSmith86/virtualtabletop/pull/140)

This allows skip to be used without applyVariables. Also introduces a name change to `skipIF`, complemented by `doif` which works exactly like `skipIF` but skips the operation when the variable does NOT evaluate to `true`. In case both are used, `skipIF` takes precedence.

# Card FaceTemplate supports css property

[Pull Request #121](https://github.com/ArnoldSmith86/virtualtabletop/pull/121)

This adds css property to faceTemplate elements and faceTemplate.objects elements. Also adds rotation property to faceTemplate.objects elements. Should behave similarly to these properties in widgets.

# SELECT mode defaults to "set"

[Pull Request #83](https://github.com/ArnoldSmith86/virtualtabletop/pull/83)

The current default "add" caused a lot of confusion, so the default is going to be changed to "set" instead.

# Improvements to the order in which widgets are moved with MOVE and MOVEXY

[Pull Request #84](https://github.com/ArnoldSmith86/virtualtabletop/pull/84)

This PR deals with the question whether cards should be moved one by one or in bulk, as the outcome is quite different in terms of the resulting stacking order. Quite likely, a _mode_ parameter will be introduced to allow for more flexibility.
