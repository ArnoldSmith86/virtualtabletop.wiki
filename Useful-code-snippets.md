This page holds small code snippets that you might find useful when building a game. The intent is that they should require minimal modification to be used in line or as a callable [Routine](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Functions#routines).  If you want more complete tools that do more complicated activities (such as generate tooltips or game tiles), check out https://virtualtabletop.io/DemoLibrary. This wiki entry is for smaller bits of code.

### [Retrieve the top card inside a given holder](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#retrieve-the-top-card-inside-a-given-holder-1)

### [Take an action when a players enters or leaves the room](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#take-an-action-when-a-player-enters-or-leaves-the-room)

### [Add background image to a holder](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#add-background-image-to-a-holder-1)

### [Add holders to every card in a deck](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#add-holders-to-every-card-in-a-deck-1)

### [Display count of cards in each player hand](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#display-count-of-cards-in-each-player-hand-1)

### [Set reset properties for individual widgets](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#set-reset-properties-for-individual-widgets-1)

### [Disallow multiple people with same name](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#disallow-multiple-people-with-same-name-1)

### [Remove duplicates from an array](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#remove-duplicates-from-an-array-1)

### [Autosize holder](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#autosize-holder-1)

### [Counteract leaveRoutine activating twice](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#counteract-leaveRoutine-activating-twice-1)

### [Check if variable is a number](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#check-if-variable-is-a-number-1)

### [Move card to bottom of holder](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#move-card-to-bottom-of-holder-1)

### [Append value to an array property](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#Append-value-to-an-array-property-1)

### [Auto adjust stackOffsetX](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#Auto-adjust-stackOffsetX-1)

### [Use enterRoutine with new pile](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#Use-enterRoutine-with-new-pile-1)

### [Shuffle in place](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#Shuffle-in-place-1)

### [Move to holders connected to occupied seats](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#move-to-holders-connected-to-occupied-seats-1)

### [Toggle visibility to seats as an array](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#toggle-visibility-to-seats-as-an-array-1)

### [Add grid to room](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Useful-code-snippets#add-grid-to-room-1)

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

Here's another use for this routine. If you are building a rummy-like or solitaire-like game that requires players to drag stacks of cards when every card below a selected card is moved, then you can add small invisible holders to the bottom of the cards. This will allow players to either make piles or make vertical stacks as needed in the game. To use this technique, create the button as described above except change the FOREACH "properties" of "x" to 5 and "y" to 135. To the deck, add:

```JSON
"cardDefaults": {
    "css": "overflow:visible"
  },
```

Finally, the "targetHolder" (with id of "stackHolder") should be:

```JSON
{
  "type": "holder",
  "id": "stackHolder",
  "x": 0,
  "y": 0,
  "width": 93,
  "height": 20,
  "movable": false,
  "movableInEdit": false,
  "css": "border: 0px solid black !important; background: transparent",
  "dropLimit": 1,
  "dropOffsetX": -4,
  "dropOffsetY": -85
}
```

Once you use the button, you can delete it and "stackHolder".

## Display count of cards in each player hand

The code below creates a small box next to the hand that will display each player's name along with a count of the cards that is in each player's hand.  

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

In order to make this fit and look best, you must also change the default properties of the hand position and width to:
```
  "x": 50,
  "y": 820,
  "width": 1300
```

You also need to put an `enterRoutine` and `leaveRoutine` that each contain the following `CALL`:
```
 {
      "func": "CALL",
      "widget": "handCounter",
      "routine": "updateRoutine"
 }
```

> ### Another way to accomplish the same task:

Instead of having a box with a list of players, you can add small widgets for each seat.  Assuming the widgets are named "countSeat1", "countSeat2", etc, then place the following in the hand:

```JS
 "countRoutine": [
    {
      "func": "FOREACH",
      "in": [
        "seat1",
        "seat2",
        "seat3"
      ],
      "loopRoutine": [
        {
          "func": "GET",
          "collection": [
            "${value}"
          ],
          "property": "player",
          "variable": "pID"
        },
        {
          "func": "SELECT",
          "property": "parent",
          "value": "${PROPERTY id}"
        },
        {
          "func": "SELECT",
          "source": "DEFAULT",
          "property": "owner",
          "value": "${pID}",
          "collection": "cardsInHand"
        },
        {
          "func": "COUNT",
          "collection": "cardsInHand"
        },
        "var holderNum = ${key} + 1",
        "var holderName = 'countSeat' + ${holderNum}",
        {
          "func": "LABEL",
          "collection": [
            "${holderName}"
          ],
          "mode": "set",
          "value": "${COUNT}"
        }
      ]
    }
  ],

  "enterRoutine": [
    {
      "func": "CALL",
      "routine": "countRoutine"
    }
  ],
  "leaveRoutine": [
    {
      "func": "CALL",
      "routine": "countRoutine"
    }
  ]
```

## Set reset properties for individual widgets

Resetting specific widgets to starting positions can make a reset button very large and hard to understand.  One solution to that is to designate specific properties in each widget that needs to be reset.  For example:
```
{
  "id": "myBasicWidget",
  "resetProperties": {
    "parent": "anotherWidget",
    "x": 438,
    "y": 466.5,
    "activeFace": 0
  }
```
Then, in the reset button use the following JSON in a routine to set each widget with the designated reset properties back to the designated state.

```
{
      "func": "SELECT",
      "property": "resetProperties",
      "relation": "!=",
      "value": null
    },
    {
      "func": "FOREACH",
      "loopRoutine": [
        {
          "func": "FOREACH",
          "in": "${PROPERTY resetProperties OF $widgetID}",
          "loopRoutine": [
            {
              "func": "SET",
              "property": "${key}",
              "value": "${value}"
            }
          ]
        }
      ]
    }
```

Some properties may need to be listed before others. For example, `parent` needs to be listed before x and y coordinates in order to work properly. There may be others. If you experience problems, try reordering the properties. 

## Disallow multiple people with same name

The code below should be attached as the `clickRoutine` for a seat widget. It will require the player to enter a nonempty name that does not match the name of any other player in the room (member of `activePlayers`). You may be tempted to optimize this routine by placing the `thenRoutine` for the second `IF` statement inside the last `thenRoutine` inside the first one. *Don't do that*. The actual value of `playerName` is not set until after a routine (in this case the upper `thenRoutine`) terminates, so you will get odd results from the `CLICK` with `ignoreClickRoutine` set.

```
 "clickRoutine": [
    "var OK = false",
    {
      "func": "IF",
      "operand1": "${PROPERTY player}",
      "relation": "==",
      "operand2": "",
      "thenRoutine": [
        {
          "func": "INPUT",
          "header": "Enter your name.",
          "fields": [
            {
              "type": "string",
              "label": "Name",
              "variable": "player",
              "value": ""
            }
          ]
        },
        "var duplicate = ${activePlayers} includes ${player}",
        "var notSelf = ${player} != ${playerName}",
        "var duplicate = ${duplicate} && ${notSelf}",
        "var OK = ! ${duplicate}",
        "var notEmpty = ${player} != ''",
        "var OK = ${OK} && ${notEmpty}",
        {
          "func": "IF",
          "condition": "${OK}",
          "thenRoutine": [
            "var playerName = ${player}"
          ]
        }
      ]
    },
    {
      "func": "IF",
      "condition": "${OK}",
      "thenRoutine": [
        {
          "func": "CLICK",
          "collection": "thisButton",
          "mode": "ignoreClickRoutine"
        },
        {
          "func": "IF",
          "operand1": "${player}",
          "relation": "!=",
          "operand2": "",
          "thenRoutine": [
            {
              "func": "CALL",
              "routine": "setupPlayerRoutine"
            }
          ]
        }
      ]
    }
  ]
```

## Remove duplicates from an array
Given an array in `array`, this code returns a de-duplicated array in `result` (that is, `result` contains `x` if `array` does, and `result` contains no element more than once).
```JSON
  "deDupRoutine": [
    "var result = []",
    {
      "func": "FOREACH",
      "in": "${array}",
      "loopRoutine": [
        "var firstIndex = ${array} indexOf ${value}",
        {
          "func": "IF",
          "operand1": "${key}",
          "relation": "==",
          "operand2": "${firstIndex}",
          "thenRoutine": [
            "var result = push ${value}"
          ]
        }
      ]
    }
  ],
```

## Autosize holder

To make a holder exactly fit the size of the stacked and aligned widgets it contains (assuming they are all the same width), insert the following code into the holder. Set `hAnchorPos` to be "left", "right", or "center", depending on which way you want the holder to expand. Set `minWidth` to the size that contains one widget, which in the case of a standard deck of cards is 111. `stackOffsetX` can be whatever number best suits the layout. This routine does not work properly for "hands" (`childrenPerOwner:true`). If you need this technique for hands, see the Autosize Holder demo room (Hands variant) in [https://virtualtabletop.io/DemoLibrary](https://virtualtabletop.io/DemoLibrary). The hand option does not make the cards fit into the given space, however. It expands the hand to be the size of the cards.

```JSON
"enterRoutine": [
    {
      "func": "CALL",
      "routine": "widthRoutine"
    }
  ],
  "hAnchorPos": "center",
  "leaveRoutine": [
    {
      "func": "CALL",
      "routine": "widthRoutine"
    }
  ],
  "minWidth": 111,
  "onEnter": {
    "activeFace": 1
  },
  "stackOffsetX": 30,
  "widthRoutine": [
    "var rightX = ${PROPERTY x} + ${PROPERTY width}",
    {
      "func": "SET",
      "collection": "thisButton",
      "property": "rightX",
      "value": "${rightX}"
    },
    {
      "func": "SELECT",
      "property": "parent",
      "value": "${PROPERTY id}"
    },
    {
      "func": "COUNT"
    },
    {
      "func": "IF",
      "operand1": "${COUNT}",
      "operand2": 0,
      "thenRoutine": [
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "width",
          "value": "${PROPERTY minWidth}"
        },
        "var newWidth = ${PROPERTY minWidth}"
      ],
      "elseRoutine": [
        "var revCount = ${COUNT} - 1",
        "var revCount = ${revCount} * ${PROPERTY stackOffsetX}",
        "var newWidth = ${revCount} + ${PROPERTY minWidth}"
      ]
    },
    {
      "func": "IF",
      "operand1": "${PROPERTY hAnchorPos}",
      "operand2": "left",
      "thenRoutine": [
        "var newX = ${PROPERTY x}"
      ],
      "elseRoutine": [
        {
          "func": "IF",
          "operand1": "${PROPERTY hAnchorPos}",
          "operand2": "right",
          "thenRoutine": [
            "var newX = ${PROPERTY rightX} - ${newWidth}"
          ],
          "elseRoutine": [
            {
              "func": "IF",
              "operand1": "${PROPERTY hAnchorPos}",
              "operand2": "center",
              "thenRoutine": [
                "var halfWidth = ${newWidth} / 2",
                "var centerX = ${PROPERTY width} / 2",
                "var centerX = ${PROPERTY x} + ${centerX}",
                "var newX = ${centerX} - ${halfWidth}"
              ]
            }
          ]
        }
      ]
    },
    {
      "func": "SET",
      "collection": "thisButton",
      "property": "x",
      "value": "${newX}"
    },
    {
      "func": "SET",
      "collection": "thisButton",
      "property": "width",
      "value": "${newWidth}"
    }
  ]
```

## Counteract leaveRoutine activating twice

Currently, there is a bug/feature that causes a `leaveRoutine` to activate twice when a widget is leaving a holder with a `leaveRoutine` function. It fires once as soon as the widget is clicked and starts to move. It fires again once the widget has completely left the holder. While there is a PR to change this, it probably will not be merged soon. If you are working on a room and this is a problem, consider the following solution. Add the `enterRoutine` and `leaveRoutine` below to the affected holder.  Where the ellipsis appear, you can add your own functions.

```JSON
"enterRoutine": [
    {
      "func": "SET",
      "property": "doubleLeaveRoutineCompensation",
      "value": true,
      "collection": "thisButton"
    },
    {
    ...
    }
  ],
  "leaveRoutine": [
    {
      "func": "IF",
      "operand1": "${PROPERTY doubleLeaveRoutineCompensation}",
      "operand2": true,
      "thenRoutine": [
        {
          "note": "this branch of the IF is called directly after you start dragging the card",
          "func": "SET",
          "property": "doubleLeaveRoutineCompensation",
          "collection": "thisButton",
          "value": false
        },
        {
        ...
         }
      ],
      "elseRoutine": [
        {
          "note": "this branch of the IF is called when the card exits the holder entirely",
          "func": "SET",
          "property": "doubleLeaveRoutineCompensation",
          "value": true,
          "collection": "thisButton"
        }
      ]
    }
  ]
```

## Check if variable is a number

This code uses a simple `IF` condition to determine whether a variable is a number or not.  In this example, _checkThis_ will be the variable that is being checked.
```
    "var isNum = ${checkThis} / 1",
    {
      "func": "IF",
      "operand1": "${isNum}",
      "operand2": "${checkThis}",
      "thenRoutine": [
        ---here do whatever you want to do if the variable is a number---
      ],
      "elseRoutine": [
        ---here do whatever you want to do if the variable is not a number---
      ]
    }
```

## Move card to bottom of holder

This can be placed as an `enterRoutine` on a holder to automatically move a card that is being dragged into a holder ("myHolder" in this snippet) to the bottom of the pile.  This uses a holder that can be placed off screen as a temporary holder ("tempHolder" in this snippet). You can also use this code as part of a button. In that case, you only need the 3 `MOVE` functions and not the rest of the code. Limits: this will not work for hands (holders with `"childrenPerOwner":true`) and will likely cause strange visual effects if there are CSS transition effects on the cards.

```
{
      "func": "IF",
      "condition": "${PROPERTY active}",
      "elseRoutine": [
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "active",
          "value": true
        },
        {
          "func": "MOVE",
          "from": "myHolder",
          "to": "tempHolder",
          "count": 1
        },
        {
          "func": "MOVE",
          "from": "myHolder",
          "to": "tempHolder",
          "count": 0
        },
        {
          "func": "MOVE",
          "from": "tempHolder",
          "to": "myHolder",
          "count": 0
        },
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "active",
          "value": false
        }
      ]
    }
```

## Append value to an array property
```JSON
  "clickRoutine": [
    "// append value 7 to array property",
    {
      "func": "SET",
      "collection": "name",
      "property": "foo",
      "relation": "concatArray",
      "value": 7
    }
  ]
```

## Auto adjust stackOffsetX

This will prevent cards added to a holder from extending beyond the right edge of the holder by adjusting the stackOffsetX as needed.  To use, set the "cardWidth" variable to the width of the cards in the holder and the "normalOffset" variable to the offset value that will be used until space runs out.

```JSON
  "enterRoutine": [
    {
      "func": "CALL",
      "routine": "offSetRoutine"
    }
  ],
  "leaveRoutine": [
    {
      "func": "CALL",
      "routine": "offSetRoutine"
    }
  ],
  "offSetRoutine": [
    "var cardWidth = 103",
    "var normalOffset = 40",
    {
      "func": "SELECT",
      "property": "parent",
      "value": "${PROPERTY id}"
    },
    {
      "func": "COUNT"
    },
    {
      "func": "IF",
      "operand1": "${COUNT}",
      "relation": "<=",
      "operand2": 1,
      "thenRoutine": [
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "stackOffsetX",
          "value": "${normalOffset}"
        }
      ],
      "elseRoutine": [
        "var modCount = ${COUNT} - 1",
        "var available = ${PROPERTY width} - ${cardWidth}",
        "var dropOffset = ${PROPERTY dropOffsetX} * 2",
        "var available = ${available} - ${dropOffset}",
        "var perCard = ${available} / ${modCount}",
        "var offset = ${perCard} min ${normalOffset}",
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "stackOffsetX",
          "value": "${offset}"
        }
      ]
    }
  ]
```

The above routine will not work with a "hand" where multiple players have cards only visible to themselves. The modified routine below will work with hands. You need to set `"dropShadow": false` on the holder as this routine does not work well with that feature active. If using a routine that `MOVE`'s cards to seats, you need to `CALL` the "offSetRoutine" after the `MOVE` to get it to work.

```JSON
"enterRoutine": [
    {
      "func": "CALL",
      "routine": "offSetRoutine"
    }
  ],
  "leaveRoutine": [
    {
      "func": "CALL",
      "routine": "offSetRoutine"
    }
  ],
  "offSetRoutine": [
     "var normalOffset = ${PROPERTY stackOffsetX}",
    "var owners = []",
    {
      "func": "SELECT",
      "property": "parent",
      "value": "${PROPERTY id}"
    },
    {
      "func": "GET",
      "property": "owner",
      "aggregation": "array",
      "variable": "ownersArray"
    },
    {
      "func": "FOREACH",
      "in": "${ownersArray}",
      "loopRoutine": [
        "var firstIndex = ${ownersArray} indexOf ${value}",
        {
          "func": "IF",
          "operand1": "${key}",
          "relation": "==",
          "operand2": "${firstIndex}",
          "thenRoutine": [
            "var owners = push ${value}"
          ]
        }
      ]
    },
    {
      "func": "FOREACH",
      "in": "${owners}",
      "loopRoutine": [
        {
          "func": "SELECT",
          "source": "DEFAULT",
          "property": "owner",
          "value": "${value}",
          "collection": "ownedCards",
          "sortBy": {
            "key": "z"
          }
        },
        {
          "func": "GET",
          "source": "ownedCards",
          "property": "width",
          "variable": "cardWidth"
        },
        {
          "func": "COUNT",
          "collection": "ownedCards"
        },
        "var modCount = ${COUNT} - 1",
        "var available = ${PROPERTY width} - ${cardWidth}",
        "var dropOffset = ${PROPERTY dropOffsetX} * 2",
        "var available = ${available} - ${dropOffset}",
        "var perCard = ${available} / ${modCount}",
        "var offset = ${perCard} min ${normalOffset}",
        "var newX = ${PROPERTY dropOffsetX}",
        {
          "func": "FOREACH",
          "collection": "ownedCards",
          "loopRoutine": [
            {
              "func": "SET",
              "collection": "DEFAULT",
              "property": "x",
              "value": "${newX}"
            },
            "var newX = ${newX} + ${offset}"
          ]
        }
      ]
    }
  ]
```

## Use enterRoutine with new pile
Pile formation and `enterRoutines` do not work together in an intuitive way. For example, if you have an `enterRoutine` that you want to do something to the pile (for example, make it not movable), the `enterRoutine` will not work as the pile is formed (when you put a second card in the holder). Of course, it will also not work after that (when you add a third card) because the pile already exists in the holder.  However, if you drag an existing pile into the holder, the `enterRoutine` will work.  So instead of an `enterRoutine`, put the code in the `cardDefaults` portion of the deck like in the example below. This code below works on only 1 "myHolder" (so it doesn't prevent piles from moving in other locations).

```
"cardDefaults": {
    "onPileCreation": {
      "parentGlobalUpdateRoutine": [
       {
          "func": "IF",
          "operand1": "${PROPERTY parent}",
          "operand2": "myHolder",
          "thenRoutine": [
            {
              "func": "SET",
              "collection": [
                "${thisID}"
              ],
              "property": "movable",
              "value": false
            }
          ]
        },
        {
          "func": "SET",
          "collection": [
            "${thisID}"
          ],
          "property": "parentGlobalUpdateRoutine",
          "value": null
        }
      ]
    }
  },
```

## Shuffle in place
At the start of a game you may have widgets already laid out in the room in the position that you want them, but you want random widgets in each of those positions. For example, there are 5 face down widgets on the table at the start at certain x,y coordinates but they are not in a holder. You could use a routine like the following to randomize those face down widgets. If you put this in a `gameStartRoutine`, this would be randomized every time the game is loaded.
```
{
      "func": "SELECT",
      "property": "faceDown",
      "value": true
    },
    {
      "func": "SELECT",
      "source": "DEFAULT",
      "property": "parent",
      "value": null
    },
    {
      "func": "GET",
      "property": "x",
      "aggregation": "array"
    },
    {
      "func": "GET",
      "property": "y",
      "aggregation": "array"
    },
    {
      "func": "SHUFFLE"
    },
    {
      "func": "SELECT",
      "source": "DEFAULT",
      "property": "parent",
      "value": null,
      "sortBy": "z"
    },
    "var i = 0",
    {
      "func": "FOREACH",
      "loopRoutine": [
        {
          "func": "SET",
          "property": "x",
          "value": "${x.$i}"
        },
        {
          "func": "SET",
          "property": "y",
          "value": "${y.$i}"
        },
        "var i = ${i} + 1"
      ]
    }
```

## Move to holders connected to occupied seats
This code looks for seats that are occupied.  For each seat that is occupied, it will move from specified "origin_holders" (change to suit your room) to a specified "destination_holder" associated with that seat.  The destination holder must have a number at the end of the name that is the same as the `index` of the seat.

```
{
  "func": "SELECT",
  "type": "seat",
  "property": "player",
  "relation": "!=",
  "value": "",
  "collection": "playerSeats"
},
{
  "func": "FOREACH",
  "collection": "playerSeats",
  "loopRoutine": [
    "var playerID = ${PROPERTY index OF $widgetID}",
    {
      "func": "MOVE",
      "from": [
        "<origin_holder1>",
        "<origin_holder2>"
      ],
      "to": "destination_holder${playerID}",
      "count": 1
    }
  ]
}
```

## Toggle visibility to seats as an array
This code will toggle visibility for "myWidget" on and off for each player that presses the button. This only works for players that are in seats. 

```
"var visibleToSeats = ${PROPERTY onlyVisibleForSeat OF myWidget}",
"var checkArray = ${visibleToSeats} isArray",
{
  "func": "IF",
  "condition": "${checkArray}",
  "elseRoutine": [
    "var visibleToSeats = []"
  ]
},
"var inVisibility = ${visibleToSeats} indexOf ${seatID}",
{
  "func": "IF",
  "operand1": "${inVisibility}",
  "relation": ">",
  "operand2": -1,
  "thenRoutine": [
    "var visibleToSeats = remove ${inVisibility} 1"
  ],
  "elseRoutine": [
    "var visibleToSeats = push ${seatID}"
  ]
},
{
  "func": "SET",
  "collection": [
  "myWidget"
   ],
  "property": "onlyVisibleForSeat",
  "value": "${visibleToSeats}"
}
```

## Add grid to room
This could be useful for visually aligning widgets when creating a room. Copy and paste the code for this widget into your room. Go into Edit Mode and zoom out so you can see the red square to the top and left of the play area.  Click on it. Select the grid size and line color. Click the widget again to delete the grid. You can change layer of the widget to ensure it is visible in your room if needed. All the grids are children of this widget.

```
{
  "id": "gridParent",

  "x": -100,
  "y": -100,
  "width": 100,
  "height": 100,

  "layer": -2,
  "z": 3,

  "movable": false,
  "movableInEdit": false,

  "css": "background: red",
  "text": "\n\nClick for grid",

  "activeGrid": true,
  "lineColor": "#c0c0c0",
  "major": true,

  "clickRoutine": [
    {
      "func": "IF",
      "condition": "${PROPERTY activeGrid}",
      "thenRoutine": [
        {
          "func": "INPUT",
          "fields": [
            {
              "type": "title",
              "text": "Deleting existing grid ..."
            },
            {
              "type": "subtitle",
              "text": "This will delete the existing grid and reset this widget. Are you sure?"
            }
          ]
        },
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "activeGrid",
          "value": false
        },
        {
          "func": "SELECT",
          "property": "parent",
          "value": "${PROPERTY id}"
        },
        {
          "func": "DELETE"
        }
      ],
      "elseRoutine": [
        {
          "func": "INPUT",
          "fields": [
            {
              "type": "number",
              "label": "Grid width in pixels?",
              "min": 10,
              "max": 250,
              "value": 100,
              "variable": "gridSize"
            },
            {
              "type": "color",
              "label": "Choose grid line color:",
              "value": "${PROPERTY lineColor}",
              "variable": "lineColor"
            },
            {
              "type": "checkbox",
              "label": "Emphasize major grid lines at 25/50/75%?",
              "value": "${PROPERTY major}",
              "variable": "major"
            }
          ]
        },
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "lineColor",
          "value": "${lineColor}"
        },
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "major",
          "value": "${major}"
        },
        "var gridSize = ${gridSize} * 1",
        "var gridX = 1600/${gridSize}",
        "var gridY = 1000/${gridSize}",
        "var thisX = ${gridSize} + 100",
        "var thisY = ${gridSize} + 100",
        {
          "func": "FOREACH",
          "range": [
            1,
            "${gridX}"
          ],
          "loopRoutine": [
            {
              "func": "CLONE",
              "source": [
                "${PROPERTY id}"
              ],
              "properties": {
                "parent": "${PROPERTY id}",
                "x": "${thisX}",
                "y": 100,
                "width": 2,
                "height": 1000,
                "lineColor": null,
                "activeGrid": null,
                "layer": null,
                "text": null,
                "clickRoutine": null,
                "css": "background: ${PROPERTY lineColor}",
                "inheritFrom": {
                  "gridParent": [
                    "lineColor"
                  ]
                }
              }
            },
            "var thisX = ${thisX} + ${gridSize}"
          ]
        },
        {
          "func": "FOREACH",
          "range": [
            1,
            "${gridY}"
          ],
          "loopRoutine": [
            {
              "func": "CLONE",
              "source": [
                "${PROPERTY id}"
              ],
              "properties": {
                "parent": "${PROPERTY id}",
                "y": "${thisY}",
                "x": 100,
                "width": 1600,
                "height": 2,
                "lineColor": null,
                "activeGrid": null,
                "layer": null,
                "text": null,
                "clickRoutine": null,
                "css": "background: ${PROPERTY lineColor}",
                "inheritFrom": {
                  "gridParent": [
                    "lineColor"
                  ]
                }
              }
            },
            "var thisY = ${thisY} + ${gridSize}"
          ]
        },
        {
          "func": "IF",
          "condition": "${PROPERTY major}",
          "thenRoutine": [
            {
              "func": "FOREACH",
              "in": [
                497,
                897,
                1297
              ],
              "loopRoutine": [
                {
                  "func": "CLONE",
                  "source": [
                    "${PROPERTY id}"
                  ],
                  "properties": {
                    "parent": "${PROPERTY id}",
                    "x": "${value}",
                    "y": 100,
                    "width": 6,
                    "height": 1000,
                    "lineColor": null,
                    "activeGrid": null,
                    "layer": null,
                    "text": null,
                    "clickRoutine": null,
                    "css": "background: ${PROPERTY lineColor}",
                    "inheritFrom": {
                      "gridParent": [
                        "lineColor"
                      ]
                    }
                  }
                }
              ]
            },
            {
              "func": "FOREACH",
              "in": [
                347,
                597,
                847
              ],
              "loopRoutine": [
                {
                  "func": "CLONE",
                  "source": [
                    "${PROPERTY id}"
                  ],
                  "properties": {
                    "parent": "${PROPERTY id}",
                    "y": "${value}",
                    "x": 100,
                    "width": 1600,
                    "height": 6,
                    "lineColor": null,
                    "activeGrid": null,
                    "layer": null,
                    "text": null,
                    "clickRoutine": null,
                    "css": "background: ${PROPERTY lineColor}",
                    "inheritFrom": {
                      "gridParent": [
                        "lineColor"
                      ]
                    }
                  }
                }
              ]
            }
          ]
        },
        {
          "func": "SET",
          "collection": "thisButton",
          "property": "activeGrid",
          "value": true
        }
      ]
    }
  ]
}
```