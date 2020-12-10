The room is 1600x1000px. It is then scaled to completely cover the browser window (while keeping the aspect ratio). So all pixel values in the properties are in relation to those 1600x1000.

If you are familiar with the playingcards.io JSON format, you might be looking for _counters_ and _hands_. _Hands_ are just a _holder_ with a few properties preset. _Counters_ are just a preset with _labels_ and _buttons_.

# Global properties for every widget

Please note that some widget types override the global default value. See tables below.

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| id        | <generated>         | A unique identifier of a widget. Pretty much any string but avoid weird stuff. |
| type      |                     | This is a special value that determines what class the widget instantiates. See below for further properties of the different types. Valid values are: "button", "card", "deck", "holder", "label", "pile", and "spinner". If no value (or any other value) is given, it will become a _BasicWidget_. |
| x, y      | 0                   | The left and top offsets in pixels relative to the parent widget. |
| width, height | 100             | The width and height of the widget in pixels. |
| z         | 0                   | The Z coordinate. Widgets with higher Z coordinate are on top of others.<br />The property _layer_ devides the Z coordinates into different layers.<br />The Z coordinate only affects children of the same parent. See _inheritChildZ_. |
| layer     | 0                   | Widgets with layer 0 are always below widgets with layer 1 (if they have the same parent).<br />Technically, the real [CSS z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index) is calculated by (_layer_+10)*100000)+_z_. See _inheritChildZ_. |
| inheritChildZ | false           | See _z_ and _layer_. If this is set to true, the widget will inherit the largest layer+z combination of its children.<br />It was introduced to make it possible to have a button on top of a holder that disappears when cards are put into the holder.<br />As a child, the card just becomes part of the holder and will be rendered at the same Z coordinate. So without this property the button would be above the card. |
| rotation  | 0                   | Rotation of the widget in degrees.<br />It is worth noting that children "inherit" this because they become part of their parent. So if you create a holder with a 15° rotation, any cards put into it will be rotated 15° (plus their own rotation value). |
| scale     | 1                   | Scale factor of the widget.<br />The same inheritance as for _rotation_ applies. So if you scale the hand by 2, all cards in it will be displayed at twice their normal size. |
| classes   | ""                  | CSS classes that will be added to the widget. This is currently mainly used for _BasicWidget_s and for transparent _Holder_s. |
| typeClasses | "widget"          | Further CSS classes that will be added to the widget. These are the internal ones "widget" and the ones specific to the widget type.<br />This is not intended to be changed but if you want to break stuff, go ahead. |
| css       | ""                  | Custom CSS that will be added to the widget. For example "border-radius: 100%; background: red". |
| movable   | true                | If set to false, the widget will only be movable in edit mode. |
| movableInEdit | true            | If set to false, the widget will not be movable in edit mode.<br />This is sometimes useful for child widgets of more complex widget groups. For example buttons of counters. |
| enlarge   | false               | This can be false or a number. If it's a number, the widget will show an enlarged version of itself as an overlay. The number is the scale. So a 3 says that the enlarged version is 3x the size of the widget. |
| overlap   | true                | If set to false, this widget will override the _stackOffsetX/Y_ of a _holder_ so that it will be completely visible. |
| ignoreOnLeave | false           | If set to true, this widget will ignore the _onLeave_ property of a _holder_.<br />In practice this let's you choose if a card will be flipped to its back side when leaving the hand. |
| parent    | null                | This is null if the widget is directly on the main room surface. Or it is the _id_ of another widget. |
| owner     | null                | If this is not null, it is the name of a player (see player list overlay). If it is a player name, this widget will only be visible for this player. See _childrenPerOwner_ of _holder_.<br />This makes the hand only show your own cards. |
| dropOffsetX, dropOffsetY | 0    | IF this widget gets another widget as child, the child will get these _x_,_y_ coordinates relative to the widget. |
