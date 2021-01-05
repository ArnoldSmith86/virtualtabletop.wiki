Buttons are used to automate tasks.

This complete example adds 1 to the value of the label:

```JS
{
  "type": "label",
  "id": "myLabel1",
  "value": 0
},

{
  "type": "button",
  "id": "myButton1",
  "clickRoutine": [
    {
      "func": "LABEL",
      "label": "myLabel1",
      "value": 1,
      "mode": "inc"
    }
  ]
}
```

The property _clickRoutine_ is an array of any number of operations. When a button is activated, operations are performed in the order in which they are defined.

There are two sets of operations the buttons can do. There are high level functions that operate on the content of holders and then there are low level functions that are harder to work with but that give a lot of power to do almost anything.

The client-side implementation of button and its functions can be found [here](https://github.com/ArnoldSmith86/virtualtabletop/blob/main/client/js/widgets/button.js).

- [High level functions](#high-level-functions)
  * [FLIP](#flip)
  * [MOVE](#move)
  * [MOVEXY](#movexy)
  * [RECALL](#recall)
  * [SHUFFLE](#shuffle)
  * [SORT](#sort)
  * [ROTATE](#rotate)
- [Low level functions](#low-level-functions)
  * [CLICK](#click)
  * [COUNT](#count)
  * [GET](#get)
  * [INPUT](#input)
  * [LABEL](#label)
  * [RANDOM](#random)
  * [SELECT](#select)
  * [SET](#set)

# Debug

Buttons have a property _debug_. If you set it to true, you will get an overlay after each click that lets you see how the button state changed after each operation.

# High level functions

These functions are primarily intended to affect cards, but work on widgets of any type in the holder. Note that even though the code examples show only a single holderID, the operation also accepts an array of holder IDs.

```JS
  "holder": ["<holderID>","<holderID>","<holderID>"]
```

## FLIP

This function flips cards and basic widgets inside a holder to the given number (for "normal" cards, 0 would be the back and 1 would be the front). If no parameter _face_ is given, they will just be flipped to their "next" face, which is determined by the _faceCycle_ property ("ordered" or "random").

The parameter _count_ (how many widgets) defaults to 1 and if set to 0, it will flip all widgets.


```JS
{
  "func": "FLIP",
  "holder": "<holderID>",
  "count": 2,
  "face": 0
}
```

## MOVE

This function moves widgets _from_ one holder _to_ another.

The parameter _count_ (how many widgets) defaults to 1 and if set to 0, it will move all widgets.

The parameter _face_ can optionally set the face of the moved card to the given value (see FLIP). If it is left out, the widgets will be left as they are.

```JS
{
  "func": "MOVE",
  "from": "<holderID>",
  "to": "<holderID>",
  "count": 2,
  "face": 0
}
```

## MOVEXY

This function is very similar to MOVE but there's no _to_ parameter.

Instead there are parameters _x_ (default 0), _y_ (default 0) and _z_ (if left out the _z_ property of the widgets will not be changed).

The function will set the _parent_ property of affected widgets to _null_, putting them directly onto the room surface (not in any holder) and then it moves them to the given coordinates.

The parameter _count_ (how many widgets) defaults to 1 and if set to 0, it will move all widgets.

Please note that the affected widgets will form _piles_ just like with a normal move. They will not be placed into any _holders_ though even if the coordinates match perfectly. Use _MOVE_ for that.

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

If the _holder_ has a deck as a child, all cards belonging to that deck will be moved to the holder (in no particular order).

Note that cards are the only widgets with a deck property. In case you add this property to other widgets, they would be affected by this operation as well.

The parameter _owned_ controls if cards belonging to a player (in their hand) should be recalled as well. The default is _true_, causing all cards of the deck to be moved.

```JS
{
  "func": "RECALL",
  "holder": "<holderID>",
  "owned": false
}
```

## SHUFFLE

This function "shuffles" all widgets in the given _holder_.

It randomizes the _z_ position (arrangement order) only, so if widgets with various rotations and types happen to be in a holder, they will simply end up in a different order but not re-aligned. It is recommended to use this operation on holders that automatically align their content in a pile.

```JS
{
  "func": "SHUFFLE",
  "holder": "<holderID>"
}
```

## SORT

This function sorts all widgets in the given _holder_.

It changes the _z_ position (arrangement order) only, so if widgets with various rotations and types happen to be in a holder, they will simply end up in a different order but not re-aligned. It is recommended to use this operation on holders that automatically align their content in a pile.

The parameter _key_ tells the function how to sort the widgets. Each to-be-sorted widget should contain this key (it can be a key with a custom name that has no other function). For cards, the easiest way to define a different key per card is in the _cardTypes_ property of the deck. But you can also define a default in the _cardDefaults_ property of the deck or inside the actual widget (which you can't edit using the in-game editor).

Important: The property referenced in _key_ is used in a string comparison. So if you want to compare numbers, make sure they are padded by zeros ("2" > "11" but "02" < "11").

The parameter _reverse_ can be set to _true_ (default is _false_) in order to reverse the sort.

```JS
{
  "func": "SORT",
  "holder": "<holderID>",
  "key": "label",
  "reverse": true
}
```

## ROTATE

This function rotates widgets inside a holder. If no parameter _angle_ is given, they will be rotated clockwise by 90°.

The parameter _count_ (how many widgets) defaults to 1 and if set to 0, it will move all widgets.

Note that the rotation is _relative_ to the current rotation. You would need to use a low-level function to set an absolute rotation.

```JS
{
  "func": "ROTATE",
  "holder": "<holderID>",
  "count": 2,
  "angle": 180
}
```

# Low level functions

The idea of the low level functions is to give the freedom to do anything.

With these functions you are working on two sets of variables:

1. _Collections_: named sets of widgets you can operate on (in every function that takes a _collection_ the default name for the _collection_ is "DEFAULT")
2. _Variables_: named variables that can hold strings or numbers

Functions COUNT, GET, INPUT and RANDOM put values into the _variables_.

Function SELECT puts a set of widget references into a _collection_.

Functions CLICK and SET interact with a _collection_.

## applyVariables

_Variables_ can be used to set parameters in any of the button functions (both low level and high level), by using an optional parameter: _applyVariables_. _ApplyVariables_ takes an array of objects with properties "variable" and "parameter":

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
  "holder": "<widgetID>",
  "applyVariables": [
    {
      "variable": "myVariableName",
      "parameter": "owned"
    }
  ]
}
```

In this example the _variable_ _myVariableName_ is used to control whether or not player owned cards are recalled: _applyVariables_ sets _RECALL_'s parameter _owned_ to _myVariableName_'s value (which was set prior using the _INPUT_ function).

## skip

_Variables_ can be applied to a property _skip_ for every function (both low level and high level) and if they evaluate to something Javascript considers to be _true_ (pretty much everything but empty strings, zeros, false or null), this operation will be skipped.

## CLICK

This function invokes a mouse click on every widget in the given _collection_ (or DEFAULT).

The only widgets that respond to a click are _buttons_, _basic widgets_, _cards_, _spinners_ and _piles_ (showing an overlay of choices).

```JS
{
  "func": "CLICK",
  "collection": "myCollectionName"
}
```

## COUNT

This function counts the amount of widget references in a _collection_ (default DEFAULT) and puts the result into a _variable_ (default COUNT).

```JS
{
  "func": "COUNT",
  "collection": "myCollectionName",
  "variable": "myVariableName"
}
```

## GET

This function reads a given _property_ (default _id_) of the widgets in a _collection_ (default DEFAULT) and puts the result into a _variable_ (defaults to the _property_ parameter).

If _aggregation_ is "first" (the default), the value will be read from the first widget in the collection.

If _aggregation_ is "sum", the value will be read from all widgets in the collection and the sum will be placed into the variable.

Note that only the "top-level" widgets in the collection are considered, so if the collection contains holders, then only the given property of the holder is read.

```JS
{
  "func": "GET",
  "collection": "myCollectionName",
  "property": "width",
  "aggregation": "sum",
  "variable": "myVariableName"
}
```

## INPUT

This function shows an overlay with input controls so you can ask the user for input.

The parameter _header_ contains the text displayed at the top of the overlay.

The parameter _fields_ contains an array of input field definitions. Currently these _type_s are supported:

* _text_: just display text; no input
* _checkbox_: true or false (correspondingly: checked, not-checked; default: false)
* _color_: an HTML color picker - should give you hex color codes you can use for coloring gaming pieces
* _number_: an HTML number input field for integers
* _string_: an HTML input field for any string

Most of them have parameters _label_ (the text description next to the input), _value_ (the default/preset value) and _variable_ (that's the _variable_ where the input will end up). All possible parameters are given in the example below.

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
      "label": "Which color do you like?",
      "variable": "myColor",
      "value": "#000000"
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

This function changes the contents (_text_ property) of a _label_.

The _mode_ can be one of "set", "inc" and "dec" (if left out, it will default to "set"). Setting it to "inc" or "dec" will always treat the current value as a number (defaulting to 0 if it is not).

The _value_ parameter can be a string or a number and if left out, it will default to 0.

```JS
{
  "func": "LABEL",
  "label": "<labelID>",
  "value": 4,
  "mode": "set"
}
```

## RANDOM

This function creates a random integer and puts it into a _variable_ (default RANDOM).

The parameters _min_ (default 1) and _max_ (default 10) set the lowest and highest number that will be generated respectively.

```JS
{
  "func": "RANDOM",
  "variable": "myVariableName",
  "min": 0,
  "max": 5
}
```

## SELECT

This function creates a set of references to widgets and stores them as a _collection_ so that other functions can work on those widgets.

The parameter _source_ tells it where to get the initial set. The default value "all" uses an array of references to all immediate children widgets of the current room. Any other value is treated as a _collection_ name.

The parameters _property_ (default "parent"), _relation_ (default "==") and _value_ (default null) define the criterion against which the widgets referenced in _source_ are matched. Valid values for _relation_ are "<", "<=", "==" (which actually translates to Javascript "==="), "!=", ">=" and ">".

The parameter _max_ can be used to restrict the selection to the first N widgets from the original set. It defaults to no restriction (i.e. all widgets).

The parameter _collection_ (default is DEFAULT) tells the function where to store the widget references and the parameter _mode_ tells it to either _set_ the collection to the references (effectively replacing any previously stored references) or _add_ them (default is _add_).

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

## SET

This function sets a _property_ (default "parent") on the widgets referenced in a _collection_ (default DEFAULT) to _value_ (default: null).

The parameter _relation_ (default "=") can be set to "+" or "-" in order to add or subtract the given _value_ to/from the _property_ of the widget.

```JS
{
  "func": "SET",
  "collection": "myCollectionName",
  "property": "width",
  "relation": "+",
  "value": 100
}
```