# Version Upgrades
Some changes to VTT require all added games to be upgraded/migrated to a newer version. The difference to a regular server update is that a Version Upgrade affects the JSON in your uploaded VTT files, so it's no longer compatible with earlier versions of VTT*. If you need to make changes, we will announce the process in Discord before implementing a major change so you have time to ask questions or prepare your games for the change (if needed). Relatively minor changes are discussed in the individual pull requests if you are interested. They will be implemented when ready and announced in Discord after the fact.

We will try our best to make the migration process painless for you, so existing games don't break. With each version upgrade, we will explain the change and explicitly tell you what actions (if any) you may want to take. If you do notice any unexpected problems after an upgrade, let us know in Discord. 

(*) If all you do is make and play games on the virtualtabletop.io website, you don't have to worry about version compatibility. You may only experience issues if you try to play a v23 game in an environment that still runs v19 for example.

## v24 (implemented 2026-08-26)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#3152](https://github.com/ArnoldSmith86/virtualtabletop/pull/3152)

Clicking a scoreboard now opens a control for the cell that was clicked, and the new `scoreEntry` property says which control (see [[Widgets#entering-scores]]). Its default is `auto`, so the file updater writes `"scoreEntry": "pane"` into every scoreboard of an older game — `pane` is the pop-up edit pane those games were built around, so they keep behaving the way they did, and the new behaviour applies to boards written from now on. The one board the updater cannot reach is one a game *builds* at runtime (an `ADD` with `"type": "scoreboard"`, or a `CLONE` of a JSON template rather than of an existing board): it is created after the file has been updated and so takes the new default. Add `"scoreEntry": "pane"` to the operation if you want the edit pane there. The scoreboards in the public library were all set to `"scoreEntry": "auto"` as part of the change.

## v23 (implemented 2026-08-23)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#3028](https://github.com/ArnoldSmith86/virtualtabletop/pull/3028)

Replaces the `SWAPHANDS` operation with [[SHIFT|Functions#shift]], which passes the contents of any list of holders and seats on instead of only the hands of the seats around the table. The file updater rewrites every `SWAPHANDS` as the `SHIFT` it always was (adding `"keepOrder": false`, since that was the old default, and a `SELECT` where `source` listed the seats explicitly), so games keep behaving the way they did.

## v22 (implemented 2026-08-10)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#3104](https://github.com/ArnoldSmith86/virtualtabletop/pull/3104)

`dragLimit` can now describe its area with expressions and conditions instead of only four fixed numbers (see [[Widgets#global-properties-for-every-widget]]). As part of that, a side written explicitly as `null` (`"dragLimit": { "minX": null }`) means "no limit on that side" rather than clamping at 0 as it used to. The file updater writes the 0 into games that were saved with such a `null`, so they keep the limit they had; only a `null` written from now on lifts the limit.

## v21 (implemented 2026-02-12)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#2634](https://github.com/ArnoldSmith86/virtualtabletop/pull/2634)

Adds text, image, and icon support to holders. Implements a new [[Legacy Mode]] for older games that had text, image, or icon properties on holders.

## v20 (implemented 2025-12-11; updated 2025-12-14)
Breaking Changes / Required Actions: **Review potential spacing problems if using the JSON Editor to automatically convert html formatting to new style**<br>
Pull Request: [#2738](https://github.com/ArnoldSmith86/virtualtabletop/pull/2738)

Adds `white-space: collapse` to basic widget and card css. This should only impact widgets with html properties. The reason for making the change was to support better html editor formatting in [#2736](https://github.com/ArnoldSmith86/virtualtabletop/pull/2736). File updated updated to fix certain games in [#2773](https://github.com/ArnoldSmith86/virtualtabletop/pull/2773)

## v19 (implemented 2025-11-15)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#2729](https://github.com/ArnoldSmith86/virtualtabletop/pull/2729)

Changes html structure for cards and basic widgets. They render directly in the DOM instead of an iframe. Increases designer flexibility. Adds a new feature to [[Legacy Mode]].

## v18 (implemented 2025-10-22)
Breaking Changes / Required Actions: **Review the new wiki entry for [[Legacy Mode]]**<br>
Pull Request: [#2581](https://github.com/ArnoldSmith86/virtualtabletop/pull/2581)

Implements [[Legacy Mode]]. Also adds the first two features to Legacy Mode: (1) numbers as strings are left as strings and (2) null or undefined parameters get a value of 0.

## v17 (implemented 2025-01-09)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#2432](https://github.com/ArnoldSmith86/virtualtabletop/pull/2432)

Removes all usage of Google Material Icons and replaces with Google Material Symbols.

## v16 (implemented 2024-09-13)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1466](https://github.com/ArnoldSmith86/virtualtabletop/pull/1466)

Modifies how the `count` parameter works for MOVE, MOVEXY, FLIP, and ROTATE. The value 0 now moves/flips/rotates 0 cards. To make the function work on all of the cards, use "all." Positive numbers move that many cards. Negative numbers leave that many cards behind. The file updater converted any 0 values in those functions to "all".

## v15 (implemented 2023-11-16)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1942](https://github.com/ArnoldSmith86/virtualtabletop/pull/1942)

Adds the property `skipTurn` to all seats and defaults to false. This allows the `TURN` function to skip any seats with this property set to true. The file updater renamed any existing `skipTurn` properties (and the references to them in routines) to `skipTurnFileUpddater`.

## v14 (implemented 2023-10-01)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1829](https://github.com/ArnoldSmith86/virtualtabletop/pull/1829)

Adds the property `hidePlayerCursors` to all holders with `"childrenPerOwner": true`. This has the effect of hiding other players' cursors over "hand"-type holders.

## v13 (implemented 2023-04-09)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1033](https://github.com/ArnoldSmith86/virtualtabletop/pull/1033)

Fixes problems with the textArea height and scrollbars in label widgets. Safari browsers still do not work properly.

## v12 (implemented 2023-02-10)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1501](https://github.com/ArnoldSmith86/virtualtabletop/pull/1501)

Adds a new `dropShadow` property holders. While dragging a widget to a holder with `"dropShadow": true`, a temporary clone of the widget is added to the holder to visually indicate where that widget will be dropped.

## v11 (implemented 2023-01-19)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1527](https://github.com/ArnoldSmith86/virtualtabletop/pull/1527)

Adds a new parameter _resetOwner_ to MOVEXY. The new parameter defaults to true, but game behavior before this change acted as if the value was false. So the file updater added `"resetOwner": false` to all existing instances of MOVEXY.

## v10 (implemented 2023-01-18)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1524](https://github.com/ArnoldSmith86/virtualtabletop/pull/1524)

Grids now align by default using the widget's upper left-hand corner and a bug in the grid formula was fixed. The alignment location can be changed from the default by using _alignX_ and _alignY_, which reflect percentage change from the default location using 0 to 1.

## v9 (implemented 2023-01-01)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1436](https://github.com/ArnoldSmith86/virtualtabletop/pull/1436)

Changes all existing instances of the compute function `numericSort` to `numericStringSort`. The function remains unchanged and still sorts a combination of numbers and letters, treating numbers as strings.  This makes way for a new function `numericSort` which sorts numbers as numbers, including negative numbers which was not possible before.

## v8 (implemented 2022-11-08)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1357](https://github.com/ArnoldSmith86/virtualtabletop/pull/1357)

Adds `hoverInheritVisibleForSeat` and `hoverTarget` properties.  These work in connection with the `dragging` and `onlyVisibleForSeat` properties to hide widgets from other players that are being dragged over a properly configured holder. This creates an effect similar to `childrenPerOwner` that is used in hands but makes it available to every holder.

```JS
v7
"hoverInheritVisibleForSeat": (did not exist as a property).
Note: If `onlyVisibleForSeat` was set on widgets prior to v8, the file updater set "hoverInheritVisibleForSeat": false to preserve existing behavior

v8
"hoverInheritVisibleForSeat": true
```

## v7 (implemented 2022-09-05)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1267](https://github.com/ArnoldSmith86/virtualtabletop/pull/1267)

This PR modified the default "clickable" property for various widget types. The default is "true" for all types except decks and labels (as it was before the change except for holders). Holders were the main change and they now have "clickable":"true". Pre-existing games with the "clickable" property already set were not changed.

## v6 (implemented 2021-12-22)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#1036](https://github.com/ArnoldSmith86/virtualtabletop/pull/1036)

This updated the css and appearance for the default pin and pawn pieces in VTT.  The old pin is available as "legacyPinPiece" and the old pawn is available as "legacyClassicPiece."  (Note PR 1506 further changed the game pieces to svg files which also changes the default appearance, but that PR did not change the appearance for existing games).

## v5 (implemented 2021-11-30)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#174](https://github.com/ArnoldSmith86/virtualtabletop/pull/174)

This added the ability to use "dynamicProperties" on a face object of a card widget.

## v4 (implemented 2021-10-14)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#777](https://github.com/ArnoldSmith86/virtualtabletop/pull/777)

dropTargets set to an empty array (`[]`) have been altered to be an empty object (`{}`). After this change, a `dropTarget` of `[]` allows no widgets to be dropped, while a `dropTarget` of `{}` allows any widget to be dropped.

```JS
v3
"dropTarget": []

v4
"dropTarget": {}
```


## v3 (implemented 2021-05-19)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#307](https://github.com/ArnoldSmith86/virtualtabletop/pull/307)

The COMPUTE operation as well as the `applyVariables` parameter are removed and replaced by a new format that is very compact as well as easier to read and write. The RANDOM operation is replaced by the `randInt`function which behaves identically. All occurrences of the `COMPUTE` operation are translated automatically into the new format the first time an old room is loaded.

```JS
v2
{
  "func": "COMPUTE",
  "variable": "a",
  "operation": "+",
  "operand1": 2,
  "operand2": 2
},
{
  "func": "RANDOM",
  "variable": "r",
  "min": 1,
  "applyVariables": [
    {
      "parameter": "max",
      "variable": "myLimit"
    }
  ]
},
{
  "func": "LABEL",
  "label": "abcd",
  "applyVariables": [
    {
      "parameter": "value",
      "template": "hello {playerName}"
    }
  ]
},
{
  "func": "COMPUTE",
  "variable: "difference",
  "operation": "-",
  "applyVariables": [
    {
      "widget": "widgetID",
      "property": "y",
      "parameter": "operand1"
    },
    {
      "property": "y",
      "parameter": "operand2"
    }
  ]
}

v3
"var a = 2 + 2",
"var r = randInt 1 ${myLimit}",
{
  "func": "LABEL",
  "label": "abcd",
  "value": "hello ${playerName}"
},
"var difference = ${PROPERTY y of widgetId} - ${PROPERTY y}"
```

## v2 (implemented 2021-04-16)
Breaking Changes / Required Actions: **none**<br>
Pull Request: [#83](https://github.com/ArnoldSmith86/virtualtabletop/pull/83)

The default `mode` for `SELECT` button operations is changed to `"set"` (it used to be `"add"`). If your v1 based JSON isn't already configured to use a specific mode, it will be changed to explicitly use the `"add"` `mode` in order to ensure the game logic does not break. Also, `SELECT` functions that explicitly specified `"mode": "set"` will have that explicit specification removed.

_*Please note: if the `SELECT` mode is specified using the `${variableName}` syntax, you will need to check to make sure you are getting the results you expect.

Example change when _no_ mode had been specified:
```JS
v1
{
  "func": "SELECT",
  "source": "all",
  "property": "width",
  "relation": ">=",
  "value": 50,
  "collection": "myCollectionName"
}

v2
{
  "func": "SELECT",
  "source": "all",
  "property": "width",
  "relation": ">=",
  "value": 50,
  "collection": "myCollectionName",
  "mode": "add"
}
```
