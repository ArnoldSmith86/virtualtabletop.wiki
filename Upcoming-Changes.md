# Improvements to click routines
[Pull Request #197](https://github.com/ArnoldSmith86/virtualtabletop/pull/197)

This allows widgets to have additional custom Routines (e.g. `myRoutine`) that can be called using the new `CALL` operation. 

The `CALL` operation allows to run another routine in the same (or some other) widget. The called routine inherits variables and collections. It can be used as a function that eventually returns (optionally with a value) to the calling routine or as a jumping point to another routine.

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