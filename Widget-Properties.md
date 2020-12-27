The room is 1600x1000px. It is then scaled to completely cover the browser window (while keeping the aspect ratio). So all pixel values in the properties are in relation to those 1600x1000.

If you are familiar with the playingcards.io JSON format, you might be looking for _boards_, _counters_ and _hands_. _Hands_ are just a _holder_ with a few properties preset. _Counters_ are just a preset with _labels_ and _buttons_. _Boards_ are just _BasicWidgets_.

- [Global properties for every widget](#global-properties-for-every-widget)
- [BasicWidget](#basicwidget)
- [Button](#button)
- [Card](#card)
- [Deck](#deck)
- [Holder](#holder)
- [Label](#label)
- [Pile](#pile)
- [Spinner](#spinner)

# Global properties for every widget

Please note that some widget types override the global default value. See tables below.

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| id        | <generated>         | A unique identifier of a widget. Pretty much any string but avoid weird stuff. |
| type      |                     | This is a special value that determines what class the widget instantiates. See below for further properties of the different types. Valid values are: "button", "card", "deck", "holder", "label", "pile", and "spinner". If no value (or any other value) is given, it will become a _BasicWidget_. |
| x, y      | 0                   | The left and top offsets in pixels relative to the parent widget. |
| width, height | 100             | The width and height of the widget in pixels. |
| z         | 0                   | The Z coordinate. Widgets with higher Z coordinate are on top of others.<br />The property _layer_ devides the Z coordinates into different layers.<br />The Z coordinate only affects children of the same parent. See _inheritChildZ_. |
| layer     | 0                   | Widgets with layer 0 are always below widgets with layer 1 (if they have the same parent).<br />Technically, the real [CSS z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index) is calculated by (_layer_+10)*100000+_z_. See _inheritChildZ_. |
| inheritChildZ | false           | See _z_ and _layer_. If this is set to true, the widget will inherit the largest layer+z combination of its children.<br />It was introduced to make it possible to have a button on top of a holder that disappears when cards are put into the holder.<br />As a child, the card just becomes part of the holder and will be rendered at the same Z coordinate. So without this property the button would be above the card. |
| rotation  | 0                   | Rotation of the widget in degrees.<br />It is worth noting that children "inherit" this because they become part of their parent. So if you create a holder with a 15° rotation, any cards put into it will be rotated 15° (plus their own rotation value). |
| scale     | 1                   | Scale factor of the widget.<br />The same inheritance as for _rotation_ applies. So if you scale the hand by 2, all cards in it will be displayed at twice their normal size. |
| classes   | ""                  | CSS classes that will be added to the widget. This is currently mainly used for _BasicWidget_s and for transparent _Holder_s. |
| typeClasses | "widget"          | Further CSS classes that will be added to the widget. These are the internal ones "widget" and the ones specific to the widget type.<br />This is not intended to be changed but if you want to break stuff, go ahead. |
| css       | ""                  | Custom CSS that will be added to the widget. For example "border-radius: 100%; background: red". |
| movable   | true                | If set to false, the widget will only be movable in edit mode. |
| movableInEdit | true            | If set to false, the widget will not be movable in edit mode.<br />This is sometimes useful for child widgets of more complex widget groups. For example buttons of counters. |
| grid      | []                  | This is an array of "snap to grid" definitions. Each object in the array must have _x_ and _y_ (distance between two objects).<br />Optionally it can contain _minX/Y_ and _maxX/Y_ to limit where the grid takes effect.<br />It can also have _rotation_ to force the widget's _rotation_ at that snap point and _offsetX/Y_ for offsetting the complete grid. |
| enlarge   | false               | This can be false or a number. If it's a number, the widget will show an enlarged version of itself as an overlay. The number is the scale. So a 3 says that the enlarged version is 3x the size of the widget. |
| overlap   | true                | If set to false, this widget will override the _stackOffsetX/Y_ of a _holder_ so that it will be completely visible. |
| ignoreOnLeave | false           | If set to true, this widget will ignore the _onLeave_ property of a _holder_.<br />In practice this let's you choose if a card will be flipped to its back side when leaving the hand. |
| parent    | null                | This is null if the widget is directly on the main room surface. Or it is the _id_ of another widget. |
| owner     | null                | If this is not null, it is the name of a player (see player list overlay). If it is a player name, this widget will only be visible for this player. See _childrenPerOwner_ of _holder_.<br />This makes the hand only show your own cards. |
| dropOffsetX, dropOffsetY | 0    | IF this widget gets another widget as child, the child will get these _x_,_y_ coordinates relative to the widget. |

# BasicWidget

This is a somewhat generic widget. It can be used to add an image but it also has some more complex features.

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| text      | ""                  | Text that will be displayed on the widget. Use _css_ to change size and other properties.<br />See the unicode images at the bottom of the "Game Pieces" column in the "Add widget" overlay as examples. |
| layer     | 1                   | Just a different default. Puts the widget above cards (assuming this will be used mostly for tokens / game pieces).<br />The "Upload board" button sets this to -4. |
| classes   | ""                  | The same global default. But the default game pieces are implemented using classes: "classicPiece", "checkersPiece" and "pinPiece". |
| color     | "black"             | The color can be any value supported by CSS. It is exposed as the CSS variable --color and is used by the game piece classes. |
| faces     | [ {} ]              | When clicking the widget, it cycles through its faces. This property is an array of objects that each contain widget properties. This way you can override any property of the widget.<br />Right now you should make sure that if you use a property in one face definition, you set that same property in all the other face definitions as well.<br />An example for this is the default checkers piece that changed its _classes_ on click. |
| activeFace | 0                  | The index of the _faces_ array that is currently active. This is what changes when you click the widget. |

# Button

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| width, height | 80              | Just a different default. |
| typeClasses | "widget button"   | Just a different default. This gives the button its default appearance. Removing the class "button" MIGHT also break its functionality. |
| layer     | -1                  | Just a different default. Puts the button below cards/tokens. |
| movable   | false               | Just a different default. |
| text      | ""                  | The text displayed on the button. |
| classes   | ""                  | The same global default. But buttons support a "transparent" class here that removes the default white background. |
| clickRoutine | []               | This is what happens when you click the button. See [[Buttons]]. |

# Card

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| width     | 103                 | Just a different default. |
| height    | 160                 | Just a different default. |
| typeClasses | "widget card"     | Just a different default. This gives the card its default appearance. Without the class "card" the objects defined in the _deck_ will not display properly. |
| activeFace | 0                  | The index of the currently visible card face. This is what changes when you click the card (or flip the card using a button). The faces are defined in the _deck_. |
| deck      | null                | This is the _id_ of a _deck_.<br />Leaving this null will probably break or at least make the card REALLY useless.<br />If you want to create a card without a deck, consider using a _BasicWidget_. |

# Deck

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| width, height | 86              | Just a different default. |
| typeClasses | "widget deck"     | Just a different default. This gives the deck its default appearance and hides it in non-edit mode. |
| cardDefaults | {}               | An object of any properties that will be "added" to all the cards belonging to this deck. See _cards_. |
| faceTemplates | []              | The definition of how the different faces of the cards look like. This will be its own wiki page. |
| cardTypes | {}                  | The definition of all different card types. This will be its own wiki page. |

# Holder

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| width     | 111                 | Just a different default. It's the default _card_ _width_ plus two times _dropOffsetX_. |
| height    | 168                 | Just a different default. It's the default _card_ _height_ plus two times _dropOffsetY_. |
| movable   | false               | Just a different default. |
| layer     | -3                  | Just a different default. Above boards but below everything else. |
| typeClasses | "widget holder"   | Just a different default. This gives the holder its default appearance. No guarantees if you change this. |
| dropTarget | { "type": "card" } | This defines what widgets can be put into this holder. It can check any property of the potential child.<br />The default is that any _card_ works. A good example would be using _deck_ instead. |
| dropOffsetX, dropOffsetY | 4    | Just a different default. |
| alignChildren | true            | If set to false, a new child will not be aligned to the holder. So you can have a hand area where the player can put widgets wherever he wants. |
| childrenPerOwner | false        | If set to true, a new child will have its _owner_ set to the player dragging the child.<br />This is set to true when you add a new hand. |
| onEnter   | {}                  | A set of properties that is applied to new children when they enter this holder.<br />For example setting the _activeFace_ to 1 so cards flip to their front face when putting them into the hand. |
| onLeave   | {}                  | See _onEnter_. Only applied when the child leaves the holder. |
| stackOffsetX, stackOffsetY | 0  | If _alignChildren_ is true, the first child will get _dropOffsetX_ as its _x_; the second child will get _dropOffsetX_+_stackOffsetX_ as its _x_ and so forth. So this is the offset between children (cards) for example in the _hand_. See _overlap_ for an exception. |

# Label

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| height    | 20                  | Just a different default. |
| movable   | false               | Just a different default. |
| layer     | -2                  | Just a different default. Above boards and holders but below everything else. |
| typeClasses | "widget label"    | Just a different default. Without "label" it will be weird. Because _editable_. |
| text      | ""                  | The text displayed on the label. |
| editable  | false               | If this is set to true, players can edit the _text_ while playing. |
| twoRowBottomAlign | false       | This is a pretty hack way to make the label resemble playingcards.io holder labels.<br />If the text does not span two rows, a padding-top value is applied to make it bottom aligned.<br />The problem is that labels are always a <textarea>. That will probably change. |

# Pile

Piles are multiple cards with a handle to move, shuffle or flip all of them.

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| x, y      | 4                   | Just a different default. It's 4 because the _dropOffsetX/Y_ on _holders_ is 4 by default. |
| height, width | 1               | Just a different default. This is set to its first child when it is created on the fly. |
| movable   | false               | Just a different default. |
| layer     | -2                  | Just a different default. Above boards and holders but below everything else. |
| typeClasses | "widget pile"     | Just a different default. Without "pile" the handle probably totally breaks. |
| alignChildren | true            | This is a _holder_ property but if this is false, the pile would not properly stack its children/cards. |
| inheritChildZ | true            | Just a different default. For the player the pile is just a "virtual" object so it should inherit the Z value of its children. |

# Spinner

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| height, width | 110             | Just a different default. Non-square spinners probably break in horrible ways. |
| movable   | false               | Just a different default. |
| typeClasses | "widget spinner"  | Just a different default. Without "spinner" the spinner will die a horrible death. |
| options   | [1,2,3,4,5,6]       | The different values the spinner can output. The default is equivalent to a normal die. |
| value     | "🎲"                | The current value of the spinner that is displayed on top of it. Changed when clicking/spinning it. |
| angle     | 0                   | The angle of the arrow in degrees. It determines the _value_ but if you edit the widget directly, they can differ until someone spins the spinner again. Right is 0, Bottom is 90. |
| backgroundCSS | ""              | Custom CSS that will be added to the generated background SVG (the _options_). |
| spinnerCSS | ""                 | Custom CSS that will be added to the spinning arrow (the arrow itself is the background-image). |
| valueCSS  | ""                  | Custom CSS that will be added to the overlay circle that shows the current value. |
