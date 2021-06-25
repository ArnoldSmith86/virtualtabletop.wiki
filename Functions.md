## Functions Overview
VTT offers the following functions (in alphabetical order) for buttons and any widget with _routines_:

* [CALL](#call) to execute a (sub-)routine
* [CLICK](#click) to trigger a mouse-click on widgets
* [CLONE](#clone) to duplicate a widget
* [COUNT](#count) to determine the size of a _collection_
* [DELETE](#delete) to delete a widget
* [FLIP](#flip) to flip widgets to their next face
* [FOREACH](#foreach) to iterate over an object, array, string, or collection
* [GET](#get) to get the property value of widgets
* [IF](#if) to execute operations based on a condition
* [INPUT](#input) to get a response from the user
* [LABEL](#label) to change the text of widgets
* [MOVE](#move) to move widgets into a holder
* [MOVEXY](#movexy) to move widgets to or on the surface (i.e. outside any holders)
* [RECALL](#recall) to move back cards into the holder they are related to
* [ROTATE](#rotate) to change the rotation of widgets
* [SELECT](#select) to create a _collection_ of widgets for subsequent operations
* [SET](#set) to change the property value of widgets
* [SHUFFLE](#shuffle) to rearrange the stacking order of widgets randomly
* [SORT](#sort) to rearrange the stacking order of widgets by order

In addition, a special parameter, [skip](#skip), is provided to skip any of these operations under a given condition. This function is used in many existing games, but the `IF` statement now provides better functionality and is easier to understand. You should strongly consider using `IF` rather than `skip`.

Each routine begins with a number of predefined variables:
* `playerName` - name of the player clicking the widget
* `playerColor` - color of player clicking the widget
* `activePlayers` - list of active players' names in room
* `thisID` - ID of the clicked widget

Each routine begins with a predefined collection:
* `thisButton` - a collection with the clicked widget itself

`playerName` and `playerColor` can also be changed with functions.  For examples:
* `"var playerName = 'Steve'"` (To change `playerName` to Steve)
* `"var playerName = ${custom}"` (To change `playerName` to the variable `custom`)
* `"var playerColor = 'red'"` (To change `playerColor` to red)

[Link to code implementation](https://github.com/ArnoldSmith86/virtualtabletop/blob/main/client/js/widgets/widget.js).

## Introduction

A routine is a sequence of operations that is executed when a specific action happens. For example, you can define a _clickRoutine_ to be executed whenever a particular widget is clicked. You can also define a _thenRoutine_ and _elseRoutine_ for use in an `IF` statement (see below), arbitrarily named routines ending in the string _Routine_ for use with the `CALL` statement (see below), and _enterRoutine_ and _leaveRoutine_, which are executed when a widget enters or leaves the holder containing the definitions.

An operation is either an invocation of one of the functions listed above, and detailed below, or it is a `"var"` statement. `"var"` statements and the dynamic expressions used below are employed to define and use variables inside a routine. They are described in detail in the section on [[Dynamic Expressions]].


Here's what flipping the top card of a holder to its back side ("face") would look like in a button:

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

Each operation needs to be told the specific context in which it operates, so if you wanted to flip AND rotate the top card of a holder, the _clickRoutine_ would be:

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

When working with holders, it is important to understand the concept of `dropTarget`: By default, a holder only allows Cards to be dropped into the holder. You can set `dropTarget` to some other criterion, or to empty in order to have the holder accept any type of widget. When using button operations that operate on a holder as a source (e.g. FLIP, MOVE, etc.), only those widgets that match the `dropTarget` are affected, leaving the other widgets inside the holder (where they could still be affected by players). You can also set `dropTarget` to a value that does not occur, thus preventing any drops into the holder.

If you'd like to better understand a routine, you may want to set the _debug_ property of the widget to true in order to get an overlay after a click that lets you see how the variables & collections state changed after each operation. Note that at present the implementation of _debug_ has some restrictions:

  * The only way to get debug information in a `CLICK`ed button is to set the debug flag in that button and in no others in its parent tree.

  * When doing a `CALL`, if you want to get debug information from the called routine, you need to set _debug_ both in the widget containing that routine as well as in the top-level widget that results in the `CALL`.

---

## CALL

This function allows the execution of a custom routine defined in the same or another widget. It is most useful for "bundling" a sequence of operations that you want to use several times in order to avoid redundancy and improve readability. 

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
      "angle": "${result}"
    }
  ],
  "randomValueRoutine": [
    "var range = ${max} - ${min}",
    "var r = random",
    "var r = ${r} * ${range}",
    "var result = ${r} + ${min}"
  ],
  "x": 758,
  "y": 721,
  "z": 11,
  "id": "2zye"
}
```

This example shows the use of a sub-routine to calculate a random value in a given range (expressed by _min_ and _max_) and then rotate all widgets in the given holder by this random value. Note that in the last step of the _randomValueRoutine_, the random value is stored in the variable "result" in order to pass it back to the _clickRoutine_, in which it is then used for the ROTATE operation.  Note: for integer values, randInt or randRange would be easier to use.

## CLICK

This function clicks widgets as if they were clicked by a player. 

When a collection is applied with the count parameter, each object in the collection is clicked once before repeating the procedure.

Parameters:
* collection: _collection name_ - specifies the collection of widgets to click (defaults to DEFAULT collection)
* count: _number_ - specifies how many times the click is triggered (defaults to 1)
* mode: _ignoreAll_ / _ignoreClickable_ / _ignoreClickRoutine_ / _respect_ - specifies how to handle clicks on the widget (defaults to "respect")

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
* properties: _array of properties_ - properties to be set in each cloned widget.
* collection: _collection name_ - specifies a collection to receive all the widgets created by this command (defaults to _DEFAULT_)


```JS
{
  "func": "CLONE",
  "source": "myCollection",
  "xOffset": 20,
  "yOffset": 20,
  "properties": {
      "css": "background-color:red",
      "width": "${myComputedWidth}"
  },
  "collection": "myClones"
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
* collection: _collection name_ - specifies the collection of widgets to flip (defaults to DEFAULT collection)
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
## FOREACH

This function allows for iteration over a collection, object, array, or string. The _loopRoutine_ parameter specifies the actions to be taken.

If a parameter _in_ is present as `"in": "<element>"`, then `<element>` is assumed to be an object, an array, or a string. In each case, the _loopRoutine_ is provided with a _key_ and a _value_ on each call. For an object, each _key_ and _value_ is taken from the keys and values in the object. For an array  or a string, the _key_ is the 0-origin position of the element, and the _value_ is the element itself.

If a parameter _collection_ is present, the _loopRoutine_ will be called once for each widget in the collection. The routine will receive a variable, _widgetID_, and a _DEFAULT_ collection that contains the one widget of the current iteration.

If both _in_ and _collection_ parameters are provided, the _collection_ parameter is ignored. If neither parameter is supplied, the function will operate on the _DEFAULT_ collection.

Note that the supplied values (_key_, _value_, _widgetID_, and the _DEFAULT_ collection) in the _loopRoutine_ are treated as local to that routine, and changes to them will not affect identically-named objects in the parent. However, any changes to other variables that are defined in the parent will survive the call and remain permanent.

Here is a simple example:
```
  "clickRoutine": [
    {
      "func": "SELECT",
      "property": "type",
      "value": "button"
    },
    "var increment = 1",
    {
      "func": "FOREACH",
      "loopRoutine": [
        {
          "func": "SET",
          "property": "text",
          "value": "${increment}"
        },
        "var increment = ${increment} + 1"
      ]
    }
  ]
  ```
  Note that in this example, the variable `increment`, which is defined outside the `FOREACH`, is incremented in each iteration. The `text` property of each button is set to "1", and after the `FOREACH` terminates, the value of `increment` is 2.
  
As another example, suppose `<array>` is an array of strings.
  ```
  "clickRoutine": [
    "var string = ''",
    {
      "func": "FOREACH",
      "in": "<array>",
      "loopRoutine": [
        "var string = ${string} + ${value}"
      ]
    }
  ]
  ```
  concatenates all the string in `<array>` and returns the result in the variable `string`.
  
  Finally, the routine
  ```
  "clickRoutine": [
    {
      "func": "SELECT",
      "property": "myProperty",
      "collection": "myCollection"
    },
    {
      "func": "FOREACH",
      "collection": "myCollection",
      "loopRoutine": [
        {
          "func": "CALL",
          "routine": "myRoutine",
          "arguments":
            {
              "widget": "${widgetID}"
            }
        }
      ]
    }
  ]
  ```
invokes the routine named `myRoutine` in the current widget, passing it in turn each widget in the collection `myCollection`.

## GET

This function reads a given _property_ (default _id_) of a single widget - or determines an aggregated property value of multiple widgets in a _collection_ and stores the result in a _variable_.

Parameters:
* collection: _collection name_ - specifies the collection of widgets to use (defaults to DEFAULT collection).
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
* condition: _number or string_ - a value that is evaluated as true or false
* relation: _< / <= / == / === / != / >= / > / in_  - the comparison operator for operand 1 & 2 (defaults to ==)
* operand1: _number or string_ - the value being compared to operand2
* operand2: _number or string_ - the value to compare against (omitted to compare against `null`)
* thenRoutine: _routine_ - the routine to execute if the condition evaluated as true
* elseRoutine: _routine_ - the routine to execute if the condition evaluated as false

```JS
"clickRoutine": [
    {
      "func": "IF",
      "operand1": "${aNumber}",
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
      "value": "${playerColor}"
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
* collection: _collection name_ - specifies the collection of widgets to change (defaults to DEFAULT collection)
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
* collection: _collection name_ - specifies the collection of widgets to change (defaults to DEFAULT collection)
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
* relation: _< / <= / == / === / != / >= / > / in_ - specifies the comparator (defaults to ===)
* value: _any type_ (array for relation _in_)- specifies the value(s) to compare against (defaults to null)
* max: _number_ - limits the amount of selected widgets from source (defaults to 0 if omitted, indicating no limit)
* collection: _collection name_ - specifies the collection to be created/changed (defaults to DEFAULT collection)
* mode: _set_ / _add_  - "set" replaces any previously stored widgets in a collection, whereas "add" extends the collection
* sortBy: allows to sort the collection with a _key_ and _reverse_ option (see [SORT](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Functions/_edit#sort)) - the collection is sorted AFTER adding elements to it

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

```
{
  "func": "SELECT",
  "property": "parent",
  "value": "holderID",
  "mode": "set",
  "sortBy": {
    "key": "z",
    "reverse": true
  }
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
* collection: _collection name_ - specifies the collection of widgets to shuffle (defaults to DEFAULT collection)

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
* collection: _collection name_ - specifies the collection of widgets to sort if no holder is specified (defaults to DEFAULT collection)
* key: _property name_ - specifies the widgets property by which the order should be determined
* reverse: _true/false_ - specifies the sort direction (false: from lowest to highest, true: from highest to lowest; defaults to false)
* locales: _special_ - see [locales argument](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare#using_locales)
* options: _special_ - see [options argument](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare#using_options)

Note that the _key_ parameter can point to a custom property specifically created for sorting purposes (e.g. "rank"). For cards, the easiest way to define a different key per card is in the _cardTypes_ property of the deck. But you can also define a default in the _cardDefaults_ property of the deck or inside the actual widget (which you can't edit using the in-game editor).

Important: The property referenced in _key_ applies a standard string comparison. So if you want to compare numeric strings, either ensure they are padded with zeros ("02" or "002" rather than "2", because a string value of "11" is considered to be less than "2", as the first character of the string is of lower value) or use the "numeric" option as in the following example:

```JS
{
  "func": "SORT",
  "holder": "<holderID>",
  "key": "<propertyName>",
  "reverse": false,
  "options": {
    "numeric": true
  }
}
```

## skip

_Variables_ can be applied to a parameter _skip_ for every function (both low level and high level) and if they evaluate to something Javascript considers to be _true_ (pretty much everything but empty strings, zeros, false or null), this operation will be skipped.

Skip was the first way to realize conditional operations, so many games use that.  However, since the IF function was introduced, this property is deprecated. Room designers should strongly consider using IF as it has more functionality and is more intuitive.