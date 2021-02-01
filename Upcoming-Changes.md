# Improve applyVariables
[Pull Request #180](https://github.com/ArnoldSmith86/virtualtabletop/pull/180)

Adds extra functionality to applyVariables:
* When using `property` instead of variable, you can specify the widget ID and one the widget's state properties (e.g. x, y , z, id, etc.) and apply that value to the parameter.
* When using `template` instead of variable, you can use variable names as placeholders with curly braces in a text, which will then be replaced by the variables value (mostly suitable for LABEL operations).

```
"applyVariables": [
{
  "property": "y",
  "widget": "widgetID",
  "parameter": "yposition"
},
{
  "template": "name: {playerName}",
  "parameter": "value"
}
]
```

# Add thisID variable and thisButton collection to defaults for buttons
[Pull Request #175](https://github.com/ArnoldSmith86/virtualtabletop/pull/175)
Buttons can refer to themselves in operations using `thisID` as a variable name and `thisButton` as a collection name.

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

# "Split pile"

[Pull Request #49](https://github.com/ArnoldSmith86/virtualtabletop/pull/49)

Click the number on top of a pile, enter the desired number of cards and click `Split pile`. The selected number of cards will be separated from the pile and moved 60px above it.
