This page holds small code snippets that you might find useful when building a game. The intent is that they should require minimal modification to be used in line or as a callable [Routine](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Functions#routines).  If you want more complete tools that do more complicated activities (such as generate tooltips or game tiles), check out https://virtualtabletop.io/DemoLibrary. This wiki entry is for smaller bits of code.

## Retrieve the top card inside a given holder

If _holderID_ is the `id` of a holder, this code will return a collection consisting of the top card in the deck inside that holder. Note that in the unlikely case that there are two decks in the holder, results may be unexpected, as this code simply returns the card in the holder which has the highest `z`-value.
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
      "relation": "!=",
      "value": null,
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
      "relation": "!="
      "value": null,
    }
```