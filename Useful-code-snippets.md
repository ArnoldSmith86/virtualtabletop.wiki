This page holds small code snippets that you might find useful when building a game. The intent is that they should require minimal modification to be used in line or as a callable [Routine](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Functions#routines).

## Return a collection containing the top card inside a given holder
```
 {
      "func": "SELECT",
      "property": "parent",
      "value": "holderID"
    },
    {
      "func": "SELECT",
      "source": "DEFAULT",
      "type": "card",
      "property": "id",
      "value": null,
      "relation": "!=",
      "sortBy": {
        "key": "z",
        "reverse": true
     }
     },
     {
      "func": "SELECT",
      "source": "DEFAULT",
      "max": 1,
      "property": "id",
      "value": null,
      "relation": "!="
    }
```