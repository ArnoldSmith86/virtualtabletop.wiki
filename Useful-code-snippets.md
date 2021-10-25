This page holds small code snippets that you might find useful when building a game. The intent is that they should require minimal modification to be used in line or as a callable [Routine](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Functions#routines).  If you want more complete tools that do more complicated activities (such as generate tooltips or game tiles), check out https://virtualtabletop.io/DemoLibrary. This wiki entry is for smaller bits of code.

### [Retrieve the top card inside a given holder](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#retrieve-the-top-card-inside-a-given-holder-1)

### [Take an action when a players enters or leaves the room](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#take-an-action-when-a-player-enters-or-leaves-the-room-1)

### [Add background image to a holder](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#add-background-image-to-a-holder-1)

### [Add holders to every card in a deck](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#add-holders-to-every-card-in-a-deck-1)

### [Display count of cards in each player's hand](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#Display-count-of-cards-in-each-player's-hand

***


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
      "relation": "!=",
      "value": null
    }
```

## Take an action when a player enters or leaves the room

Add a timer to the room, but you can hide it offscreen.  The timer must be running for this to work. To the timer, add the following code:

```
"changeRoutine": [
    {
      "func": "SELECT",
      "property": "id",
      "value": "${thisID}"
    },
    {
      "func": "SET",
      "property": "playerlist",
      "value": "${activePlayers}"
    }
  ],
"playerlistGlobalUpdateRoutine": [
    {
      "func": "CALL",
      ... then use CALL to do what you want ...
    }
  ]
```
The way this works is that the `changeRoutine`, which executes every time the timer clicks, saves the active player list in the `playerlist` property. The `playerlistGlobalUpdateRoutine` fires when that list changes, allowing you to take whatever actions you want.

## Add background image to a holder

Holders do not have an `image` property so it is not possible to use that to add an image to a holder.  However, using CSS, it is possible to turn a holder into an image.  Add the following CSS to a holder to add a starfield image to the holder (or replace the URL portion with any image on VTT or the full URL to an image anywhere on the internet).  The background-size portion of the CSS ensures that the background size does properly adjusts when the border updates from dragging and dropping.

```
"css": "background: no-repeat center url(/assets/206954176_1013912); background-size:cover;border:calc(1px / var(--scale)) solid transparent"
```

## Add holders to every card in a deck

If you are making a board game and need a lot of holders for the game pieces as they move around the board, you might consider this technique.  Create a deck of "cards" that contain whatever visual image you want for the spaces on the board.  Place the "cards" as tiles or in a circle or in whatever shape is needed for the board.  Then create a holder that is the size and shape you want it to be.  Finally, use the following code to put a make a button that will put a holder on each card.  When done, you can delete the button. At the bottom of the code, change `"targetDeck"` and `"targetHolder"` to the names of your deck and holder.

```
{
  "type": "button",
  "id": "holderButton",
  "clickRoutine": [
    {
      "func": "SELECT",
      "property": "deck",
      "value": "${PROPERTY targetDeck}"
    },
    {
      "func": "SELECT",
      "property": "id",
      "value": "${PROPERTY targetHolder}",
      "collection": "holder"
    },
    {
      "func": "FOREACH",
      "loopRoutine": [
        {
          "func": "CLONE",
          "source": "holder",
          "properties": {
            "x": 0,
            "y": 0,
            "parent": "${widgetID}"
          }
        }
      ]
    }
  ],
  "targetDeck": "nameofDeck",
  "targetHolder": "nameofHolder"
}
```

## Display count of cards in each player's hand

This code creates a small box next to the hand that will display each player's name along with a count of the cards that is in each player's hand.  In order to make this fit and look best, you must also change the default properties of the hand position and width to:
```
  "x": 50,
  "y": 820,
  "width": 1500
```
```
{
  "id": "handCounter",

  "parent": "hand",
  "fixedParent": true,

  "x": 1350,
  "y": 0,
  "width": 150,
  "height": 180,

  "layer": -1,
  "z": 290,

  "movable": false,
  "movableInEdit": false,

  "classes": "holder",
  "css": "padding: 10px; border-radius: 5px 5px 0 0; border: 1px #333 solid",
  "inheritFrom": {
    "${PROPERTY parent}": [
      "height"
    ]
  },
  "text": "",
  "updateRoutine": [
    "var cards = {}",
    {
      "func": "SELECT",
      "value": "${PROPERTY parent}"
    },
    {
      "func": "FOREACH",
      "loopRoutine": [
        "var owner = ${PROPERTY owner OF $widgetID}",
        "var cards.$owner = ${cards.$owner} + 1"
      ]
    },
    "var text = ''",
    {
      "func": "FOREACH",
      "in": "${cards}",
      "loopRoutine": [
        {
          "func": "IF",
          "operand1": "${key}",
          "operand2": "null",
          "elseRoutine": [
            "var value = ${value} - 1",
            "var text = ${text} + ${key}",
            "var text = ${text} + ': '",
            "var text = ${text} + ${value}",
            "var text = ${text} + '\\u000a'"
          ]
        }
      ]
    },
    {
      "func": "SET",
      "collection": "thisButton",
      "property": "text",
      "value": "${text}"
    }
  ]
}
```