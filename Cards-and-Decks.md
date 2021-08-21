## Cards

Cards are a type of widget with specific behavior and default settings designed to simulate different types of cards.  Most of the properties of card widgets are defined in their deck, and every card must belong to a deck.  Cards are not visible in edit mode, but they are selectable in the JSON editor.  In the JSON editor (or by using SET) a property can be set on the cards directly, and that property will override any properties set in cardDefaults or cardTypes.

Although one normally thinks of cards as having two faces, a front and a back, cards in VirtualTableTop can have an arbitrary number of faces.

## Decks

A deck consists of a number of cards, each of which is an instance of a _cardType_. The properties of each card are defined by the _cardDefaults_, _faceTemplates_, or _cardTypes_ properties of _decks_.  

A deck may have multiple instances of a given _cardType_ (for example, a standard 54-card deck might have two identical jokers); it may also have no instances of a given _cardType_ (for example, the default deck contains _cardTypes_ defining jokers, but the deck itself contains no jokers, so contains no _cards_ of that _cardType_). 

_Decks_ appear in edit mode as a circle with two rectangles and a number inside it. The number reflects the number of cards in the deck. For example, the default deck shows 52, because the jokers are not in the _deck_ but are included as one of the _cardTypes_ and can be added to the deck using the Deck Editor. Editing a deck by this method allows you to edit each card in the deck. _Decks_ can also be selected in the JSON editor by using the appropriate function key, but editing individual cards in the JSON editor requires actually selecting the card in question; cards cannot be accessed from the _deck_ from within the JSON editor.

A portion of the JSON for the default deck is shown below. The various elements are described after that.
```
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
          "valueType": "static",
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
          "valueType": "dynamic",
          "value": "image",
          "color": "transparent"
        }
      ]
    }
  ]
```

## _cardTypes_

_cardTypes_ contains properties that only apply to a specific type of card (e.g. an Ace of Clubs, shown).  The values of dynamic properties for each _cardType_ that are entered in the Deck Editor are stored in _cardTypes_.

## _cardDefaults_

_cardDefaults_ contain default properties that apply to both sides of every card in a _deck_.  Usually the `width` and `height` of both sides of every card in a deck is the same, so they would normally be set in _cardDefaults_. (Note that the _cardDefaults_ given here do not actually appear in the JSON for the default deck, as these are the default values for the `width` and `height` parameters.)  Properties set in _cardDefaults_ will override properties set in _cardTypes_.


## _faceTemplates_

_faceTemplates_ is used to specify additional properties that apply to all cards in a deck. 

Most decks have playing cards with identical back sides.  In the default deck the back side is the only object in the top face.  It is given a type of `image` (because it is an image), a `valueType` of `static` (because it is the same for all cards in the deck), and a value that refers to the url of the image.  The `x` and `y` given are relative to the card, so an image object with a `y` of 50 would appear 50 pixels below the top of the card. For images, the color is what will show through transparent portions of the image, and for text it is the text color.  Background color would need to be set in css in either _cardDefaults_, or in _faceTemplates_ (in the same spot where `border` and `radius` are set in the default deck).

The second _faceTemplate_ in the default deck specifies that the face of each card will have a different image, by using `"valueType": "dynamic"`. For this _faceTemplate_, `"value": "image"` says that the property being propagated to each card is named `"image"`, and `"type": "image"` means that that property should be given an image as its value. 

Each card in the default deck has two faces, so there are two _faceTemplates_ defined.
In general, however, a _faceTemplate_ can be an array of objects, one for each face. Each object contains an array , `"objects"`. Each element of the `"objects"` array specifies a property of the corresponding face. A property is the same for all cards if its array element specifies `"valueType": "static"`. A property may be customized for each card if its array element specifies `"valueType": "dynamic"`, in which case the name of the custom property is given by the `value` and ts type (`"image"` or `"text"`) is given by the `type`.

Additional properties that will not be displayed on the cards can be added to each _cardType_ directly.  For example, it is possible to create a _changeRoutine_ or _clickRoutine_.

Properties set in _faceTemplates_ will override properties set in _cardDefaults_, _cardTypes_, or on the card. However, text cannot be set in _faceTemplates_.


## Editing decks and cards

Once defined, decks and cards can be edited in two different ways. The Deck Editor (accessed by clicking on the Edit button on the main screen and then clicking on the deck) is used to edit the ID of _cardTypes_, the `dynamic` properties of _cardTypes_, and the number of cards for each _cardType_.  The Upload Card Image(s) button is used to add new _cardTypes_ with new dynamic images.  Existing _cardTypes_ with `dynamic` images will have their own upload button.  The count for each card may also be set in the Deck Editor. 

The Deck Editor deals with values similar to the way the JSON editor does.  Literals (true, false, and numbers) remain as literals.  Empty strings appear as "" (as in the JSON editor).  Blank spaces in the Deck Editor will result in the property being deleted in the cardType. Carriage returns can be indicated with \n.  Anything with letters or with quotation marks around is treated as a string.will allow you to change, for each defined card, any property that appears in the associated _faceTemplates_ with the `dynamic` property.

Any property you want to be able to alter in the Deck Editor or that you want to show up on cards needs to be a property within `objects` on one face. Note that cards may define other properties (such as `"suit": "S"` in the example above) that are properties of the cards but which are not editable in the deck editor. 

The second way of editing decks and cards is by using the JSON editor. This method allows you to edit the JSON directly, which has the advantage that you can zero in immediately on what to change, and gives you the ability to edit properties that may not show up in the Deck Editor. However, you may find the Deck Editor more intuitive; in particular, it is difficult to add additional instances of a particular card using the JSON editor, while it is quite easy using the Deck Editor.
