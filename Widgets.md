
## Introduction to Widgets

VirtualTabletop uses various types of _widgets_ as a visual representation of objects you need for playing a particular game. Each of these types is described in detail below. To better illustrate their usage, it's helpful to consider typical pieces you find in a game box:

* Boards. A board is typically represented as a [_BasicWidget_](#basicwidget) as it's mostly just a background image. Many boards have designated areas to place cards on. Represent these areas with [_holders_](#holder), which are drop-zones that automatically align cards dragged onto them. They can be configured with a background image, but also be made transparent or invisible as needed.

* Seats. A player seat may be represented as a [_seat_](#seat). Seats can be given indices to control the order of play, and widgets can be linked to seats so that they are visible only to that player (for this bit of functionality, see the `onlyVisibleForSeat` and `linkedToSeat` properties in the [global properties](#global-properties-for-every-widget) section below).

* Tokens (e.g. "flat" game pieces made out of cardboard or plastic). A token is typically represented as a [_BasicWidget_](#basicwidget) or a [_card_](#card). Use [_BasicWidgets_](#basicwidget) if all you need is to display an image and/or text. Use [_cards_](#card) when you need the tokens to be stackable in a pile, so players can see how many are stacked together and move them as a group.

* Writeable objects (e.g. paper/cardboard with blank areas to write on). A writeable object is typically represented by a [_label_](#label), a [_canvas_](#canvas), or a [_scoreboard_](#scoreboard) because these widget types allow players to write and update the label text, draw on the canvas, or keep score.

* 3D objects (e.g. meeples, chess pieces, etc.). A 3D object is typically represented as a [_BasicWidget_](#basicwidget), a [_card_](#card) or a [_holder_](#holder). Use [_cards_](#card) when you need the object to be stackable in a pile, so players can see how many are stacked together and move them as a group. Use a [_holder_](#holder) when you need the object to have one or more "slots" where other game pieces can be placed in or taken out (e.g. a card holder).

* Randomizer objects (e.g. [_dice_](#dice), spin wheels, "tossable" figures, etc.). Anything that is used to determine a random value is typically represented as a [_spinner_](#spinner) or a [_card_](#card). Use [_cards_](#card) if you need the objects to be stackable in a pile, so players can see how many are stacked together and move them as a group. Note that [_cards_](#card) in VirtualTabletop can have more than two sides/faces, so a typical die could be represented by a 6-sided [_card_](#card) which can be flipped to a random side using [[routines|Functions#routines]].

* Timers are represented by [_timers_](#timer), which are programmable count-down or count-up widgets that can cause routines to execute at prespecified times.

* A [_deck_](#deck) defines the properties of one or more cards. Think of [_cards_](#card) as blank pieces of cardboard. The _deck_ defines what image is shown on the card sides and how many cards of the same type should exist in the game. A standard deck with 52 playing cards has 52 individual card definitions, but many game boxes come with multiple cards of identical look, and that's where _deck_ definitions become useful. In addition, when two or more [_cards_](#card) are stacked on a game table, they may form a [_pile_](#pile). [_Piles_](#pile) are visually represented by a circular handle displaying the number of [_cards_](#card) it contains. The handle can be used to move the cards as a group. Clicking on the handle also allows players to shuffle or flip the [_cards_](#card) within the [_pile_](#pile). The section on [[Cards and Decks]] provides more detailed information on the attributes of [_decks_](#deck) and [_cards_](#card).

In addition, VirtualTabletop offers [_Button_](#button) widgets which can be configured to execute one or more functions, such as moving [_cards_](#card), updating a [_label_](#label), performing math calculations or working with arrays. While these have no direct counterpart in the game box, they generally represent actions that someone playing the game might take. Note that while [_buttons_](#button) are the most natural place to put a sequence of actions (called a _routine_), _routines_ may in fact be added to any widget. _Routines_ are discussed in more detail at [[Routines|Functions#routines]].


If you are familiar with the playingcards.io JSON format, you might be looking for _boards_, _counters_ and _hands_. As noted above, _boards_ are generally just _BasicWidgets_. _Hands_ are just a _holder_ with a few properties preset. _Counters_ are just a combination of _labels_ and _buttons_.

# Widget Overview  

VirtualTabletop offers the following widgets (in alphabetical order):

- [BasicWidget](#basicwidget)
- [Button](#button)
- [Canvas](#canvas)
- [Card](#card)
- [Deck](#deck)
- [Dice](#dice)
- [Holder](#holder)
- [Label](#label)
- [Line](#line)
- [Pile](#pile)
- [Scoreboard](#scoreboard)
- [Seat](#seat)
- [Spinner](#spinner)
- [Timer](#timer)

Each of these widgets has a number of properties that may be configured by the game creator to alter the function or appearance of the widget. In particular, each widget has a default color; these colors are summarized in the section on [widget colors](#widget-colors), along with information about how to change them. 

Note that there are a number of [global properties for every widget](#global-properties-for-every-widget) that provide defaults for any widget. 

The VirtualTabletop room is 1600x1000px by default. It is then scaled to completely cover the browser window (while keeping the aspect ratio). All pixel values given below in the properties are relative to that room. A game can choose a different board size and shape (for example a square or portrait board) under [[Game Settings|Edit-Mode-Game-Settings]] in Edit Mode; the coordinates below are then relative to that board instead.


# Global properties for every widget

Please note that some widget types override the global default value. See tables below.

And keep in mind that any of these properties (except _type_ and read-only properties) may be updated while playing the game. For example _x_, _y_ and _z_ will change when dragging widgets, and _parent_ will change when moving a widget to a holder. But all of them can be changed using [[Functions|Functions]].

| Property  | Default value       | Description           | Tutorial              |
| --------  | ------------------- | --------------------- | --------------------- |
| _absoluteRotation| null<br/> (read-only)| `_absoluteRotation` returns the total rotation of a widget including the rotation that occurs in parent widgets. Read-only properties do not trigger change routines - this value is the sum of `rotation` for this widget and each of its parent widgets.|[Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| _absoluteScale| null<br/> (read-only)| `_absoluteScale` returns the effective scale of a widget including scale that occurs in parent widgets. Read-only properties do not trigger change routines - this value is the product of `scale` for this widget and each of its parent widgets.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| _absoluteX| null<br/> (read-only)| `_absoluteX` returns the room x coordinate of the widget's insertion point (`x`,`y` in the parent widget's coordinate system). Read-only properties do not trigger change routines - this value can be affected by `x`, `y`, `scale`, and `rotation` of any of the widget's parents in addition to the widget's own `x` and `y` value.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| _absoluteY| null <br/> (read-only)| `_absoluteY` returns the room y coordinate of the widget's insertion point (`x`,`y` in the parent widget's coordinate system). Read-only properties do not trigger change routines - this value can be affected by `x`, `y`, `scale`, and `rotation` of any of the widget's parents in addition to the widget's own `x` and `y` value.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| _ancestor | null (read-only) |  `_ancestor` is the same as `parent` unless the `type` of the parent widget is `pile`. If the parent widget is a pile then the closest ancestor that is not a pile (usually the pile's `parent`, `null` if the pile's `parent` is `null`) is returned. Read-only properties do not trigger change routines - if you want to run a routine when `_ancestor` changes, check for changes to `_ancestor` using a `parentGlobalUpdateRoutine` . | [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| audio | null | Temporary property to trigger audio to play.  The `audio` property will not trigger a changeRoutine (to prevent infinite loops), but will trigger an audioChangeRoutine.  Do not try to use your own `audio` property on a widget, because the property will get deleted automatically. |[Audio](https://virtualtabletop.io/tutorial/functions-audio)|
| animatePropertyChange | [] | Adds a temporary CSS class when one of the configured properties changes. Each entry may be a property name or an object that configures the property, class name, and duration. Also see [[Using-CSS#animatepropertychange]] | [CSS](https://virtualtabletop.io/tutorial/appearance-css) |
| borderRadius | null | Applies the css `border-radius` property to the widget. Using `border-radius` in the `css` widget property is deprecated in favor of setting the `borderRadius` widget property instead. A positive numerical value will set the radius for all corners in pixels. String values such as `"50%"` can also be used. String values must only use literal numerical values (no use of css `calc()` or `var()` functions) and all units must be `px` or `%` (other css length units are not supported), but otherwise follow the [css specification](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius) allowing the x and y radius for each corner to be set separately.||
|_centerAbsoluteX| null<br/>(read-only)|`_centerAbsoluteX` returns the room x coordinate of the center of the widget. Read-only properties do not trigger change routines - this value can be affected by `x`, `y`, `scale`, and `rotation` of any of the widget's parents in addition to the widget's own `x` and `y` value.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
|_centerAbsoluteY| null<br/>(read-only)|`_centerAbsoluteY` returns the room y coordinate of the center of the widget. Read-only properties do not trigger change routines - this value can be affected by `x`, `y`, `scale`, and `rotation` of any of the widget's parents in addition to the widget's own `x` and `y` value.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| changeRoutine |  []  | When any property of the widget changes, this [[routine\|Functions#routines]] is called. If you want to restrict execution to changes in a particular property, use `<propertyName>ChangeRoutine` (for example, `millisecondsChangeRoutine` will fire only when the milliseconds value of its timer changes).   | [Routines](https://virtualtabletop.io/tutorial/operations-routines)|
| classes   | ""                  | CSS classes separated by spaces that will be added to the widget. This is currently mainly used for _BasicWidgets_ and for transparent _Holders_. |
| clickable | true                | When set to false, the widget will ignore clicking (manually as well as via CLICK operation) |
| clickRoutine | []   |  This [[routine\|Functions#routines]] is called when the widget is clicked, assuming its _clickable_ property is true.  |[Routines](https://virtualtabletop.io/tutorial/operations-routines)|
| clickSound | null | Indicates the url of a sound to automatically play when the widget is clicked on. The sound plays for all players. Placing an AUDIO function in a clickRoutine will override this. The **Click sound** row in [[Interaction & display\|Edit-Mode-Edit-Widgets#interaction--display]] sets it from the bundled sound library, an uploaded file or a typed url; the JSON editor offers the same sound picker on the `clickSound` line. |[Audio](https://virtualtabletop.io/tutorial/functions-audio)|
| css       | ""                  | Custom CSS that will be added to the widget. For example "border-radius: 100%; background: red". More details: [[Using-CSS]]|[CSS](https://virtualtabletop.io/tutorial/appearance-css)|
| display | true  | Indicates whether the widget is visible in the room. Not applicable for seats as the display property there is used for the playerName. When set to false, a button on the top of the screen in Edit Mode will alternately show and hide widgets with false. When not in Edit Mode, widgets with false cannot be seen or used by players.|
| dragging | null  | The playerName of the player currently dragging the widget. Used internally along with `hoverTarget` to implement behavior of `hoverInheritVisibleForSeat`; not intended to be set by game. |[Dragging](https://virtualtabletop.io/tutorial/properties-dragging)|
| dragLimit | {}  | Limits the area a widget can be dragged in. Each value is optional. In its simplest form it is a rectangle the widget's top-left corner cannot leave: `"dragLimit": { "minX": 0, "maxX": 100, "minY": 0, "maxY": 100}`.<br /><br />Each of the four sides can also use dynamic properties instead of a number: `"dragLimit": { "minX": 0, "maxX": "${PROPERTY width OF board} - ${PROPERTY width}" }`.<br /><br />For areas that are not rectangles, add a _condition_ - one inequality in `x` and `y`, or an array of them, all of which have to hold: `"dragLimit": { "condition": "(x - 260)^2 + (y - 380)^2 < 200^2" }` or `"dragLimit": { "condition": [ "y > x - 500", "y < 620", "x > 620" ] }`. Conditions are checked in addition to the four sides, not instead of them.<br /><br />_alignX_ and _alignY_ pick which point of the widget the limit holds, as a fraction of its size: 0 (default) is the left/top edge, 0.5 the middle, 1 the right/bottom edge. That point is also what `x` and `y` mean in a condition.<br /><br />Everything is evaluated while the widget is being dragged, so the area follows the state during the drag. A widget refused a position is placed where the area comes closest to the pointer (sliding along the boundary), and only ever moves to positions it can reach without leaving the area on the way. A widget that is already _outside_ its area moves freely until it is back inside, and an expression that cannot be read (a typo, a widget that no longer exists) limits nothing. See [Position expressions and conditions](#position-expressions-and-conditions) for what an expression may contain.  |[dragLimit](https://virtualtabletop.io/tutorial/properties-draglimit)|
| dropLimit | -1  | Usually only holders accept widgets being dropped into them, but if `dropLimit` is set to something other than 0 and `dropTarget` is also set, then widgets matching the `dropTarget` requirements will become a child of the widget they are dropped on to. A limit other than -1 caps how many widgets a player can drag in: the widget stops being a valid drop target once the limit is reached (a widget that is already a child can always be dropped back in). This is a rule for manual drags only - routines (`MOVE`, `CLONE`, `SET` parent), "Split the pile" and the JSON editor ignore it. See [Line](#line) and [Pile](#pile) for what the limit counts there. |
| dropOffsetX, dropOffsetY | 0    | IF this widget gets another widget as child, the child will get these _x_,_y_ coordinates relative to the widget. |[Holders](https://virtualtabletop.io/tutorial/types-holder) (Offset variants)|
| dropTarget | null  | Usually only holders accept widgets being dropped into them, but if `dropLimit` is set to something other than 0 and `dropTarget` is also set, then widgets matching the `dropTarget` requirements will become a child of the widget they are dropped on to. |
| enlarge   | false               | This can be false or a number. If it's a number, a version of the widget will be displayed as an overlay.  Enlarge is activated when a player mouses-over a widget or when they touch a widget on a touchscreen for half a second or longer. The number is the scale applied to the enlarged widget (the scale property of the widget is ignored in the enlarged widget). So a 3 says that the enlarged version is 3x the size of the widget. A 0.5 would actually show a version that's half as big as the original.<br><br> The enlarged widget gets styles from the widget's stylesheet by making a copy of the stylesheet with the id of the widget replaced with the id of the enlarged widget. Styles targeting only the enlarged widget can be created in a widget stylesheet by starting a selector with `#enlarged`. The enlarged widget uses css `position: fixed` to be positioned near the edge of the viewport; defaulting to the top corner on the opposite side of the viewport as the pointer. CSS variables containing the viewport position of the room (`--roomTop`, `--roomLeft`) and original widget (`--originalLeft`,  `--originalTop`,  `--originalRight`, `--originalBottom`) are provided; use `--scale` when calculating offsets from these variables if you want the offset scaled to match the room. The enlarged widget can be positioned relative to the pointer by styling with `position: relative`. |[Enlarge](https://virtualtabletop.io/tutorial/properties-enlarge)|
| enterRoutine | []   | Triggers the activation of [[Functions]] or [[Dynamic Expressions]] when a widget "enters," in the same way that clicking a button activates a clickRoutine. In this case, entering takes place when a widget becomes a child of the widget with the enterRoutine.|[Routines](https://virtualtabletop.io/tutorial/operations-routines)|
| fixedParent |  false  | When set to true the parent of this widget will not change when it is being dragged by a player (or editor). Automation can still change it though. |[Layer and Z](https://virtualtabletop.io/tutorial/fundamental-widget-properties)|
| grid      | []   | This is an array of "snap to grid" definitions. Each object in the array must have _x_ and _y_ (distance between two objects). Example: `[{ "x": 100, "y": 150 }]`<br /><br />Optionally it can contain _minX/Y_ and _maxX/Y_ to limit where the grid takes effect. Example: `[{ "x": 103, "y": 60, "minX": 400, "maxX": 1200, "minY": 300, "maxY": 700}]`<br /><br />It can also have other grid location specific properties. For example, you can use _image_ to change the image displayed at that snap point.  Or use _rotation_ to force the widget's _rotation_ at that snap point plus _offsetX/Y_ for offsetting the complete grid. _offsetX_ and _offsetY_ are expressed in pixels. Example: `[{ "offsetX": 200, "x": 300, "y": 173.2, "rotation": 90 }, { "offsetX": 350, "offsetY": 86.6, "x": 300, "y": 173.2, "rotation": 90 }, … ]`<br /><br /> By default, offset calculations are made from the top left corner of the widget, but you can use _alignX_ and _alignY_ in each grid element to modify that. Example: `[{"x": 100, "y": 100, "alignX": 0.5, "alignY": 0.9}]` where the values for _alignX_ and _alignY_ represent a percentage of the width and height of the widget from 0 to 1.<br /><br />An entry can also be limited to an area that is not a rectangle by giving it a _condition_ - one inequality in _x_ and _y_, or an array of them that all have to hold. Example: `[{ "x": 100, "y": 100, "condition": "(x - 800)^2 + (y - 500)^2 < 300^2" }]`. Here _x_ and _y_ are the position the widget is dropped at (its top left corner, the same coordinates _minX/Y_ and _maxX/Y_ are measured against; _alignX_ and _alignY_ move the point that lands on the lattice, not the point the area is about). A condition is checked in addition to _minX/Y_ and _maxX/Y_, and where it does not hold that grid is simply not used. The widget snaps to another grid that covers the position, or stays where it was dropped if none does. Where it does hold, the widget lands on the nearest lattice point that is inside the area, so it never ends up just outside it. A condition that cannot be read at all leaves the grid snapping as if it were not there. See [Position expressions and conditions](#position-expressions-and-conditions). |[Grids](https://virtualtabletop.io/tutorial/properties-grid)|
| globalUpdateRoutine |  []  | When any property of any widget changes, this [[routine\|Functions#routines]] is called. If you want to restrict execution to changes in a particular property, use `<propertyName>GlobalUpdateRoutine` (for example, `ownerGlobalUpdateRoutine` will fire only when the `owner` value of any widget changes so you could update a label with the count of player owned cards).   |[Routines](https://virtualtabletop.io/tutorial/operations-routines)  |
| hidePlayerCursors| false | When set to true, the cursor indicator for other players is hidden over this widget. |
| hotkey| null | When set to an alphanumeric value (case sensitive), pressing the corresponding key on the keyboard has the same effect as clicking the widget with the mouse. |
| hoverInheritVisibleForSeat| true| Widgets dragged over the hover area of a valid `dropTarget` implement the most restrictive `onlyVisibleForSeat` property of any ancestor with this property set to true. This creates an effect similar to the `childrenPerOwner` property of holders.|
| hoverParent| null | Added to a widget picked up from a holder. The value is the `id` of the previous parent. The value remains on the widget until it is mostly out of the holder or until dropped back into the same holder. Used internally to determine when the 'showInactiveFaceToSeat` property is applied. Not intended to be set by a game. |
| hoverTarget| null | Added to a widget picked up from or being dragged over a holder. The value is the `id` of the widget that will become the parent of a widget being dragged if it is dropped. The value remains on the widget as long as it could be dropped into that holder. Used internally along with `dragging` property to implement behavior of `hoverInheritVisibleForSeat`. Not intended to be set by game. |
| id        | <generated>         | A unique identifier of a widget. Pretty much any string but control characters like newlines will probably break somewhere.<br />A widget added in edit mode without an `id` is named after its type and numbered: `button1`, `holder2`, `card3` and so on. Game pieces use the name of the piece (`pawn1`, `meeple2`), and a composite widget names its whole group after itself, like `deck1` with `deck1B`, `deck1P` and `deck1D`. Widgets created during play - by [[CLONE|Functions#clone]] or when cards are stacked into a pile - still get a random four character `id`. |
| ignoreOnLeave | false           | If set to true, this widget will ignore the _onLeave_ property of a _holder_.<br />In practice this can be used to set if a card will be flipped to its back side when leaving the hand. |
| ignoreZoom | false           | If set to true, the widget (and its descendents) will stay the same size and place on screen even if the user zooms and pans.|
| inheritChildZ | false           | See _z_ and _layer_. If this is set to true, the widget will inherit the largest layer+z combination of its children.<br />Makes it possible to have a button on top of a holder that disappears when cards are put into the holder.<br />As a child, the card just becomes part of the holder and will be rendered at the same Z coordinate. So without this property the button would be above the card. |
| inheritFrom | null | If a property is not defined in this widget, you can choose another widget from which to inherit the property. Most simply: `"inheritFrom": "otherWidgetID"` will cause any properties defined in _otherWidgetID_ to have the same values in this widget, if they are not already defined in this widget. You can also use an object to specify which properties to inherit:  `"inheritFrom": { "otherWidgetID": [ "image", "svgReplaces" ]  }`, and you can provide multiple widgets (and use "*" for the simple "inherit all"):  `"inheritFrom": { "otherWidgetID": [ "image", "svgReplaces" ],    thirdWidgetID": "*"  }`. As an alternative, you can inherit all properties except for a set of specified properties. For example, `"inheritFrom": {"otherWidgetID": ["!image"]}` inherits all heritable properties *except* `image`. *Note*: You should either specify properties that should not be inherited, such as `"!image"`, or properties that should be inherited, such as `"image"`, but should not mix and match both types in a single statement. The properties `id`, `type`, `deck`, and `cardType` cannot be inherited. Multiple nested layers of inheritance with many widgets can substantially slow down the room. (For example, if D inherits from C which inherits from B, which inherits from A). Finally, `inheritFrom` must be defined directly in the widget's JSON rather than through `cardDefaults` or similar constructs. See examples below this table for valid syntax.|[inheritFrom](https://virtualtabletop.io/tutorial/properties-inheritfrom)|
| layer     | 0                   | Indicates the layer the widget is on relative to its parent. Widgets with layer 0 are always below/behind widgets with layer 1 (if they have the same parent). Widgets with layer -1 are behind widgets with 0 and higher numbers (with the same parent).<br />Technically, the real [CSS z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index) is calculated by (_layer_+10)*100000+_z_. See _inheritChildZ_. |[Layer and Z](https://virtualtabletop.io/tutorial/fundamental-widget-properties) |
| leaveRoutine | []   | Triggers the activation of [[Functions]] or [[Dynamic Expressions]] when a widget "leaves," in the same way that clicking a button activates a clickRoutine. In this case, leaving takes place when a widget that is the child of the widget with a leaveRoutine changes its parent to null or a different parent. |[Routines](https://virtualtabletop.io/tutorial/operations-routines)|
| linkedToSeat | null   | If set to the _id_ of a _seat_ widget or to an array of _seat_ widget _id_'s, the containing widget will be visible only if that any of those seats is occupied (PCIO compatibility). |[Seats](https://virtualtabletop.io/tutorial/types-seat) (Basic variant)|
|_localOriginAbsoluteX| null<br/>(read-only)|`_localOriginAbsoluteX` returns the room x coordinate of (0,0) within the widget. This value is the same as `_absoluteX` unless the widget itself is transformed with `scale` and/or `rotate`. Read-only properties do not trigger change routines - this value can be affected by `x`, `y`, `scale`, and `rotation` of this widget or any of the widget's parents.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
|_localOriginAbsoluteY| null<br/>(read-only)|`_localOriginAbsoluteY` returns the room y coordinate of (0,0) within the widget. This value is the same as `_absoluteY` unless the widget itself is transformed with `scale` and/or `rotation`. Read-only properties do not trigger change routines - this value can be affected by `x`, `y`, `scale`, and `rotation` of this widget or any of the widget's parents.| [Widget Properties Overview](https://virtualtabletop.io/tutorial/widget-properties-overview) |
| movable  | true    | If set to false, the widget will not be movable during play by clicking and dragging. |
| movableInEdit | true            | If set to false, the widget will not be movable in edit mode.<br />This is sometimes useful for child widgets of more complex widget groups. For example buttons of counters. |
| onlyVisibleForSeat | null | If set to the _id_ of a _seat_ widget or to an array of _seat_ widget _id_'s, the containing widget will be visible only to players sitting in those seats. |[Seats](https://virtualtabletop.io/tutorial/types-seat) (Basic variant)|
| overlap   | true                | If set to false, this widget will override the _stackOffsetX/Y_ of a _holder_ so that it will be completely visible. | |
| owner     | null                | If this is not null, it is the name of a player (see player list overlay) or an array of player names. This widget will only be visible for the specified player(s). See _childrenPerOwner_ of _holder_.<br />This makes the hand only show your own cards. |
| parent    | null                | This is null if the widget is directly on the main room surface. Otherwise it is the _id_ of another widget. |[X, Y, and Parent](https://virtualtabletop.io/tutorial/fundamental-widget-properties) |
| rotation  | 0                   | Rotation of the widget in degrees (any value should work - even below -360 or above 360) around the center (can be changed using "transform-origin" in the _css_ property).<br />It is worth noting that children "inherit" this because they become part of their parent. So if you create a holder with a 15° rotation, any cards put into it will be rotated 15° (plus their own rotation value). |[Rotation](https://virtualtabletop.io/tutorial/fundamental-widget-properties)|
| scale     | 1                   | Scale factor of the widget.<br />The same inheritance as for _rotation_ applies. So if you scale the hand by 2, all cards in it will be displayed at twice their normal size.<br />As with _rotation_ the origin is the center of the widget and can be changed using "transform-origin" in the _css_ property). Scale can also be expressed in terms of x/y like `"scale": "-1,1"`. That would flip the widget on its horizontal axis and "1,-1" would flip it on the vertical axis. |[Width, Height, and Scale](https://virtualtabletop.io/tutorial/fundamental-widget-properties) |
| type      |                     | This is a special value that determines what class the widget instantiates. See below for further properties of the different types. Valid values are: "button", "canvas", "card", "deck", "dice", "holder", "label", "line", "pile", "scoreboard", "seat", "spinner", and "timer" (no capital letters allowed). If no value (or any other value) is given, it will become a _BasicWidget_. |
| typeClasses | "widget"          | Further CSS classes that will be added to the widget. These are the internal ones: "widget" and the ones specific to the widget type.<br />Not intended to be changed. |
| width, height | 100             | The width and height of the widget in pixels. |[Width, Height, and Scale](https://virtualtabletop.io/tutorial/fundamental-widget-properties) |
| x, y      | 0                   | The left and top offsets in pixels relative to the parent widget. |[X, Y, and Parent](https://virtualtabletop.io/tutorial/fundamental-widget-properties) |
| z         | 0                   | The Z coordinate. Widgets with higher Z coordinate are on top of others.<br />The property _layer_ divides the Z coordinates into different layers.<br />The Z coordinate only affects children of the same parent. See _inheritChildZ_. |[Layer and Z](https://virtualtabletop.io/tutorial/fundamental-widget-properties) |

Examples of valid `inheritFrom` syntax:
```
{
  "inheritFrom": "seat"
}
```
```
{
  "inheritFrom": {
    "seat": "*"
  }
}
```
```
{
  "inheritFrom": {
    "seat": [
      "width",
      "height"
     ]
  }
}
```
```
{
  "inheritFrom": {
    "seat": [
      "!width",
      "!height"
    ]
  }
}
```
```
{
  "inheritFrom": {
    "seat": "width"
  }
}
```
```
{
  "inheritFrom": {
    "seat": "!width"
  }
}
```

## Position expressions and conditions

The _dragLimit_ property and every entry of the _grid_ property describe an area. The four sides (_minX_, _maxX_, _minY_, _maxY_) can be written as expressions instead of plain numbers, and a _condition_ - one inequality, or an array of inequalities that all have to hold - describes an area of any shape at all:

```
"dragLimit": { "alignX": 0.5, "alignY": 0.5, "condition": "(x - 800)^2 + (y - 500)^2 < 500^2" }

"grid": [
  { "x": 60,  "y": 60,  "condition": "y > x - 290"  },
  { "x": 180, "y": 180, "condition": "y <= x - 290" }
]
```

These expressions are ordinary math, for example:

* `+ - * / % ^`, brackets, the comparisons `< <= > >= == === != !==`, and the logical operators `&& || !`
* the functions and constants `var` uses: `abs acos asin atan` etc.
* `x` and `y` - the position being tested, in the coordinates of the parent
* a number in front of a name or a bracket multiplies: `2x`, `2x^2`, `3(x+1)`, `2PI`

Two things are deliberately refused. First, comparisons cannot be chained (write `x > 0 && x < 500`, not `0 < x < 500`, which would be true everywhere). Second implicit multiplication is only ever a number in front of a name or a bracket (`2 3x` is an error rather than `6x`).

# BasicWidget

This is a somewhat generic widget. It can be used to add an image but it also has some additional features making it useful for other purposes. For example, basic widgets are a good way to place text (that does not need to be edited during the game) on the board.

| Property  | Default value       | Description           | Tutorial |
| --------  | ------------------- | --------------------- | -------- |
| activeFace | 0                  | The _faces_ array index of the face that is currently active. This is what changes when you click the widget. |
| classes   | ""                  | The same global default. Supported classes the default game pieces are: "classicPiece", "checkersPiece" and "pinPiece". |
| color     | "black"             | The color can be any value supported by CSS. It is exposed as the CSS variable `--color` and is used by the game piece classes. |
| faceCycle  | "ordered"          | Can be "ordered" or "random". The "ordered" faceCycle allows to iteratively cycle through the faces |
| faces     | [ {} ]              | When clicking a widget, it cycles through its faces (you can prevent this by setting the property "clickable" to "false"). This property is an array of objects that each contain widget properties. This way you can override any property of the widget. Example: `[{ "classes": "checkersPiece" }, { "classes": "checkersPiece crowned" }]`<br />Make sure that when you use a property in one face definition, you set that same property in all the other face definitions as well. For example if you override the property _image_ in face 0, but not in face 1, it won't be removed when switching to face 1.<br />An example for this is the default checkers piece that adds the class "crowned" to its _classes_ on click. |
| html     |   null    |  Allows use of most html and inline css. If both `html` and `text` properties are not null, `html` overrides the `text` property. Can also use `"${PROPERTY <property name>}"` anywhere in the `html` property, but the specified property must be on the same widget and not on another widget.  |[HTML](https://virtualtabletop.io/tutorial/properties-html) |
| icon     |   null    |  Adds an icon or emoji from a curated list (or custom image uploaded by the user) to the widget. The value can be just text that is automatically inserted by the JSON Editor. Or using advanced settings, the icon can be an object with the following key value pairs (with the default value following in parenthesis): name (the name of the icon), scale (1), offsetX (0), offsetY (0), rotation (0), flip (""), opacity (null), color (""), strokeColor (""), strokeWidth (0), hoverColor (""), hoverStrokeColor (""), hoverStrokeWidth (null), hoverOpacity (null). For `flip`, valid values are "horizontal", "vertical", or "both". "Both" is the same as rotation 180.  | [icon](https://virtualtabletop.io/tutorial/properties-icon) |
| image     |   ""    |  Adds an image to the widget, for example '"image": "/assets/-1499118311_13369"'.   |
| layer     | 1                   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Puts the widget above cards (assuming this will be used mostly for tokens / game pieces).<br />If you add a board using the "Upload board" button on the "Add widget" overlay, the generated widget will have its layer set to -4. |
| svgReplaces     | {}         | Use to change the color of SVG images. You must know the color(s) used in the SVG image.  For example, most VirtualTabletop assets use `currentColor` so the color can be changed by `"svgReplaces": {"currentColor": "myColor"}` and then by setting the property `myColor` to the desired color.  Can be used to change multiple colors in the image.  For example, `"svgReplaces": {"topColor": "newTop", "leftColor": "newLeft"}` will replace the colors `topColor` and `leftColor` in the SVG image with the colors that are in the properties `newTop` and `newLeft`.   | [svgReplaces](https://virtualtabletop.io/tutorial/properties-svgreplaces)|
| text      | ""                  | Text that will be displayed on the widget. Use _css_ to change size and other properties. If using text in connection with an icon, use the _css_ class `.symbolText` |

# Button

This widget is intended to reflect actions that a player might take during a game. For example, a button labeled _Deal_ might deal a card to one or more players. While actions can be associated with any widget, they are more naturally associated with _buttons_.

[Click to see tutorial on Button Appearance](https://virtualtabletop.io/tutorial/appearance-buttons)

[Click to see tutorial on button operation/routines](https://virtualtabletop.io/tutorial/operations-routines)
  
| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| backgroundColor |  null  |  Changes the background color of the button.  Has the same affect as changing the CSS property to something like `"css":"background: ..."` or `"css":"--wcMain: ..."`.  |
| backgroundColorOH |  null  | Changes the background color of the button when the mouse hovers over it.  Has the same affect as changing the CSS property to `"css":"--wcMainOH: ..."`.  The onhover property is disabled if the CSS `background` property is used instead of `--wcMain`. |
| borderColor |  null  | Changes the border color of the button.  Has the same affect as changing the CSS property to something like `"css":"border-color: ..."` or `"css":"--wcBorder: ..."`.   |
| borderColorOH |  null  | Changes the border color of the button when the mouse hovers over it.  Has the same affect as changing the CSS property to `"css":"--wcBorderOH: ..."`.  The onhover property is disabled if the CSS `border-color` property is used instead of `--wcBorder`.   |
| borderRadius | 800 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. ||
| classes   | ""                  | The same global default. But buttons support a "transparent" class here that removes the default white background. |
| clickRoutine | []               | This is what happens when you click the button. See [[Functions]] and [[Dynamic Expressions]]. |
| color |  null  | Has no effect on buttons.   |
| icon     |   null    |   Same property as in [the BasicWidget](#basicwidget). |
| image |  null  | Adds an image to the button, for example '"image": "/assets/-1499118311_13369"'.   |
| layer     | -1                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Puts the button below cards/tokens. |
| movable   | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| svgReplaces | {}   | Works the same as it does for basic widgets.   |
| text      | ""                  | The text displayed on the button. |
| textColor |  null  | Changes the text color of the button.  Has the same affect as changing the CSS property to something like `"css":"color: ..."` or `"css":"--wcFont: ..."`.   |
| textColorOH |  null  | Changes the text color of the button when the mouse hovers over it.  Has the same affect as changing the CSS property to `"css":"--wcFontOH: ..."`.  The onhover property is disabled if the CSS `color` property is used instead of `--wcBorder`.    |
| typeClasses | "widget button"   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives a button its default appearance. Removing the class "button" MIGHT also break its functionality so just don't touch this property. Consider using "transparent" in _classes_ or set custom appearance with the _css_ property. |
| width, height | 80              | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|

# Canvas

A canvas is a surface upon which players may do free-form drawing. The resolution of the canvas is 100x100 pixels which gets scaled to the size of the widget. It supports 64 colors that can be defined in the property _colorMap_ (only the first 6 are currently defined by default). When drawing it uses the color at index _activeColor_.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-canvas)
  
| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| activeColor | 1                 | The default color is VirtualTableTop blue (#1F5CA6).  Can be changed with the CANVAS function using modes "set", "inc", or "dec".  |
| artist | null                 | Indicates the `playerName` of the player or players that can use the canvas.  It can accept a single `playerName` (`e.g. "artist": "guest1234"`) or an array of `playerName` (`e.g. "artist": ["guest1234", "guest2222"]`).  The default value `null` allows anyone to use the canvas. To change `playerName` dynamically, use SET.|
| c00 - c99 | null                 | Canvas encodes pixels and colors into properties labeled c00 to c99. These change dynamically as the canvas is used. Can be set with the CANVAS function using mode "setPixel". All values are erased using CANVAS mode "reset".   |
| colorMap | [ ] |  A button cycles through the default color palette in the following order: #1F5CA6, #000000, #FF0000, #008000, #FFFF00, #FFA500, #FFC0CB, #800080, #A52A2A,#F0F0F0. The array values may be also be custom modified as desired. To make the drawing surface transparent, add 'transparent' as the first item in the `colorMap` array. Can be changed with the CANVAS function using mode "change". |
| clickable | true                | This is the default.  Setting it to `false` prevents changes to the canvas drawing, but does not prevent using the Reset or color change buttons.|
| lineWidth | 1             | This is the default.  Must be a positive number. The larger the number, the larger the size of the brush. Also related to resolution as `lineWidth` of 1 on a `resolution` 100 canvas will be larger than on a canvas with `resolution` 500. To change `lineWidth` dynamically, use SET.|
| resolution | 100                 | Controls size of pixels displayed on the canvas. The larger the number, the finer the detail.   |
| typeClasses | "widget canvas"   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives a canvas its default appearance. You should not alter this property or the canvas widget might break. |
| width, height | 400, 400         | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Although the default values are 400x400, the composed widget that is added through the Add Widget button is 800x800.|

# Card

See [[Cards and Decks]] for more information.

[Click to see tutorial about decks](https://virtualtabletop.io/tutorial/types-deck)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| activeFace | 0                  | The index of the currently visible card face. This is what changes when you click the card (or flip the card using a button). The faces are defined in the _deck_. |
| deck      | null                | This is the _id_ of a _deck_.<br />Leaving this null will probably break or at least make the card REALLY useless.<br />If you want to create a card without a deck, consider using a _BasicWidget_. |
| faceCycle  | "ordered"          | Can be "ordered" or "random". The "ordered" faceCycle allows to iteratively cycle through the faces |
| height    | 160                 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Typically, this is set using deck's _cardDefaults_. |
| onPileCreation| {}                  | Should usually be placed in the `cardDefaults` section of a deck. When cards from that deck form a new pile, the set of properties in `onPileCreation` will be applied to the pile in order to customize the pile handle.  Only cards with the same value for `onPileCreation` will be able to form piles. This is a simple example: "onPileCreation": { "handleCSS": "background:green;color:white; border-radius:5px"}. This is a more complicated example:   "onPileCreation": { "handleCSS": "background:green;color:white; border-radius:5px", "text": "pile", "font-size":"20", "handleOffset": 50, "handlePosition": "bottom left", "handleSize": 60, "rotation":90}. |
| typeClasses | "widget card"     | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives the card its default appearance. Without the class "card" the objects defined in the _deck_ will not display properly. Use _classes_ or _css_ to customize its appearance. |
| width     | 103                 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Typically, this is set using deck's _cardDefaults_. |

# Deck

See [[Cards and Decks]] for more detailed information regarding these properties.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-deck)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| cardDefaults | {}               | An object of any properties that will be "added" to all the cards belonging to this deck. See _cards_. Example: { "width": 70, "height": 70 } |
| cardTypes | {}                  | The definition of all different card types. Here is an example: `{ "1J": {"image": "/i/cards-default/1J.svg"}, "2J": {"image": "/i/cards-default/2J.svg"}, ... }`. |
| clickable | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| faceTemplates | []              | The definition of how the different faces of the cards look like. Here is an example from the Rotation tutorial: `[ {"border": false,"radius": 8,"objects": [{"type": "image", "x": 0, "y": 0, "width": 103, "height": 160, "valueType": "static", "value": "/i/cards-default/2B.svg"}] }, {"border": false,"radius": 8,"objects": [{"type": "image", "x": 0, "y": 0, "width": 103, "height": 160, "valueType": "dynamic", "value": "image"  }] } ]`.|
| typeClasses | "widget deck"     | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives the deck its default appearance and hides it in play mode. |
| width, height | 86              | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Please note that this has nothing to do with the cards and only affects the edit mode representation of the deck. |

# Dice

Dice consist of 1 to n faces. When clicked, a random face is chosen and displayed and a short animation activates to indicate that a dice roll has taken place. Dice faces can be pips, alphanumeric text, images, or any combination of those. Several standard dice types that have analogs in the physical world can also have a 3D appearance.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-dice)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| activeFace  | 0      | The index of the currently visible dice face. This is what changes when you click the dice (or activate the dice using a `routine`). The faces are defined in the _faces_.  |
| borderColor | null | The border color to use. If not set, pipColor is used. It is exposed as css variable  `--borderColor` and used in building the css variable `--faceBorder`. Set `--faceBorder` in a css property if further customization of the border is desired.  Works as a property on the dice for all faces or as an individual parameter on specific faces. |
| borderRadius  | 16%   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.  Ignored for 3D dice except d2 and d6. |
| classes  | "shaking"  | Same property as in the [the global properties](#global-properties-for-every-widget) but with a different default value. "shaking" triggers a shaking animation when 2D dice are rolled. "shaking" has no effect on 3D dice. 2D dice can also be shaped with shape classes: "triangle", "pentagon". |
| clickable  | true   |Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.  |
| color  | "white"   | This is the color of the die face. The color can be any value supported by CSS.  It is exposed as the CSS variable `--backgroundColor`.  Works as a property on the dice for all faces or as an individual parameter on specific faces.|
| layer  | 1    |Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.  This puts dice on the same layer as basic widgets.  |
| movable  | false   |  Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.  |
| faces  | [1,2,3,4,5,6]  | Sets the number of faces and what displays on each face. To display text, use something like ["A","B","C"]. To display images, use something like ["/assets/-842670760_893","/assets/1040634397_2463"]. Array items can also be objects that set widget properties similar to faces on [[Basic Widget|Widgets#basicwidget]]. |
| faceCSS | null  | When used as a property on the dice, sets css parameters for all faces. Can also be used on individual face(s) when using the object form of faces in which case it sets css parameters only for that face. |
| icon     |   null    |  Same property as in [the BasicWidget](#basicwidget). |
| image | null |The url to an image to display on dice faces. Typically set via an object in _faces_. If set in the widget, it will be applied as a background image for any face that does not specify an image. If set via an object in _faces_, _value_ will not be used to create text on the face (use _text_ or _pips_ if both the image and text should appear).|
| imageScale | 0.8 |  When using images on a die, this property provides a convenient way to adjust the image size. Decrease this value to make the image smaller if undesired clipping occurs, increase this value to make the image larger (clipping image edges). Works as a property on the dice for all faces or as an individual parameter on specific faces.|
| pips | null | If set to an integer from 1 to 9, the dice face will display a pip symbol for the number (regardless of other properties). Returned for _value_ if neither _text_ nor _value_ are set. Typically set via an object in _faces_.|
| pipColor  | null  (but displays as either black or white)  | This is the color of the pips (or text) on the dice as well as the border (unless _borderColor_ is set).  It is exposed as the CSS variable `--pipColor`. If not set, it defaults to black or white to contrast with _color_. Works as a property on the dice for all faces or as an individual parameter on specific faces. |
| pipSymbols  | null   | This property controls how _value_ is displayed if it is a whole number 1-9. When _true_, pip symbols will be used. When _false_ numerals will be used. For 2D dice and "d6" the default is equivalent to _true_, otherwise the default is equivalent to _false_. Does not apply to faces created from an object. |
| rollCount  | 0  | Used in the randomization and animation process. Increments by 1 each time the dice is rolled.  Changing this will trigger an animation but will return to the same face. |
| rollTime | 800  |  The length of time the dice animation displays, in milliseconds. Applies to both 3D roll animation and 2D shaking animation |
| shape3d  | false  | When _false_, will display a dice with a 2-dimensional appearance. When _true_, will display a dice with a 3-dimensional appearance. Shapes with 2, 4, 6, 8, 10, 12, and 20 sides are available. The shape with the fewest excess sides is chosen. For example, with 5 faces in _faces_ and this property set to true, a 6-sided dice will display with one side missing (the missing side will never come up in a roll). When clicked, the dice is "rolled" in 3-dimensions.<br><br>Setting this property to a number that matches the number of sides on an available shape will force that shape to be used regardless of the number of faces defined by _faces_. If more faces are defined then the shape has sides, some faces will share a side. Each face in _faces_ will still have equal probability of being rolled and the correct face will be displayed.<br><br>Specific shape options can also be selected by name. The shapes are "d2", "d4", "d6", "d8", "d12", and "d20". The "d2" shape is 2-sided but has some thickness and spins around the horizontal axis when rolled. The color of the "d2-flip" edge is exposed as css variable `--edgeColor` and defaults to `--borderColor`. |
| swapTime | 500  |  The length of time of the transition between face changes, in milliseconds. Effective only for 3D dice. Should not be greater than rollTime. |
| text | null | The text to display on the dice face (ignored if pips is defined). Use empty string `""` if image without text is desired. Returned for _value_ if _value_ is not set. Typically set via an object in _faces_. | 
| typeClasses  | "widget dice"   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives the dice its appearance and should not be changed. |
| value  | null | The value associated with a face. This property is not visible in the JSON Editor. Will be displayed on the face if neither _pips_ nor _text_ is set. Can be read by `routines` to take actions based on what dice face is visible after a roll. If set by a routine, the _activeFace_ will be changed to the first face matching the value (if one exists, this check includes values returned from _pips_ and _text_ in a face object). This is the default property set if the item from _faces_ is not an object. |
| width, height  | 50   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.  |

# Holder

Holders are marked areas on a board you can put cards (or other widgets if you override _dropTarget_) into. If multiple cards are inside a holder (or piled anywhere on the board), by default they form a _pile_ with the number of cards attached to it as a drag handle.

[Click to see tutorial for holder appearance](https://virtualtabletop.io/tutorial/appearance-holders)

[Click to see tutorial for holder operations in general](https://virtualtabletop.io/tutorial/types-holder)

[Click to see tutorial for holders used as "hands"](https://virtualtabletop.io/tutorial/types-holder-hand)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| alignChildren | true            | If set to false, a new child will not be aligned to the holder. This allows an area where the player can put widgets wherever they want. |
| borderRadius | 8 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. ||
| childrenPerOwner | false        | If set to true, a new child will have its owner set to the player that drags the child into the holder. It will also remove the owner when the card is dragged out of the holder. This defaults to true if adding a new hand. |
| dropLimit | -1 (no limit) | The holder will not act as a valid drop target if adding the widgets would exceed the limit. If using `MOVE` or `SET` parent, this has no effect. |
| dropOffsetX, dropOffsetY | 4    | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| dropTarget | { "type": "card" } | This defines what widgets can be put into a holder and what widgets are affected by button operations using the holder. It can check any property of the potential child.<br/>The default is that any _card_ works. It can also accept an array of objects, and if the widget matches all criteria in any object, then it will be able to be dropped into the holder. <br/>For example, `[{"deck": "deck1", "cardType": "thisCardType"}, {"deck": "deck2", "cardType": "thatCardType"}]` would allow dropping of cards of type `thisCardtype` from `deck1` and cards of type `thatCardType` from `deck2`, but no others. Note that `"dropTarget": { }` and `"dropTarget": [{ }]`  will not filter the dropTargets, thus will accept any widget, while `"dropTarget": []` will not match any widgets.|
| dropShadow | false | If true, when a widget that matches the _dropTarget_ is dragged over the holder, a gray shadow will appear where the widget will be when dropped. The shadow is a cloned widget with a property `dropShadowOwner`. When a shadow is created, the value will be the `playerName`.  The clone will activate `enterRoutine` and `leaveRoutine`, so you may need to counteract that by using `IF` statements filtering out the clone looking for non-null values. The css of the shadow can be modified using `.dragging-shadow`. |
| height    | 168                 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. It's the default _card_ _height_ plus two times _dropOffsetY_. |
| hidePlayerCursors    | false (but true if the holder is a "hand")  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value for "hands." |
| icon     |   null    |   Same property as in [the BasicWidget](#basicwidget). |
| image     |   ""    |   Same property as in [the BasicWidget](#basicwidget). |
| layer     | -3    | Same property as in the global properties but with a different default value. Above boards but below everything else.|
| movable   | false  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| onEnter   | {}       | A set of properties that is applied to new children when they enter this holder.<br />For example setting the _activeFace_ to 1 so cards flip to their front face when putting them into the hand. To perform some type of automation when a widget enters the holder, use [enterRoutine](Functions#predefined-routines).|
| onLeave   | {}        | See _onEnter_. Only applied when the child leaves the holder. To perform some type of automation when a widget enters the holder, use [leaveRoutine](Functions#predefined-routines).|
| preventPiles | false | If set to true, cards in this holder will not form a pile, so they won't have a handle to move all of them at once. (Note however that if a pile was already present and then this property is changed to _true_ programmatically, the pile will remain.)|
| showInactiveFaceToSeat |null  |  When set to a seat `id` (or array of `id`s), the holder will display the inactive face of cards it holds to the specified seats. This only works with cards, not basic widgets, and will produce strange results if the cards have more than 2 faces. This does not work as described for holders with `childrenPerOwner` set to true since the holder will display its children only to their owners and will not show them at all to other players. | 
| stackOffsetX, stackOffsetY | 0  | If _alignChildren_ is true, the first child will get _dropOffsetX_ as its _x_; the second child will get _dropOffsetX_+_stackOffsetX_ as its _x_ and so forth. So this is the offset between children (cards) for example in the _hand_. See _overlap_ for an exception. |
| text     |   ""    |   Same property as in [the BasicWidget](#basicwidget). |
| typeClasses | "widget holder"   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives the holder its default appearance. No guarantees if you change this. |
| width     | 111     | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. It's the default _card_ _width_ plus two times _dropOffsetX_. |

# Label

A label provides the ability to place arbitrary text on the game board. The text is not editable by default, but can be made editable to allow game players to alter the text.

[Click to see tutorial](https://virtualtabletop.io/tutorial/functions-label)
  
| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| clickable | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| editable  | false               | If this is set to true, players can edit the _text_ while playing. A label that is editable cannot be moved by dragging in the text area, but dragging the border does work.|
| height    | 20                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| layer     | -2                  | Same property as in the global properties but with a different default value. Above boards and holders but below everything else. |
| movable   | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| placeholderText| ""             | Specifies placeholder text to display in the label.|
| spellCheck | false              | If true and if _editable_ is also true, the browser's built-in spell check will be applied when typing in the label.|
| tabIndex  | null                | If set to a value and if _editable_ is also true, then pressing tab will cause the focus to move between the labels in order of their index value.
| text      | ""                  | The text displayed on the label. |
| twoRowBottomAlign | false       | This is a pretty hack way to make the label resemble playingcards.io holder labels. If the text does not span two rows, a padding-top value is applied to make it bottom aligned. The problem is that labels are always a \<textarea\>. That will probably change. |
| typeClasses | "widget label"    | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Without "label" it will be weird. Because _editable_. |

# Line

A line draws a straight or curved path between two points and can carry an ordered list of "stops" - other widgets that ride along the path - as well as connect to other lines or widgets. This makes it useful for building connected routes/networks. Like a holder, a line can also be a drop target that widgets become children of. It is safest not to make lines with scale or rotation or connect or parent them to widgets that do.

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| autoSpaceStops | true            | If true, the stops in the _stops_ list are distributed evenly along the path: the gaps between their edges are equal, measured as distance along the path, so equally sized stops end up equally far apart however the line curves between them. A single stop is placed in the middle of the path (on a closed shape it keeps the position it has). |
| connectEnd | null                | Glues the line's end point onto another line or widget: `{ "line": <id>, "position": 0..1, "offset": 0 }`. Line targets attach along their path at `position`; other widgets attach along a horizontal path through their midpoint. Cycles between mutually connected lines are guarded against. |
| connectStart | null              | Same as _connectEnd_, but for the line's start point. |
| controlEnd | null                | The Bezier control point for the end of the line, relative to the widget position. If either this or _controlStart_ is set, the line becomes a cubic curve instead of a straight line. |
| controlStart | null              | The Bezier control point for the start of the line, relative to the widget position. See _controlEnd_. |
| dropLimit | -1 (no limit) | Same property as in [the global properties](#global-properties-for-every-widget), but on a line it counts the _stops_ the line carries rather than its children. Once the limit is reached, a widget dropped onto the path is refused and stays where it was dropped; a widget that already is a stop can always be dropped back onto the path. As everywhere else, this only applies to manual drags - a routine reparenting a widget into a line still makes it a stop. |
| dropTarget | []                  | Same global property as in [holder](#holder), but a line's default is an empty list, so a line accepts no widgets until it is given a _dropTarget_ (e.g. `{ }`). A widget dropped near the path becomes a child of the line and is added to _stops_ at the position where it landed. |
| lineColor | "#1f5ca6"            | The color of the line (and, for the "ellipse" _lineShape_, its outline). |
| lineDash  | null                | If set, the line is drawn dashed. Uses the same value format as the SVG `stroke-dasharray` attribute, e.g. `"8 4"`. |
| lineEnd   | { x: 400, y: 30 }   | The end point of the line, relative to the widget position. For the "ellipse" _lineShape_, this and _lineStart_ are opposite corners of the ellipse's bounding box. |
| lineShape | "line"              | Either "line" (a straight or curved path between _lineStart_ and _lineEnd_) or "ellipse" (a closed circle/oval inscribed in the box formed by _lineStart_ and _lineEnd_). |
| lineStart | { x: 0, y: 30 }     | The start point of the line, relative to the widget position. See _lineEnd_. |
| lineWidth | 5                   | The thickness of the line, in pixels. |
| onEnter   | {}                  | Same as the _onEnter_ property of a [holder](#holder): a set of properties applied to a widget when it becomes a stop on this line. |
| onLeave   | {}                  | Same as the _onLeave_ property of a [holder](#holder): a set of properties applied to a widget when it stops being a stop on this line. |
| rotateStops | true              | If true, every stop is rotated to follow the direction of the line at its position, whatever its shape - a square, round or portrait stop is turned just like a landscape one. If false, each stop keeps the rotation it has. |
| rotationOffset | 0                | An angle in degrees added to the direction of the line for every automatically rotated stop (see _rotateStops_), for stops whose artwork does not point along their own width. |
| stops     | []                  | The ordered list of widgets riding on this line: `[ { "widget": <id>, "position": 0..1 }, ... ]`. A stop does not have to be a child of the line. Each stop keeps its own position so it stays put as the line curves, moves, expands or contracts. |
| typeClasses | "widget line"     | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives the line its default appearance. |
| width, height | 400, 60         | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. The widget box is automatically resized to wrap the path as its points are edited. To resize a line, move the control points in edit mode and do not change width or height|

In edit mode, selecting a line shows a dedicated properties panel with shape presets, color/width pickers, a **Turn stops to follow the line** toggle with a **Rotation offset** next to it, a **Distribute evenly** toggle, a reorderable list of stops (with an "Add stop" menu), and controls to connect the start/end point to another line or widget. When a line is selected, the end points and control points show draggable handles.

# Pile

Piles are multiple cards with a handle to move, shuffle or flip all of them.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-pile)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| alignChildren | true            | This is a _holder_ property but if this is false, the pile would not properly stack its children/cards. |
| dropLimit | -1 (no limit) | Same property as in [the global properties](#global-properties-for-every-widget): the most cards the pile takes when a player drags cards onto it. Cards dragged onto a full pile do not join it and stay where they were dropped, which also applies when two piles would merge. Since a pile is created on the fly, set this in `onPileCreation` (see [Card](#card)) so new piles of that deck get the limit. Routines, "Split the pile" and the JSON editor still merge without regard for it. |
| showLimit | false | If true, the handle reads "2/3" instead of "2" and the overlay says "2 of 3 cards", so the pile's `dropLimit` can be read before a drop is refused. Has no effect without a `dropLimit` or when `text` overrides the handle. |
| handleCSS | " "                 | Custom css for the pile's handle.  See `onPileCreation` in [Card](#card) for more information. |
| handleOffset | 15                 | Shifts handle this many pixels away from the pile. |
| handlePosition | "top right"        | The position of the handle on the pile.  Options include "top"/"middle"/"bottom" vertically and "left"/"center"/"right" horizontally. Can also be set to "static" to prevent handle from changing positions at room border. When set to "static" the handle is fixed in the upper left corner.|
| handleSize | auto                 | Pixel size of the handle (both width and height). When left as the default of "auto", it will use 40 but switch to 20 when the pile is less than 50px in any dimension. |
| inheritChildZ | true            | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. For the player the pile is just a "virtual" object so it should inherit the Z value of its children. |
| layer     | -2                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Above boards and holders but below everything else. |
| movable   | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| pileSnapRange | 10            | The distance at which cards will form new piles or join existing piles. This is measured in pixels from the upper-left corner of the widget being dragged to the upper-left corner of the card or pile which it will join. If either x or y is less than this distance, the card being dragged will join the pile when dropped. Set this value in `onPileCreation` (see [Card](#card) for more information).
| text | null                 | When left as default, the pile handle displays a count of the cards in the pile.  This property can be set to override the count with other text. |
| typeClasses | "widget pile"     | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Without "pile" the handle probably totally breaks. |
| width, height | 1               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This is set to its first child when it is created on the fly. |
| x, y      | 4                   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. It's 4 because the _dropOffsetX/Y_ on _holders_ is 4 by default. |

# Scoreboard

Scoreboard widgets work in connection with [Seats](#seat) to display information in table form.  A typical use case would be displaying a score tally.  There can be one or more scoreboard widgets in a room.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-scoreboard)

| Property  | Default value       | Description           | 
| --------  | ------------------- | --------------------- | 
| autosizeColumns| true| When true (default), the various column sizes will all be equalized so that the entire table fits in the width of the widget (the widget may still scroll vertically). Note that this may result in crowding if there are too many players, in which case the game designer should adjust the widget width. When false, the column sizes will be whatever the default rendering assigns them.
| currentRound| null| If set to a number, the corresponding round in the table will be highlighted in a different color (default `#fdf5e6`, governed by `.scoreboard .currentRound`). If the value is not a number, or there is no round corresponding to its value, it is ignored.
| editPaneTitle| 'Set score'| Sets the title of the edit pane (the overlay described under _Entering scores_ below).
| firstColWidth| 50| Sets the width, in pixels, of the first column.
| playersInColumns| true| When true, player scores are displayed in columns with the player name in the top header row. When false, player scores are displayed in rows with the player names in the far left column.
| roundLabel| 'Round'| The text for the column or row of round names.
| rounds| null| When null, the rounds are filled out with consecutive whole numbers starting with 1. Otherwise, this should be an array containing the names of the various scoring rounds. If there are fewer rounds in this array than there are scoring rounds, subsequent round names will be blank.
| scoreEntry| 'auto'| Says which control a click on a score cell opens. `auto` lets the device decide (a touch device gets the keypad, a keyboard gets typing in the cell) and lets each player overrule it; `type` makes the cell an input; `keypad` opens a keypad beside the table; `pane` opens a pop-up edit pane. It has no effect on a board that is not clickable, on one with its own `clickRoutine`, or on one whose `seats` defines teams. See _Entering scores_ below.
| scoreProperty| 'score'| Says which field in the associated `seat`s will be displayed in the scoreboard. Each seat with an active player should have an array or scalar property with this name. If it is an array, the elements of the array will be used for scoring the various rounds. Otherwise, if it is just a number, that value will be used for the total and no round-by-round scoring will be done for that player. Strings are converted to numbers if possible (for example, "7" is converted to 7). Non-numbers displayed as-is but are treated as 0 for purposes of computing totals.
| seats| null| This is used to specify seats, or alternatively to define teams, that will be displayed in the scoreboard. When null, all seats are included. See below for a more detailed discussion. See also `showAllSeats`.
| showAllRounds| false| When false, only the first _n_ round names are displayed in the scoreboard, where _n_ is the length of the largest score array for the scoreboard. When true, all round names from the `round` array will be shown, even if there is no score in those rounds.
| showAllSeats| false| When false, only seats with players in them are displayed in the scoreboard.  When true, all seats specified by the `seats` property will be included in the scoreboard, even if nobody is sitting there.
| showPlayerColors| true| When true, the row or column header containing each player's name will have that player's background color. Otherwise, all player name background colors will be gray.|
| showTotals| true| When true, a row (or column) will be added to the display in the scoreboard that will contain the sum of the scores for each seat or team. Note that non-numbers in the scores will be treated as zero.
| sortAscending| true| When true, the sorting specified by `sortField` will be ascending. When false, the sorting specified by `sortField` will be descending.
| sortField| 'index'| By default, sorting in the scoreboard is by the `index` property of the seat. This can be changed to be any property of a seat. It can also be set to `total`, which will sort by the scoreboard's calculated total row.
| _totals | (read-only)| This property is an array of scores; the _i_ th element of the array is the score for the player whose seat index is _i_. (Note that indices start at 1 in both cases; the zeroth element of the property array is null). Players not included in the scoreboard display have the corresponding elements of the array set to `null`. Non-numeric values are treated as 0. See below for more details.
| totalsLabel |'Totals'| This property is the text that displays on the totals row when _showTotals_ is true.
| verticalHeader |false| If set to true, the header text will be rotated 90 degrees so that it displays vertically.
| width, height| 300, 200 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|

To add basic scoreboard functionality to a room, add seats and a scoreboard using the Add Widget overlay. Then add a "score" property to each seat. The initial value of the score should be 0 if using totals only and [] or [0] if using rounds. Players can then click on the scoreboard to update their scores.  It is up to the game designer to keep the number of rounds in sync among the various seats if desired. Note in particular that if some seats in a scoreboard use rounds (i.e. their score property is an array) while others just use totals (i.e. their score property is just a number), the results ***are undefined***.

The `seats` parameter can have several forms. If it is of the form
```JSON
"seats": [ "Seat1", "Seat2", "Seat3" ]
```
where `"Seat?"` is a seat widget id, then these three seats will be included in the scoreboard display. (If `seats` is null, all seats in the room will be included). Alternatively, `"seats": "Seat1"` is shorthand for `"seats": [ "Seat1" ]`.

If instead `seats` is of the form
```JSON
"seats": {
  "team1": ["Seat1", "Seat4"],
  "team2": ["Seat2", "Seat3"]
}
```
then this defines two teams, named `team1` and `team2`. The scoreboard will display, in each round, the combined scores of the seats participating in that team. Note that the team scores will be displayed in the order in which they were specified in the parameter, and that `sortField` and `showPlayerColors` are ignored. Again, `"team1": "Seat1"` is shorthand for `"team1": ["Seat1"]`.

In all forms, the seats that are actually displayed are also modified by the `showAllSeats` parameter.

If `seats` specifies an array of seats (or is null), then the `_totals` property is an array as described above. If it specifies teams, then `_totals` is an array whose zeroth entry is null and whose subsequent entries are the total score for each team in turn, again in the same order as specified in the `seats` parameter. In all cases, if `showTotals` is false, `_totals` will be null.

## Entering scores

Clicking a score cell opens a control for **that** cell. The `scoreEntry` property says which control:

* **Type in the cell** (`type`): the cell becomes an input. `Enter` writes the score and moves on to the next player, `Tab` to the next round of the same player (`shift-Tab` back), and `Esc` leaves the cell as it was. The text is read as an expression, so `10+15+8-5` enters 28.
* **Keypad** (`keypad`): a keypad beside the table. It also takes what a physical keyboard types, so a device with both works either way and it also accepts basic math.
* **Edit pane** (`pane`): a pop-up overlay with drop-downs for the player and the round and a field for the value. It opens with the player, the round and the current value of the clicked cell already filled in. On a scoreboard that shows totals only, the round drop-down offers the totals row instead.
* **Automatic** (`auto`, the default): the keypad on a mobile device, typing in the cell otherwise. Only where the board says `auto` does the open control carry a small button that switches this browser to the other control; that choice is remembered in the browser, and it never overrules a board that named a control itself.

An entry left empty erases the cell, which goes back to the blank shown for a round nobody has scored. That holds for all three controls, including an empty *Value* in the edit pane.

On a board that scores are entered into (`auto`, `type` or `keypad`), the table shows the rounds that have been scored, and a **+ Round** button below it — labelled with `roundLabel`. The button is left out on a board that asks for the edit pane (its round drop-down already offers the next round), on one whose `rounds` are all shown already, on a totals-only board, on a board of teams, and on a board with no editable cells.

Every score cell carries `data-seat` (the seat's id) and `data-round` (1-based), a totals cell carries `data-total`, and a cell a score can be entered into also has the class `scoreCell`, so a game's own CSS can address them.

# Seat

Seats are a indicators of a player's position (seat) in the room. Seats take on the playerColor of the player in the seat and can be used to indicate whose turn it is by a glow effect.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-seat)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| borderRadius | 5 | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. ||
| color     | _playerColor_       | The color can be any value supported by CSS. It is exposed as the CSS variable `--color`, and controls the color of the border of an occupied seat widget. The property may be altered in code to change the displayed border color. |
| colorEmpty| #999999            | The color can be any value supported by CSS. It is exposed as the CSS variable `--color`, and controls the color of the border of an unoccupied seat widget. The property may be altered in code to change the displayed border color. |
| display   | 'playerName'        | The text to display when a seat is occupied. This can be an arbitrary string. Before display, all instances of 'playerName' will be replaced by _player_, and all instances of 'seatIndex' will be replaced by _index_. |
| displayEmpty   | 'click to sit' | The text to display in an empty seat. |
| hand      | 'hand'              | The widget _id_ of the players hand. (Note that the first hand added to a table will by default be given the id `hand`.) |
| hideTurn  | false               | If _false_, seat will glow when _turn_ is true. |
| hideWhenUnused   | false        | If _true_, this seat will be hidden to players already seated if it is empty. (PCIO compatibility) |
| index     | 1                   | The position of this seat at the table. Although it can be something other than a number, some features of VTT (including the `TURN` function and scoreboards) will not work correctly if it is not a number. When adding a seat through the Add Widget interface or the JSON Editor duplicate widget button, the index number is automatically set to the next higher number. If you copy and paste the seat, you will need to manually change the index.|
| layer     | -1                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Above boards, holders, labels, and piles; at the same level as buttons and timers. |
| movable   | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| player    | ''                  | When a seat is empty, this property will be ''. When someone sits down, the default value of this property will be the _playerName_. The property may be altered in code to change the displayed player name. |
| score     | null               | Used in connection with a scoreboard widget to indicate the score value for that seat. Can be scalar or an array. |
| skipTurn  | false               | Any seat(s) with this property set to true will be skipped during a `TURN` function. However, if the `turn` is set using `"turnCycle":"seat"`, then that overrides `"skipTurn":true` on a seat.|
| turn      | false               | Indicates whether it is this seat's turn (_true_) or not (_false_). |
| typeClasses | "widget seat"   | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. This gives the seat its default appearance. No guarantees if you change this. |
| width, height | 400, 150      | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. |

# Spinner

Spinners are round objects with an arrow that spins when clicked to indicate a random selection.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-spinner)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| angle     | 0                   | The angle of the arrow in degrees. It determines the _value_ but if you edit the widget directly, they can differ until someone spins the spinner again. Right is 0, Bottom is 90. |
| backgroundCSS | ""              | Custom CSS that will be added to the generated background SVG (the _options_). |
| borderRadius | "50%" | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Does not impact spinner appearance because the spinner face is a child element of the widget. ||
| lineColor | "#d2d2d2"                  | Changes the color of the lines that divides the options.  |
| movable   | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| options   | [1,2,3,4,5,6]       | The different values the spinner can output. The default is equivalent to a normal die. |
| spinnerCSS | ""                 | Custom CSS that will be added to the spinning arrow (the arrow itself is the background-image). |
| textColor | "#000000"                  | Changes the font color of the spinner's options.  |
| typeClasses | "widget spinner"  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Without "spinner" the spinner will die a horrible death. |
| value     | "🎲"                | The current value of the spinner that is displayed on top of it. Changed when clicking/spinning it. |
| valueCSS  | ""                  | Custom CSS that will be added to the overlay circle that shows the current value. |
| width, height | 110             | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Non-square spinners probably break in horrible ways. |

# Timer

Timers can be used to count up to (or down to) a prespecified value. Each time _precision_ milliseconds passes, the _milliseconds_ property of the timer is updated. This can be used in conjunction with a _changeRoutine_ to cause an action to happen on a regular basis.

[Click to see tutorial](https://virtualtabletop.io/tutorial/types-timer)

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| alert | false               | If set to true the timer color is set to red. When _end_ time is set and timer reaches the end time, this property changes to true automatically.|
| countdown | false               | If set to true the timer will countdown when activated. |
| end | null | Time, in milliseconds, used as a reference to activate the alert property. Can also be given as a `"minutes:seconds"` or `"minutes:seconds.fraction"` string (for example `"2:30"` or `"0:05.25"`), which is converted to milliseconds. |
| height    | 30                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| layer     | -1                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Above boards and holders but below everything else. |
| milliseconds | 0                  | Time displayed by the timer. This value is converted to minutes and seconds in the timer. |
| movable   | false               | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value.|
| paused | true | If set to false the timer will start running. |
| precision | 1000               | Time, in milliseconds, between each update of the property "milliseconds." Values below 100 (1/10 of a second) will be converted to 100 although the user entered value will still be displayed |
| start | 0 | Time, in milliseconds, used by click routines to reset the timer. Can also be given as a `"minutes:seconds"` or `"minutes:seconds.fraction"` string (for example `"2:30"` or `"0:05.25"`), which is converted to milliseconds. |
| typeClasses | "widget timer"    | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. Without "widget timer" the css for the timer will be the same as for a default widget. |
| width    | 74                  | Same property as in [the global properties](#global-properties-for-every-widget) but with a different default value. |

***

## Widget Colors

Each widget has a variety of preset colors, most of which can be changed through widget-specific properties or through CSS.  The following table is a listing of those colors in case you want to match or coordinate other widgets in your room with those default colors.  A few of them have names listed in parenthesis after the color value.  You can substitute directly for that color by using the format “var(--VTTblue)” in lieu of a hexadecimal value, where –VTTblue is one of the listed names.  The room background color is not in the table as it is not a widget, but the color is #f0f0f0 (--room Color).

| Widget Type  | Component       | Color Value            |
| --------  | ------------------- | --------------------- |
| Basic widget | Text  | #000000 |
| Game pieces* |Purple<br/>Blue<br/>Green<br/>Yellow<br/>Orange<br/>Red<br/>Black<br/>Grey<br/>White|#bc5bee<br/>#4c5fea<br/>#23ca5b<br/>#e0cb0b<br/>#e2a633<br/>#e84242<br/>#000000<br/>#4a4a4a<br/>#ffffff<br/>|
|Button|Background<br/>Background onhover<br/>Border<br/>Border onhover<br/>Text|#1f5ca6 (--VTTblue)<br/>#0d2f5e (--VTTblueDark)<br/>#0d2f5e (--VTTblueDark)<br/>#1f5ca6 (--VTTblue)<br/>#ffffff (--wcFont)<br/>|
|Canvas|Border<br/>Background<br/>Reset button background<br/>Reset button background onhover<br/>Color button background<br/>Reset and Color buttons border<br/>Reset and Color buttons onhover border|#1f5ca6 (--VTTblue)<br/>#f0f0f0 (--room Color)<br/>#1f5ca6 (--VTTblue)<br/>#0d2f5e (--VTTblueDark)<br/>Varies but starts as #1f5ca6 (--VTTblue)<br/>#555<br/>black<br/>|
|Holder|Background<br/>Border color (top and left)<br/>Border color (bottom and right)<br/>Border color onhover|white<br/>#d8d8d8<br/>#ccc<br/>#333<br/>|
|Label|Text |#6d6d6d|
|Pile handle|Background<br/>Text|#e4e4e4<br/>#6d6d6d<br/>|
|Scoreboard |Overall background for vacant areas<br/>Cell background<br/>Border<br/>Header/Footer Row/Column background<br/>Current row<br/>Cell borders<br/>Text|white<br/>#f8f8f8<br/>black<br/>#ddd<br/>#fdf5e6<br/>#ddd<br/>#333</br>|
|Seat|Background<br/>Text<br/>Border when vacant|#ffffff<br/>#222222<br/>#999999<br/>|
|Spinner|Solid center area<br/>Rotating swirling area<br/>Center text<br/>List of values text around edge<br/>Border<br/>Arrow<br/>Background|#1f5ca6 (--VTTblue)<br/>#1f5ca6 (--VTTblue) and #a9c6e8 (--VTTblueLight)<br/>#ffffff</br>black<br/>#d2d2d2<br/>#222222<br/>white<br/>|
|Timer|Buttons<br/>Numbers text when active<br/>Numbers text when paused<br/>Numbers text when alert|Same as button widget<br/>#525252<br/>#6d6d6d<br/>red<br/>|

*Notes: The pin piece has additional properties that give it a 3D effect. The color for the crown and inner ring of the checker is the same hexadecimal value with 51 added at the end for opacity. For example, purple would be #bc5bee51.
