These are all the different functions of a button with their properties:

```JS
{
  "type": "button",
  "clickRoutine": [
    {
      "func": "FLIP",
      "holder": "<widgetID>", // holder, from and to in any operation can also be arrays of IDs
      "count": 2, // optional, default is 0 (0 is treated as 999999)
      "face": 0, // optional, default is undefined (undefined and null treated as 'flip to next face')
      "applyVariables": [ // optional, can be used in any operation to set values from INPUT to its parameters
        {
          "parameter": "owned",
          "variable": "owned"
        }
      ]
    },
    {
      "func": "INPUT",
      "header": "Recalling cards...", // optional, default is "Button Input"
      "fields": [
        {
          "type": "text",
          "text": "You're about to recall all cards belonging into this holder. Are you sure?"
        },
        {
          "type": "checkbox",
          "label": "Recall player-owned cards",
          "variable": "owned"
        }
      ]
    },
    {
      "func": "LABEL",
      "label": "<widgetID>",
      "value": 4, // optional, default is 0,
      "mode": "set" // optional, default is "set" (valid are also "dec" and "inc" - empty values ("", 0, false, null) are treated as "set" - everything else is treated as "inc")
    },
    {
      "func": "MOVE",
      "from": "<widgetID>",
      "to": "<widgetID>",
      "count": 2, // optional, default is 1 (0 is treated as 999999)
      "face": 0 // optional, ignored if undefined or null
    },
    {
      "func": "MOVEXY",
      "from": "<widgetID>",
      "count": 2, // optional, default is 1 (0 is treated as 999999)
      "face": 0, // optional, ignored if undefined or null
      "x": 100, // optional, default is 0
      "y": 100, // optional, default is 0
      "z": 100 // optional, default is current widget Z
    },
    {
      "func": "RECALL",
      "holder": "<widgetID>",
      "owned": false // optional, default is true (everything but false is treated as true)
    },
    {
      "func": "SHUFFLE",
      "holder": "<widgetID>"
    }
  ]
}
```