The JSON editor provides the ability to directly edit the JSON defining all the game elements in a live visual environment. You can add, remove, or edit widgets, execute game elements, and examine trace information that can help you diagnose problems.

From the game screens, pressing Ctrl-J will enter the JSON editor. (Another Ctrl-J will return you to normal game mode.) You will be presented with a screen similar to this:
[[/images/editscreen.png|Main editor screen]].
As you can see, the room containing the game takes up the left-hand portion of the screen. To its right, at present, is a tree listing of each widget in the game, showing widget types, location, and parent relationships. The upper portion of the right-hand area contains commands that are applicable in most situations (such as adding or deleting a widget, showing the tree, and the like), while the area below that, currently containing only the word "Tree", will contain buttons that allow you to insert context-specific properties into the widget being edited. Finally, the text at lower left, "Show Routine Debug Output", will contain trace information for the last action taken in a game (normally a button press). If you hover over that text at the moment, you will see the message
"No debug information yet."

## Selecting widgets

There are several ways to select a widget for editing:

* If no widgets are currently selected, a Ctrl-click in the room will select the topmost widget at that location.

* If one or more widgets is currently selected, a Ctrl-click will add the selected widget to the set of selected widgets. More on multi-select editing below.

* If you hover over a point in the room, the widgets at that point will be displayed above the room area:
[[/images/fkeys.png|Function keys]]
In the image above, the cursor was above the pawn on the h7 square (the square containing the rightmost black pawn). The widgets at that point are displayed at top left, in increasing z-order. You can see from this that the h7 square itself is a holder and that the pawn is a basic widget. If, without moving the mouse, you enter F2, the black pawn will be selected for editing (and any other already-selected widgets will be deselected). You can also enter F1 to select the H7 holder for editing.

* If you are in the tree view, as in the first image above, you can select a widget for editing (and deselect any already-selected widgets) by clicking on the desired widget in the tree.

## Editing widgets

## Interpreting trace information

## Using the global commands
