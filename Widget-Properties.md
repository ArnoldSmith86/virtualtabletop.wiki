The room is 1600x1000px. It is then scaled to completely cover the browser window (while keeping the aspect ratio). So all pixel values in the properties are in relation to those 1600x1000.

# Global parameters for every widget

| Property  | Default value       | Description           |
| --------  | ------------------- | --------------------- |
| type      |                     | This is a special value that determines what class the widget instantiates. See below for further properties of the different types. Valid values are: "button", "card", "deck", "holder", "label", "pile", and "spinner". If no value (or any other value) is given, it will become a _BasicWidget_. |
| x, y      | 0                   | The left and top offsets in pixels relative to the parent widget. |
| width, height | 100             | The width and height of the widget in pixels. |
| z         | 0                   | The Z coordinate. Widgets with higher Z coordinate are on top of others.<br />The property _layer_ devides the Z coordinates into different layers.<br />The Z coordinate only affects children of the same parent. See _inheritChildZ_. |
| layer     | 0                   | Widgets with layer 0 are always below widgets with layer 1 (if they have the same parent).<br />Technically, the real [CSS z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index) is calculated by (_layer_+10)*100000)+_z_. See _inheritChildZ_. |
| inheritChildZ | false           | See _z_ and _layer_. If this is set to true, the widget will inherit the largest layer+z combination of its children.<br />It was introduced to make it possible to have a button on top of a holder that disappears when cards are put into the holder.<br />As a child, the card just becomes part of the holder and will be rendered at the same Z coordinate. So without this property the button would be above the card. |
| rotation  | 0                   | Rotation of the widget in degrees.<br />It is worth noting that children "inherit" this because they become part of their parent. So if you create a holder with a 15° rotation, any cards put into it will be rotated 15° (plus their own rotation value). |
| scale     | 1                   | Scale factor of the widget.<br />The same inheritance as for _rotation_ applies. So if you scale the hand by 2, all cards in it will be displayed at twice their normal size. |
| classes   | ""                  | CSS classes that will be added to the widget. This is currently mainly used for _BasicWidget_s and for transparent _Holder_s. |
