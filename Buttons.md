## Functions Overview
VTT offers the following functions (in alphabetical order) for buttons and any widget with _routines_:

* [CALL](#call) to execute a (sub-)routine
* [CLICK](#click) to trigger a mouse-click on widgets
* [CLONE](#clone) to duplicate a widget
* [COMPUTE](#compute) to determine a value based on computations
* [COUNT](#count) to determine the size of a _collection_
* [DELETE](#delete) to delete a widget
* [FLIP](#flip) to flip widgets to their next face
* [GET](#get) to get the property value of widgets
* [IF](#if) to execute operations based on a condition
* [INPUT](#input) to get a response from the user
* [LABEL](#label) to change the text of widgets
* [MOVE](#move) to move widgets into a holder
* [MOVEXY](#movexy) to move widgets to or on the surface (i.e. outside any holders)
* [RANDOM](#random) to determine a random number
* [RECALL](#recall) to move back cards into the holder they are related to
* [ROTATE](#rotate) to change the rotation of widgets
* [SELECT](#select) to create a _collection_ of widgets for subsequent operations
* [SET](#set) to change the property value of widgets
* [SHUFFLE](#shuffle) to rearrange the stacking order of widgets randomly
* [SORT](#sort) to rearrange the stacking order of widgets by order

Special parameters:
* [applyVariables](#applyVariables) to substitute any parameter in the operation
* [skip](#skip) to skip the operation under the given condition

Pre-defined variables:
* `playerName` - name of the player clicking the button
* `playerColor` - color of player clicking the button
* `activePlayers` - list of active players' names in room
* `thisId` - ID of the clicked button

Pre-defined collections:
* `thisButton` - a collection with the clicked button widget itself

[Link to code implementation](https://github.com/ArnoldSmith86/virtualtabletop/blob/main/client/js/widgets/button.js).

## Introduction

Widgets allow to perform a configurable sequence (a "routine") of "operations", such as dealing cards or flipping cards to a specific side. The property _clickRoutine_ contains a list of operations that is performed in step-by-step order when the widget is clicked.

Here's how flipping the top card of a holder to it's back side ("face") would look like in a button:

```JS
{
  "type": "button",
  "text": "Flip holder",
  "clickRoutine": [
    {
      "func": "FLIP",
      "holder": "<holderID>",
      "count": 1,
      "face": 0
    }
  ],
  "x": 758,
  "y": 721,
  "z": 11,
  "id": "2zye"
}
```

Each operation needs to be told the specific context in which it operates, so if you wanted to flip AND rotate the top card of a holder, the clickRoutine would be:

```JS
{
  "func": "FLIP",
  "holder": "<holderID>",
  "count": 1,
  "face": 0
},
{
  "func": "ROTATE",
  "holder": "<holderID>",
  "count": 1,
  "angle": 90
}
```

Oftentimes, you want to work with several items at once, like moving the entire card pile or dealing cards to multiple hands/holders. To this effect, some functions allow you to specify a _collection_ or a _holder_ parameter. You create (or extend) a _collection_ using the SELECT function.

* Use the _holder_ parameter when you want to work with the _content_ of one or more holders
* Use the _collection_ parameter when you want to work with the widgets themselves, rather than their content

To illustrate the difference:

```JS
//Rotate the content of a holder, leaving the holder as-is
{
    "func": "ROTATE"
    "holder": "<holderID>"
    "angle": 90
}

//Rotate the holder itself
{
    "func": "SELECT",
    "property": "id",
    "value": "<holderID>"
},
{
    "func": "ROTATE"
    "angle": 90
}

//Note that this is not working code, but just an illustration of principles
```

When working with holders, it is important to understand the concept of `dropTarget`: By default, a holder only accepts Cards to be dropped into the holder. You can set `dropTarget` to some other criteria or to empty in order to have the holder accept any type of widget. When using button operations that operate on a holder as a source (e.g. FLIP, MOVE, etc.), only those widgets that match the `dropTarget` are affected, leaving the other widgets inside the holder (where they could still be affected by players).

If you'd like to better understand a button routine, you may want to set the _debug_ property of the button to true in order to get an overlay after each click that lets you see how the button state changed after each operation.

---

## CALL

This function allows to run a custom routine defined in the same or another widget. It is most useful for "bundling" a sequence of operations that you want to use several times in order to avoid redundancy and improve readability. 

All collections and variables that exist at the time when the call is made are inherited by the sub-routine. Additional variables can be set ad-hoc using the _arguments_ parameter.

To return a value from the sub-routine to the calling routine, it must be stored in a variable called "result". Any other variables or collections used within the sub-routine are "forgotten" at the end of the sub-routine, so the calling routine continues in an unaltered state (with the exception of the variable designated for passing values).

Parameters:
* routine: _routine name_ - specifies the name of the routine to execute (routine names must end with "Routine")
* widget: _widget id_ - specifies the widget that contains the routine (defaults to the current widget)
* return: _true/false_ - if set to true, the called routine acts as a sub-routine which will return to the current routine (defaults to _true_)
* variable: _variable name_ - this variable stores the value passed from the called sub-routine (defaults to "result") 
* arguments: _JSON object_ - any properties of this object are passed as variables to the called routine (optional)

```JS
{
  "type": "button",
  "text": "Click me",
  "clickRoutine": [
    {
      "func": "CALL",
      "routine": "randomValueRoutine",
      "arguments": { 
        "min": -90,
        "max": 90
      }
    },
    {
      "func": "ROTATE",
      "holder": "<holderID>",
      "count": 999,
      "applyVariables": 
      [{
        "variable": "result",
        "parameter": "angle"
      }]
    }
  ],
  "randomValueRoutine": [
    {
      "func": "COMPUTE",
      "operation": "-",
      "applyVariables": [
        {
          "variable": "max",
          "parameter": "operand1"
        },
        {
          "variable": "min",
          "parameter": "operand2"
        }
      ],
      "variable": "range"
    },
    {
      "func": "COMPUTE",
      "operation": "random",
      "variable": "r"
    },
    {
      "func": "COMPUTE",
      "operation": "*",
      "applyVariables": [
        {
          "variable": "r",
          "parameter": "operand1"
        },
        {
          "variable": "range",
          "parameter": "operand2"
        }
      ],
      "variable": "r"
    },
    {
      "func": "COMPUTE",
      "operation": "round",
      "applyVariables":
        [{
          "variable": "r",
          "parameter": "operand1"
        }]
    },
    {
      "func": "COMPUTE",
      "operation": "+",
      "applyVariables":
        [{
          "variable": "r",
          "parameter": "operand1"
        }],
      "operand2": 1,
      "variable": "result"
    }
  ],
  "x": 758,
  "y": 721,
  "z": 11,
  "id": "2zye"
}
```

This example shows the use of a sub-routine to calculate a random value in a given range (expressed by _min_ and _max_) and then rotate all widgets in the given holder by this random value. Note that in the last step of the _randomValueRoutine_, the random value is stored in the variable "result" in order to pass it to the _clickRoutine_, in which it is then used for the ROTATE operation.

## CLICK

This function clicks widgets as if they were clicked by a player. 

When a collection is applied with the count parameter, each object in the collection is clicked once before repeating the procedure.

Parameters:
* collection: _collection name_ - specifies the collection of widgets to click (defaults to DEFAULT collection)
* count: _number_ - specifies how many times the click is triggered (defaults to 1)

```JS
{
  "func": "CLICK",
  "collection": "myCollectionName",
  "count": 2
}
```

## CLONE

This function creates copies of all widgets in a given collection, replicating all properties of the original (except for _id_). Optionally, new properties can be added to each clone, and the location of the clones can be offset from the location of the original.

In addition, each clone is given a property `clonedFrom: <id of original>`.

Note that if widgets in the source collection have children, those children will _not_ be cloned.

Parameters:
* source: _collection name_ - specifies the input source for the cloning process (defaults to _DEFAULT_)
* count: _number_ - the number of copies of each original to create (default: 1)
* xOffset: _number_ - the x offset applied to the cloned widget(s) relative to the position of the original widget (default: 0)
* yOffset: _number_ - the y offset applied to the cloned widget(s) relative to the position of the original widget (default: 0)
* properties: _array of properties_ - properties to be set in each cloned widget. Note that `applyVariables` can be used inside `properties`.
* collection: _collection name_ - specifies a collection to receive all the widgets created by this command (defaults to _DEFAULT_)


```JS
{
  "func": "CLONE",
  "source": "myCollection",
  "xOffset": 20,
  "yOffset": 20,
  "properties": [
    {
      "css": "background-color:red",
      "applyVariables": [
        { 
          "parameter": "width",
          "variable": "myComputedWidth"
        }
      ]
    }
  ],
  "collection": "myClones"
}
```

## COMPUTE

This function performs a computation with the given operands and stores the result in a variable.

Parameters:
* operation: _special_ - any one of the supported operations (see below)
* variable: _variable name_ - specifies the variable to store the result in (defaults to variable "COMPUTE").
* operand1: _number_, _string_ or _array_ (defaults to 1)
* operand2: _number_, _string_ or _array_ (defaults to 1)

Note that `slice`, `substr`, and optionally `randRange` make use of an `operand3` parameter (which defaults to 1).

<details>
<summary>General operations</summary>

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
<summary>Math operations</summary>

- abs
- cbrt
- ceil
- cos
- exp
- floor
- hypot
- log
- log10
- log2
- max
- min
- pow
- round
- sign
- sin
- sqrt
- tan
- trunc
- E
- LN10
- LN2
- LOG10E
- LOG2E
- PI
- SQRT1_2
- SQRT2

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math>
</details>

<details>
<summary>String operations</summary>

- charAt
- charCodeAt
- codePointAt
- concat
- endsWith
- includes
- indexOf
- lastIndexOf
- length
- localeCompare
- match
- padEnd
- padStart
- parseFloat
- repeat
- replace
- replaceAll
- search
- split
- startsWith
- substr
- toFixed
- toLocaleLowerCase
- toLocaleUpperCase
- toLowerCase
- toUpperCase
- trim
- trimEnd
- trimStart

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String>
</details>

<details>
<summary>Array operations</summary>

- concatArray
- findIndex
- from
- getIndex
- includes
- indexOf
- isArray
- join
- lastIndexOf
- length
- pop
- push
- reverse
- setIndex
- shift
- slice
- sort
- unshift

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array>
</details>

<details>
<summary>Randomizer operations</summary>

- randInt
- randRange

See <https://www.w3schools.com/python/ref_random_randint.asp> and <https://www.w3schools.com/python/ref_random_randrange.asp>
</details>
<details>
<summary>Miscellaneous operations</summary>

- parseFloat
- toFixed

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat> and <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed>
</details>


```JS
{
  "func": "COMPUTE",
  "operation": "+",
  "operand1": 2,
  "operand2": 3,
  "variable": "result"
}
```

## COUNT

This function determines the size of a _collection_ and stores the result in a _variable_.

Parameters:
* collection: _collection name_ - specifies the collection of widgets to counts (defaults to DEFAULT collection)
* holder: _holder id_ - specifies the holder that contains the widgets to count (optional)
* variable: _variable name_ - specifies the variable to store the result in (defaults to variable "COUNT").

```JS
{
  "func": "COUNT",
  "collection": "myCollectionName",
  "variable": "myVariableName"
}
```

## DELETE

This function removes all widgets in a given collection. It is primarily intended to remove cloned widgets, but can be used for any purpose.

Note that this function does _not_ delete any children of the widgets being deleted; any such children will be changed to be on the tabletop rather than in their now-deleted parent.

Parameters:
* collection: _collection name_ - specifies the collection containing the widgets to be deleted (defaults to _DEFAULT_)


```JS
{
  "func": "DELETE",
  "collection": "myCollection"
}
```

## FLIP

This function flips cards and basic widgets to the given face number (for "normal" cards, 0 would be the back and 1 would be the front). If no parameter _face_ is given, they will just be flipped to their "next" face, which is determined by the _faceCycle_ property ("forward", "backward" or "random").

Parameters:
* holder: _holderID_ (or an array) - specifies the holder that contains the widgets to flip (optional)
* collection: _collection name_ - specifies the collection of widgets to flip (default to DEFAULT collection)
* count: _number_ - limits the amount of flipped widgets (defaults to 1 if omitted; use 0 to indicate no limit)
* face: _number_ - specifies the target face number. When omitted, flips to the next or a random face as configured in the widgets _faceCycle_ property
* faceCycle: _forward_/_backward_/_random_ - allows to temporarily override the faceCycle property for this operation

```JS
{
  "func": "FLIP",
  "collection": "myCollection",
  "faceCycle": "backward"
}
```

```JS
{
  "func": "FLIP",
  "holder": "<holderID>",
  "count": 0,
  "face": 0
}
```
## GET

This function reads a given _property_ (default _id_) of a single widget - or determines an aggregated property value of multiple widgets in a _collection_ and stores the result in a _variable_.

Parameters:
* collection: _collection name_ - specifies the collection of widgets to use (defaults to DEFAULT collection). GET always works on the first widget of a collection.
* property: _property name_
* variable: _variable name_ - specifies the variable to store the result in (defaults to the name of the _property_ parameter).
* aggregation: _first / last / sum / average / median / min / max / array_ - specifies how the value is determined for multiple widgets (defaults to "first")
* skipMissing: _true / false_ - allows to skip properties that have no value (not even "" or 0)

```JS
{
  "func": "GET",
  "collection": "myCollectionName",
  "property": "width",
  "aggregation": "sum",
  "variable": "myVariableName"
}
```

## IF

This function checks a condition (e.g. is x >= 10 ?) that is evaluated as true or false, and then branches into the corresponding thenRoutine or elseRoutine before continuing with the remaining operations in the current routine.

Typically, you specify one or two operands (like _x_ and _10_ in the example above) and their relation (like _>=_). Alternatively, you can use the `condition` parameter to evaluate something that is computed outside the IF operation. 

Any variables or collections of the main routine are also available in the then/else routines and are affected by their operations as usual.

Parameters:
* condition: _number or string_ - a value that is evaluated as true or false (currently only useful in combination with applyVariables)
* relation: _==_ / _!=_ / _<_ / _<=_ / _>=_ / _>_ - the comparison operator for operand 1 & 2 (defaults to ==)
* operand1: _number or string_ - the value being compared to operand2 (currently only useful in combination with applyVariables)
* operand2: _number or string_ - the value to compare against (omitted to compare against `null`)
* thenRoutine: _routine_ - the routine to execute if the condition evaluated as true
* elseRoutine: _routine_ - the routine to execute if the condition evaluated as false

```JS
"clickRoutine": [
    {
      "func": "IF",
      "applyVariables": [
        {
          "parameter": "operand1",
          "variable": "aNumber"
        }
      ],
      "relation": ">=",
      "operand2": 4,
      "thenRoutine": [
        {
          "func": "SELECT",
          "property": "id",
          "mode": "set",
          "value": "flipThis"
        }
      ],
      "elseRoutine": [
        {
          "func": "SELECT",
          "property": "id",
          "mode": "set",
          "value": "flipThat"
        }
      ]
    },
    {
      "func": "FLIP"
    }
]
```
This example checks if the variable aNumber is equal or greater than 4. If yes, it selects widget "flipThis", else widget "flipThat". It then flips the selected widget.

## INPUT

This function shows an overlay with input controls so you can ask the user for input.

Parameters:
* header: _text_ - specifies the header text displayed at the top of the overlay.
* fields: _array of field definitions_ - specifies what type of input field to display and where to store the returned input

Field Definition Parameters:
* type: 
  * text: _displays text_ - stores nothing
  * checkbox: _displays a checkbox_ - stores true or false
  * color: _displays a color picker_ - stores a hex color code (e.g. for coloring gaming pieces)
  * number: _displays a number input field_ - stores integer value
  * string: _displays a text input field_ - stores a string
* label: _text_ - to be displayed next to the input field
* value: _various_ the initial value for the input field(for checkbox: true = checked, false = not-checked; defaults to false)
* min: _number_ - the lowest allowed value for a number input field
* max: _number_ - the highest allowed value for a number input field
* variable: _variable name_ - specifies the variable to store the value/result in

```JS
{
  "func": "INPUT",
  "header": "A header text for the overlay.",
  "fields": [
    {
      "type": "text",
      "text": "Stay a while and listen!"
    },
    {
      "type": "checkbox",
      "label": "Do you want to shuffle?",
      "variable": "shuffle",
      "value": true
    },
    {
      "type": "color",
      "label": "Which color would you like?",
      "variable": "myColor",
      "applyVariables": [{
           "parameter": "value",
           "variable": "playerColor"
      }]
    },
    {
      "type": "number",
      "label": "Which number do you like?",
      "variable": "myNumber",
      "value": 10,
      "min": 1,
      "max": 100
    },
    {
      "type": "string",
      "label": "Credit card?",
      "variable": "myCard",
      "value": "555-2483 63"
    }
  ]
}
```

## LABEL

This function changes the text (property) of widgets (only widgets of type _Label_ for now).

Parameters:
* label: _labelID_ (or an array) - specifies the widget(s) to be affected
* collection: _collection name_ - specifies the collection of widgets to change (default to DEFAULT collection)
* mode: _set_ / _inc / _dec_ / _append_ - specifies how the value should be treated (defaults to set)
* value: _string_ or _number_ - specifies the value to be applied (defaults to 0 for _set_/_append_ or 1 for _inc_/_dec_)


The _mode_ can be one of "set", "inc", "dec", and "append" (if left out, it will default to "set"). Setting it to "inc" or "dec" will always treat the current value as a number (defaulting to 0 if it is not).

The _value_ parameter can be a string or a number and if left out, it will default to 0.

```JS
{
  "func": "LABEL",
  "label": "<labelID>",
  "mode": "set",
  "value": 4
}
```

## MOVE

This function moves widgets into a target holder.

Parameters:
* from: _holderID_ (or an array) - specifies the holder(s) that contains the widgets to move
* ~~collection: _collection name_~~ - _not yet supported_
* to: _holderID_ (or an array) - specifies the holder(s) that widgets should be moved into
* count: _number_ - limits the amount of moved widgets (defaults to 1 if omitted; use 0 to indicate no limit)

The parameter _face_ can optionally set the face of the moved widgets to the given value (see FLIP). If omitted, the widgets will be left as they are.

```JS
{
  "func": "MOVE",
  "from": "<holderID>",
  "to": "<holderID>",
  "count": 0
}
```

## MOVEXY

This function moves widgets to a specific position on the surface (i.e. outside any holders). In case the widgets are currently contained in a another widget (e.g. pile or holder), they will be moved out before being moved to the given coordinates.

Parameters:
* from: _holderID_ (or an array) - specifies the holder that contains the widgets to move
* ~~collection: _collection name_~~ - _not yet supported_
* count: _number_ - limits the amount of moved widgets (defaults to 1 if omitted; use 0 to indicate no limit)
* x: _number_ - the x position on the surface (defaults to 0)
* y: _number_ - the y position on the surface (defaults to 0)

The parameter _z_ can optionally set the z-order of the widget. If omitted, the z-order will be determined automatically.

The parameter _face_ can optionally set the face of the moved widgets to the given value (see FLIP). If omitted, the widgets will be left as they are.

Please note that the moved widgets can form _piles_ as if they were moved by players. They will NOT be placed into any _holders_ though, even if the coordinates match perfectly. Use _MOVE_ for that.

```JS
{
  "func": "MOVEXY",
  "from": "<holderID>",
  "count": 2,
  "face": 0,
  "x": 100,
  "y": 100,
  "z": 100
}
```

## RANDOM

This function creates a random integer and stores it in a _variable_.

Parameters:
* min: _number_ - the lowest allowed value for a random number (defaults to 1)
* max: _number_ - the highest allowed value for a random number (defaults to 10)
* variable: _variable name_ - specifies the variable to store the value/result in (defaults to variable "RANDOM")
 

```JS
{
  "func": "RANDOM",
  "min": 0,
  "max": 5,
  "variable": "myVariableName"
}
```

## RECALL

This functions moves cards back into the holder they are associated with via _deck_. All cards belonging to that deck will be moved to the holder. _Do not use this operation on holders that have no deck!_

Note that cards are the only widgets with a deck property. In case you add this property to other widgets, they would be affected by this operation as well.

Parameters:
* holder: _holderID_ - specifies the holder that contains the widgets to recall
* owned: _true/false_ - determines whether cards belonging to a player (in their hand) are affected as well. The default is _true_, causing all cards of the deck to be moved.

```JS
{
  "func": "RECALL",
  "holder": "<holderID>",
  "owned": false
}
```

## ROTATE

This function changes the rotation of widgets. 

Parameters:
* holder: _holderID_ (or an array) - specifies the holder that contains the widgets to rotate
* ~~collection: _collection name_~~ - _not yet supported_
* angle: _number_ - specifies by how many degrees the widgets will be rotated (positive numbers indicate clockwise rotation; defaults to 90)
* count: _number_ - limits the amount of rotated widgets (defaults to 1 if omitted; use 0 to indicate no limit)
* mode: _set_ or _add_ - specifies whether the rotation is changed by or set to the given angle (defaults to add)

```JS
{
  "func": "ROTATE",
  "holder": "<holderID>",
  "count": 1,
  "angle": 90,
  "mode": "add"
}
```

## SELECT

This function identifies widgets that match the given criteria and stores the resulting widget references as a _collection_ for use in subsequent operations.

Note that when selecting _piles_ (e.g. by selecting _all_ from the surface), their content is added to the _collection_ instead of the _pile_ widgets themselves. This means that you cannot use _piles_ in a collection for subsequent operations, but greatly facilitates dealing with widgets without knowing whether they are currently stacked in a pile or not.

Parameters:
* source: _all_ or _collection name_ - specifies the input source for the selection process (defaults to _all_)
* type: _widget type_ - limits the selection to widgets of the given type (defaults to _all_)
* property: _property name_ - specifices the property to match against the criteria
* relation: < / <= / == / != / >= / > / in - specifies the comparator
* value: _any type_ (array for relation _in_)- specifies the value(s) to compare against (defaults to null)
* max: _number_ - limits the amount of selected widgets from source (defaults to 0 if omitted, indicating no limit)
* collection: _collection name_ - specifies the collection to be created/changed (defaults to DEFAULT collection)
* mode: _set_ / _add_  - "set" replaces any previously stored widgets in a collection, whereas "add" extends the collection


```JS
{
  "func": "SELECT",
  "source": "all",
  "property": "width",
  "relation": ">=",
  "value": 50,
  "max": 5,
  "collection": "myCollectionName",
  "mode": "set"
}
```

```
{
  "func": "SELECT",
  "type": "card",
  "property": "cardType",
  "relation": "in",
  "value": [ "type1", "type2" ]
}
```

## SET

This function changes the given widgets' property.

Parameters:
* collection: _collection name_ - specifies the collection of widgets to be affected (defaults to DEFAULT collection)
* property: _property name_ - specifies the property to be affected (defaults to "parent")
* relation: _'=' or any operation_ - specifies whether the values will be set or computed using the given operation
* value: _any type_ - specifies the value to apply (defaults to null, used as operand2 in COMPUTE operations)

```JS
{
  "func": "SET",
  "collection": "myCollectionName",
  "property": "width",
  "relation": "=",
  "value": 100
}
```

```JS
{
  "func": "SET",
  "collection": "myCollectionName",
  "property": "height",
  "relation": "+",
  "value": 20
}
```
SET can also be used to set the value of more complex objects and not just simple values. For example, to set the dropTarget:

```JS
{
  "func": "SET",
  "property": "dropTarget",
  "value": {
    "type": "card"
  }
}
```

## SHUFFLE

This function "shuffles" widgets, i.e. randomizes their stacking order (_z position_)

If widgets with various rotations and types happen to be in a holder, they will simply end up in a different order but not re-aligned. It is recommended to use this operation on holders that auto-align their content.

Parameters:
* holder: _holderID_ (or an array) - specifies the holder that contains the widgets to shuffle
* ~~collection: _collection name_~~ - _not yet supported_

```JS
{
  "func": "SHUFFLE",
  "holder": "<holderID>"
}
```

## SORT

This function rearranges widgets, i.e. it changes their stacking order (_z position_) according to the given sort criteria.

When sorted widgets have identical values, they retain their relative stacking order.

If widgets with various rotations and types happen to be in a holder, they will simply end up in a different order but not re-aligned. It is recommended to use this operation on holders that auto-align their content.

Parameters:
* holder: _holderID_ (or an array) - specifies the holder that contains the widgets to sort
* ~~collection: _collection name_~~ - _not yet supported_
* key: _propery name_ - specifies the widgets property by which the order should be determined
* reverse: _true/false_ - specifies the sort direction (false: from lowest to highest, true: from highest to lowest; defaults to false)

Note that the _key_ parameter can point to a custom property specifically created for sorting purposes (e.g. "rank"). For cards, the easiest way to define a different key per card is in the _cardTypes_ property of the deck. But you can also define a default in the _cardDefaults_ property of the deck or inside the actual widget (which you can't edit using the in-game editor).

Important: The property referenced in _key_ is used in a string comparison. So if you want to compare numbers, make sure they are padded with zeros ("02" or "002" rather than "2", because a string value of "11" is considered to be less than "2", as the first character of the string is of lower value).

```JS
{
  "func": "SORT",
  "holder": "<holderID>",
  "key": "<propertyName>",
  "reverse": false
}
```

## Special Parameters:

### applyVariables

If a variable holds a value that you wish to use as an operand of a button function, then writing for example
```JS
{
    "func": "SET",
    "height": "myVariable"
}
```
will not work as expected, since the height of the widgets in the collection will be set to the string `"myVariable"` rather than to the value contained in `myVariable`. The _applyVariables_ special function allows to apply the value of such a variable as illustrated here:
```JS
{
    "func": "SET",
    "applyVariables": [
        {
          "parameter": "height",
          "variable": "myVariable"
        }
    ]
}
```

_applyVariables_ uses two (or three) operands. One is always used to specify the _parameter_ to be populated, such as `"parameter": "height"` in the case of the example above. The other operand depend on whether you want to take the value from a _variable_, a widget _property_ or a _template_ (a string with one or more placeholders for variables).

Here are some examples for the use of each type:

#### parameter & variable

```JS
{
  "func": "INPUT",
  "fields": [
    {
      "type": "checkbox",
      "label": "Owned?",
      "variable": "myVariableName"
    }
  ]
},
{
  "func": "RECALL",
  "holder": "<holderID>",
  "applyVariables": [
    {
      "variable": "myVariableName",
      "parameter": "owned"
    }
  ]
}
```

In this example the_variable _myVariableName_ is used to control whether or not player owned cards are recalled: _applyVariables_ sets _RECALL_'s parameter _owned_ to _myVariableName_'s value (which was set prior using the _INPUT_ function).

Here is another example, in which the text property of a label is read and then applied to the height property of a button:

```JS
{
  "func": "SELECT",
  "property": "id",
  "value": "<labelID>"
},
{
  "func": "GET",
  "property": "text",
},
{
  "func": "SELECT",
  "property": "id",
  "value": "<buttonId>",
  "mode": "set"
},
{
  "func": "SET",
  "property": "height",
  "applyVariables": [
    {
      "parameter": "value",
      "variable": "text"
    }
  ]
}
```

Step-by-step explanation:
1) The _SELECT_ sets the context for subsequent operations, namely a widget with _id_ \<labelID\>. As it doesn't use a _collection_ parameter, it stores the reference in the default collection "DEFAULT".
2) The _GET_ reads the _text_ property of a widget. As it doesn't use a _collection_ parameter, it uses default collection "DEFAULT", which contains the reference to the label. _GET_ also doesn't use a _variable_ parameter, so the value is stored in a default variable name, which is named after the property name used in _GET_ - in this case "text"
3) The _SELECT_ switches context to a different widget, identified via the _id_ parameter. Again, it doesn't use a _collection_ parameter, so the reference is stored in "DEFAULT". However, it needs to use the _mode_ parameter with "set" otherwise, the reference would be added to the "DEFAULT" collection (as that's the default mode).
4) The _SET_ updates the _height_ property of a widget, again referring to the widget referenced in the "DEFAULT" collection (as no _collection_ is given). Normally, _SET_ would use a _value_ parameter to provide a value. By using the _applyVariables_ parameter, however, the _value_ parameter is instead populated with the contents of the variable "text".

#### parameter & property

If no _widget_ is given, the property refers to the clicked button itself. 

```
{
  "func": "COMPUTE",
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
```

This example calculates the difference between the y position of _widgetID_ and itself (the clicked button). It takes the _y_ property of `widgetID` as the first operand and its own _y_ property as the second operand for the calculation.

#### parameter & template

```
{
  "func": "LABEL",
  "label": "labelID",
  "applyVariables": [
    {
      "template": "hello {playerName}, you have color {playerColor} - enjoy the game!",
      "parameter": "value"
    }
  ]
}
```

This example sets a label text to a new value, using the current value of the variables _playerName_ and _playerColor_.

### skip

_Variables_ can be applied to a parameter _skip_ for every function (both low level and high level) and if they evaluate to something Javascript considers to be _true_ (pretty much everything but empty strings, zeros, false or null), this operation will be skipped.

Skip was the first way to realize conditional operations, so many games use that.  However, since the IF function was introduced, room designers should consider using IF as it has more functionality and is more intuitive.