## Cards

Cards are a type of widget with specific behavior and default settings designed to simulate different types of cards.  Most of the properties of card widgets are defined in their deck, and every card must belong to a deck.  Cards are not visible in edit mode, but they are selectable in the JSON editor.  In the JSON editor (or by using SET) a property can be set on the cards directly, and that property will override any properties set in _cardDefaults_ or _cardTypes_.

Although one normally thinks of cards as having two faces, a front and a back, cards in VirtualTableTop can have an arbitrary number of faces.

## Decks

A deck consists of a number of cards, each of which is an instance of a _cardType_. A deck may have multiple instances of a given _cardType_ (for example, a standard 54-card deck might have two identical jokers); it may also have no instances of a given _cardType_ (for example, the default deck contains _cardTypes_ defining jokers, but the deck itself contains no jokers, so contains no _cards_ of that _cardType_). 

A particular property of an individual card in a deck takes its value from the card widget if it is defined there. Otherwise, if it is defined in the card's _cardType_, it takes its value from that definition. Otherwise, if it is defined in the deck's _cardDefaults_, it takes its value from that definition. Finally, if it is not defined in any of those places, it takes a default value assigned by the system. In addition, properties specific to a given face may be defined in the _properties_ object of the _faceTemplate_ describing a given face; these become the default for that property when that face is active, and will override properties set in _cardDefaults_ but not properties set in _cardTypes_ or directly on the card.

_Decks_ appear in edit mode as a circle with two rectangles and a number inside it. The number reflects the number of cards in the deck. For example, the default deck shows 52, because the jokers are not in the _deck_ but are included as one of the _cardTypes_ and can be added to the deck using the Deck Editor. Editing a deck by this method allows you to edit each card in the deck. _Decks_ can also be selected in the JSON editor by using the appropriate function key, but editing individual cards in the JSON editor requires actually selecting the card in question; cards cannot be accessed from the _deck_ from within the JSON editor.

A portion of the JSON for the default deck is shown below. The various elements are described after that.
```json
  "cardDefaults": {
    "width": 103,
    "height": 160
  },
  "cardTypes": {
    ...
    "C 01": {
      "image": "/i/cards-default/AC.svg",
      "suit": "C",
      "suitColor": "♣",
      "suitAlt": "1♣",
      "rank": "01",
      "rankA": "5A",
      "rankFixed": "01 C"
    },
    ...
  },
  "faceTemplates": [
    {
      "border": false,
      "radius": false,
      "objects": [
        {
          "type": "image",
          "x": 0,
          "y": 0,
          "width": 103,
          "height": 160,
          "value": "/i/cards-default/2B.svg",
          "color": "transparent"
        }
      ]
    },
    {
      "border": false,
      "radius": false,
      "objects": [
        {
          "type": "image",
          "x": 0,
          "y": 0,
          "width": 103,
          "height": 160,
          "color": "transparent",
          "dynamicProperties": {
            "value": "image"
          }
        }
      ]
    }
  ]
```

## _cardDefaults_

_cardDefaults_ contain default properties that apply to every card in a _deck_.  Usually the `width` and `height` of every card in a deck is the same, so they would normally be set in _cardDefaults_. (Note that the _cardDefaults_ given here do not actually appear in the JSON for the default deck, as these are the default values for the `width` and `height` parameters.)

## _cardTypes_

_cardTypes_ contains properties that only apply to a specific type of card (e.g. an Ace of Clubs, shown).  The values of properties for each _cardType_ that are entered in the Deck Editor are stored in _cardTypes_.  Properties set in _cardTypes_ override properties set in _cardDefaults_.

Each _cardType_ will often contain specific images.  For example, a `dynamicProperties` reference in a _faceTemplates_ object may be `"nest": "/assets/-1177660470_1251"`.  "Nest" is the variable and that assets reference is the link to an image uploaded into VTT. An a different card, the nest might reference a difference asset image. Another (more complicated, but easier to adjust once completed) method is demonstrated in the [Demo Library](https://virtualtabletop.io/DemoLibrary) in the Card Images with CSS Classes room. Using the methods demonstrated there, you could do something like `"nest": "bigNest"` and `"nest": "littleNest"`. In that case bigNest and littleNest would have the asset links on the card deck and changes to the image would be applied across all the cards.

## _faceTemplates_

_faceTemplates_ is used to define the layout for each face of the cards. 

Most decks have playing cards with identical back sides.  In the default deck the back side is the only object in the top face.  It is given a type of `image` (because it is an image), and a value that refers to the url of the image if desired.  The `x` and `y` given are relative to the card, so an image object with a `y` of 50 would appear 50 pixels below the top of the card. For images, the color is what will show through transparent portions of the image, and for text it is the text color.  Background color would need to be set in `css` in either _cardDefaults_, or in _faceTemplates_ (in the same spot where `border` and `radius` are set in the default deck).

The second _faceTemplate_ in the default deck specifies that the face of each card will have a different image, by using _dynamicProperties_. For this _faceTemplate_, `"dynamicProperties":{"value":"image"}` says use the value of the card's "image" property (stored in _cardTypes_) for the object's "value" property.

Each card in the default deck has two faces, so there are two _faceTemplates_ defined.
In general, however, a _faceTemplate_ can be an array of objects, one for each face. Each object contains an array , `"objects"`. Each element of the `"objects"` array specifies a property of the corresponding face. A property is the same for all cards if the value is set directly in the object element. _dynamicProperties_ is used to map card properties to object properties. Each key of `dynamicProperties` specifies the name of an object property to provide. The value of that key is the name of the property of the card to use. Consider the following `faceTemplates` specification:

```json
  "faceTemplates": [
    {
      "objects": [
        {
          "type": "image",
          "color": "blue",
          "width": 140,
          "height": 127
        }
      ],
      "border": 4
    },
    {
      "objects": [
       {
          "type": "image",
          "width": 10,
          "height": 10,
          "css": "background:red;border-radius:100%;border:2px solid darkred",
          "dynamicProperties": {
            "x": "x2",
            "y": "y2"
          }
        },
        {
          "type": "text",
          "x": 0,
          "y": 0,
          "fontSize": 20,
          "textAlign": "center",
          "width": 140,
          "dynamicProperties": {
            "value": "city",
            "css": "fontColor"
          }
        }
      ]
    }
  ]
```
This provides face templates for a deck in which each card contains two faces. The first face is blue for all cards, with the given width and height, and a 4 pixel border. The contents of the second face depend on the card. The second face has two elements on it. The first is a 10x10 pixel image, specified by the `css` to be a red circular dot. It is placed on each card at position `(x2, y2)`, where `x2` and `y2` are properties of the card itself. The second element on the face is text with fontSize 20, positioned at the upper left corner of the card (at `(0,0)`) and centered. The text on each card is given by the `city` property of the card and the color of the text is the `fontColor` property of the card. If using css in a `faceTemplate` object, you must use the simple (string) form of css. For example, in this case, in a specific card in `cardTypes` you could specify `"fontColor":"color:red"` and red would be applied to the text on that card and in another card it could be `"fontColor":"color:blue"`. But you cannot use the object css form in this scenario: `"fontColor":{"default":{"color":"red"}}`.

In addition to defining face objects, _faceTemplates_ can set properties linked to the active face through a `"properties"` object. Properties defined in the `"properties"` object of a face become the default for that property when that face is active (overriding properties sent in _cardDefaults_ but not properties set in _cardTypes_ or directly on the card).

In the following often requested example from the default deck, a `properties` parameter has been added that enlarges only the face up side since there is no point in enlarging the back of the card.

```JSON
"faceTemplates": [
    {
      "objects": [
        {
          "type": "image",
          "width": 103,
          "height": 160,
          "value": "/i/cards-default/2B.svg"
        }
      ]
    },
    {
      "objects": [
        {
          "type": "image",
          "width": 103,
          "height": 160,
          "dynamicProperties": {
            "value": "image"
          }
        }
      ],
      "properties": {
        "enlarge": 2     
      }
    }
  ]
```

Additional properties that will not be displayed on the cards can be added to each _cardType_ directly.  For example, it is possible to create a _changeRoutine_ or _clickRoutine_.

## _faceTemplates_: html

The _faceTemplate_ examples discussed in the previous section objects consisting of either image or text. A third available category is html. This allows for styled text, inline embedded images, and generally most anything that is allowed in html.  Here is an example where html is the 3rd element on this particular object. Additional examples are in the Decks tutorial, HTML variant.

```
"faceTemplates": [
    {
      ...
    },
    {
      "objects": [
       {
          "type": "image",
          ...
        },
        {
          "type": "text",
          ...
        },
        {
          "type": "html",
          "css": {
            "body": { "display": "flex"; "flex-direction": "column" },
            ".desc": { "flex": 1 },
            ".footer": { "font-size": "12px" },
          }
          "x": 0,
          "y": 60,
          "width": 140,
          "height": 64,
          "value": "<div class=desc>${PROPERTY description}</div><div class=footer>${PROPERTY summary}</div>"
        },
      ]
    }
  ]
```

## Editing decks and cards

Once defined, decks and cards can be edited in two different ways. The Deck Editor (accessed by clicking on the Edit button on the main screen and then clicking on the deck) is used to edit the ID of _cardTypes_, the _dynamicProperties_ of _cardTypes_, and the number of cards for each _cardType_.  The Upload Card Image(s) button is used to add new _cardTypes_ with new dynamic images.  Existing _cardTypes_ with images in _dynamicProperties_ will have their own upload button.

The Deck Editor deals with values similar to the way the JSON editor does.  Literals (true, false, and numbers) remain as literals.  Empty strings appear as "" (as in the JSON editor).  Blank spaces in the Deck Editor will result in the property being deleted in the cardType. Carriage returns can be indicated with \n.  Anything with letters or with quotation marks around is treated as a string. The Deck Editor will allow you to change, for each cardType, any property that appears in a _dynamicProperties_ object of the deck's _faceTemplates_. Note that cards may define other properties (such as `"suit": "S"` in the example above) that are properties of the cards but which are not editable in the deck editor. 

The second way of editing decks and cards is by using the JSON editor. This method allows you to edit the JSON directly, which has the advantage that you can zero in immediately on what to change, and gives you the ability to edit properties that may not show up in the Deck Editor. However, you may find the Deck Editor more intuitive, particularly when adding additional instances of a particular card. Also note that If you delete the `cardType` entry while a widget with that `cardType` still exists, the widget does not get automatically deleted. It remains in the room as a card with a transparent front until you refresh.
