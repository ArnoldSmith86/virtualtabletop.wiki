## JSON Editor

The JSON tab of the Edit Mode Menu displays and edits the JSON for the selected widget. It is the heart of Edit Mode

* ![Menu3](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/e625e3a2-461b-4bc1-9fae-1efe3fd82ee4) Displays the JSON for the selected widget. More details on viewing and editing JSON are in several of the following sections.
* _The separate Tree menu button has been removed._ The widget tree is now built into the JSON Editor's widget switcher bar — open it with the tree button at the top of the JSON display.


### Widget switcher (breadcrumbs, history and tree)

At the very top of the JSON display is a widget switcher bar that keeps the current widget's context visible and makes it quick to jump between widgets:

* **Breadcrumbs** show the ancestry of the current widget as `… › grandparent › parent › id` (a leading `…` appears when the chain is deeper than three levels). The current widget is shown in bold; clicking any ancestor crumb selects that widget. This replaces the former "Open parent" button. When multiple widgets are selected, the bar shows `N widgets selected` instead.
* **Back / forward buttons** (or `Tab`+`Left` / `Tab`+`Right`) navigate through the history of widgets you have opened in the JSON editor. Widgets that were deleted in the meantime are skipped, and a button is disabled when there is nowhere to go in that direction.
* **The tree button** opens the widget tree as a dropdown below the bar. The tree lists all widgets in the room. It is displayed alphabetically, but widgets that are children of other widgets are listed under the parent. A filter bar at the top limits the displayed widgets to those matching the typed text; the filter matches the widget id and type, so typing "button" shows any widgets of the `type` button or that have "button" anywhere in their `id`. You can also filter by properties — for example, "text:small" filters to only those widgets with a text property containing the word small. The tree displays the widget id in yellow and, in parentheses after that, the type in green and the x,y coordinates in purple; a widget with children has a white arrow next to it that you click to expand or collapse its child list. Picking a widget selects it and closes the dropdown; Shift-click selects multiple widgets and keeps the dropdown open. A **pin button** keeps the tree open alongside the JSON instead of closing it after each pick.

When JSON is one of the selected Menu items, then a few icons along with text buttons will be displayed in the Text Area. If no widget is selected, then the blue and white button text allows you to instantly add a widget of the listed type (as shown in the image below). When a widget is selected, the buttons change and become context sensitive. See the [[Editing widgets|Edit-Mode-JSON#editing-widgets]] section below.

![JSON1](https://github.com/user-attachments/assets/b3e6e02c-0f91-445f-8f9f-7aff91345188)

Across the top of the Text Area where the JSON has been opened are icons that perform a variety of functions. If an icon is greyed out, it is currently not available (most likely due to the widgets you have selected or not selected). The functions of the icons are described below in icon order from left to right.

![1](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/631385ae-a9d3-4c1b-8bad-077764eecf0f) Copy state from another room/server. Clicking this button prompts you to enter the full URL to another VTT room. After pressing Go, the current state of that room will be downloaded into the current room and replace all the contents of the current room. If the URL does not specify a valid VTT room, the command silently has no effect.

![2](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/726d6e45-d9f5-45b8-a886-17ff50aae7ff) Macro. This button brings up a JavaScript code snippet in the editing area:

![Macro](https://github.com/user-attachments/assets/0a155894-f485-40dd-abf6-3a536b2a28a8)

As noted in the comment in the screen, any macro defined here will be executed for each widget in the room. This allows you to code an arbitrarily complex set of actions to take on various widgets. Pressing the macro button again (which now appears as ▶) will execute the macro. [**NOTE: Macro execution will proceed without a request for confirmation. It is very easy to completely mess up your room. We strongly suggest that you back up your VTT file before executing a macro. It should be obvious that some knowledge of JavaScript and the code base would be useful if you want to use this feature.**]

![3](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/685bdc21-b5da-40bd-81bf-17247a11ee8d) Show this widget below. This button shows an uncolorized copy of the current widget's JSON at the bottom of the context-specific panel (below the blue and white buttons). This can be useful if you want to navigate to another widget but want to be able to simultaneously view the current widget.

![4](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/ec64dba8-d164-4509-be24-bf2e53f2f3b5) Reverse order of F-key shortcuts. When the mouse is moving over the Game Area, the context-sensitive blue and white buttons are covered with an area that displays F-keys with the `type` and `id` of the widget(s) the mouse is over. Initially, when the mouse is over a point containing multiple widgets, the widgets are assigned F-keys with the topmost widget getting F1. Clicking this button will reverse the ordering so that the bottom-most widget will instead get F1. Note that regardless of this setting, cards are always sorted below (assigned higher F-key numbers) than other widgets, and that widgets owned by a different player are always sorted below cards.

![5](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/214f3ad2-ddde-46ec-8134-9e6ae0597d97) Duplicate widget. Pressing this button will allow you to make one or more duplicates of the selected widget (or widgets, if more than one is selected).

The advantage to using this button over the grid (see the [[Widget Toolbar|Edit-Mode-JSON#widget-toolbar]] section below) is more granular control over the resulting JSON as well as adding an `inheritFrom` property (discussed on the Widget page in the Global properties for every widget table at [[Global properties for every widget|Widgets#global-properties-for-every-widget]].

* _Increment IDs_ controls how the widget `id` for created widgets is determined. The default is _Numbers_. With this setting, the last set of numbers in the source widget will be incremented for successive duplicates. For example, `v1x8` will have successive duplicates named `v1x9`, `v1x10`, and `v1x11`. If the source widget has no numbers in it, the first duplicate will have a `1` appended. Thus `vaxb` duplicates to `vaxb1`, `vaxb2`, and so forth. If you select _Letters_, the last set of capital letters in the source widget will be lexically incremented. Thus for example `PlayerA` is duplicated to `PlayerB`, `PlayerC`, and so forth. If the last set of capital letters consists of all `Z`s, the next value will be determined in "Excel style". Thus for example the widgets after `PlayerZZ` are `PlayerAAA`, `PlayerAAB`, and `PlayerAAC`. If the widget has no capital letters, the first duplicate will have an `A` appended, similarly to the _Numbers_ case. If you select _None_, widget copies will be given random `id`s.
* _Increment In_ defaults to `dropTarget, hand, index, inheritFrom, linkedToSeat, onlyVisibleForSeat, text`. You can remove any of the default properties from the list or add other standard or custom properties. This setting is ignored if _Increment IDs_ is _None_. Otherwise, for each of those properties, if the `id` contains a number (if Numbers is selected) or a letter (if Letters is selected) and if the the value of that property contains the same number or last capital letter as in the `id`, then those properties will also be incremented in exactly the same way the `id` is. For example, if `"id":"widget1"` and `"linkedToSeat":"seat1"`, then the next copy will have `"id":"widget2"` and `"linkedToSeat":"seat2"`.
* _Copy using inheritFrom_ is not initially selected.  Selecting it means that all copied widgets will have the `inheritFrom` property applied rather than duplicating all of the source widget's properties. You can learn more about that at [[Global properties for every widget|Widgets#global-properties-for-every-widget]].
* _Inherit properties_ is ignored if _Copy using inheritFrom_ is unchecked. Otherwise, this allows you to select the individual properties that will be inherited from the specified widget. If the box is empty, all heritable properties will be inherited.
* _Recursive_ is initially selected. Leaving it selected means that all child widgets of the widget(s) being duplicated will also be duplicated and their parent properties will automatically be updated.
* _X offset_ and _Y offset_ each default to `0`. Change this (to a positive or negative number) to make the copied widgets appear in a different location on the screen. For example, if the x value is set to 25 and you are making 3 copies of a widget at x coordinate 100, the first copy will be at 125, the second at 150, and the third at 175.
* _# Copies X_ and _# Copies Y_:  _X_ defaults to 1 and _Y_ defaults to 0.  Use this to set the number of copies across (x) or up/down (y).  If you set a value in both x and y, a grid of copies will be made.

![6](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/076b5dc4-98b4-40e5-90eb-9f4857ce33e5) Open parent. _This button has been removed._ To select the parent (or any ancestor) of the current widget, click the corresponding crumb in the breadcrumb bar at the top of the JSON display (see [[Widget switcher|Edit-Mode-JSON#json-editor]] above).

![7](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/9b54e6e9-6942-423f-b252-edf370d5a1d9) Toggle wide editor. This button does not work. Its function has been replaced by the magnifying glass button on the Top Toolbar.

![8](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/a9026974-8f56-4f3f-bdcb-ffb36f124733) Toggle widget highlighting. This button, initially on (yellow), controls whether selected widgets are highlighted in the room. If clicked, the button turns off (white) and the selected widgets will still be highlighted in the Tree display (if used at the same time as the JSON display), but there will be no yellow highlight around the widgets in the room.

![9](https://github.com/user-attachments/assets/b3333db7-f5e9-4ce9-b323-80cacd6c498c) Show colors in SVG image. When a basic widget with an SVG image is selected, this button becomes active. Note, it will not work with decks or other situations where the `image` property is inside an array or object and is not directly on the widget. Click it to open a display listing the colors in the SVG widget that can be modified by `svgReplaces`. Click on a color to create a placeholder within the `svgReplaces` property.

Below that group of buttons and before the long list of wide rectangular buttons is an area that says "Press or hold `Tab` to search." If the cursor is in the JSON edit text area, then pressing or holding the `tab` button on the keyboard or clicking that visual indication of the `tab` button will bring up a filter. Typing when `tab` is activated will search for other widget `id`s in the room, will search the currently active widget for JSON text, and will filter the list of available buttons.

## Selecting widgets

There are several ways to select a widget for editing:

* If no widgets are currently selected, a Ctrl-click in the room will select the topmost widget at that location. Remember, the mouse button you use to interact with widgets in Edit Mode and in game mode are set using the Top Toolbar and defaults to the secondary mouse button. By default, in most cases the selected widget will also be outlined in yellow in the room, so that you can tell which widget in the room you have actually selected. (There are cases, mostly involving widgets with CSS masks, in which the yellow outline will not be displayed). You can turn off the highlighting by clicking on the yellow flashlight.

* If one or more widgets is currently selected, a Ctrl-Shift-click (for PC) or Ctrl-click (for Mac) will add the selected widget to the set of selected widgets. See more on multi-select editing below.

* To deselect a widget when only one widget is selected, just click another widget. Or using the multi-select, you can Ctrl-Shift-click (for PC) or move the cursor over the desired widget and press Shift-F1 to deselect a widget.

* If you hover over a point in the room, the widgets at that point will be displayed in a list in a pop-up box that covers the JSON Editor buttons. If the widget you want is not on "top" (listed under F1), then you can press a function key to select that widget. You cannot multi-select widgets using the F-keys; you must use another method. And if multiple widgets are already selected, selecting a widget by using the F-keys will automatically unselect the other widgets.

* If you click on a widget in the tree (or a sub-set of the tree list created using the filter), that widget will be selected. To select multiple widgets using the tree, use Shift-click (PC and Mac).

* If you are examining a widget's JSON in the editing area, you can highlight the id of a referenced widget (for example, its parent); at that point, a button labeled "open widget by ID" will appear in the context commands panel. Clicking that button will select the referenced widget and display it in the editing area instead of the current widget.

* Use the `tab` mode mentioned above to type the name of a widget and it will appear as a button that may be selected.

Once a widget is selected, the JSON for that widget will be displayed in the editing area if it is the only widget selected. Additionally, the selected widget will be highlighted in the tree, if the tree is being displayed.

If multiple widgets have been selected, the editing area will show their widget ids together with their `x`, `y`, `width`, `height`, `parent`, `z`, and `layer` properties. Additional properties can be added to the list by clicking on the "add property" button that appears in the context-specific area when multiple widgets are selected. Then enter the name of the property in the white typing area and press the Go button.  Then scroll to the bottom of the widget and enter the new property value after the property name.  It will be applied to all selected widgets. In any event, the displayed JSON can be edited in place. You can also use this view to align widgets. In the widget code area, put the cursor on either the x or y value that you want to modify. You will then see blue buttons with options to align, center in parent or distribute. Once you select the desired option, additional menu options will be presented to determine which coordinates to apply (center, top left, or bottom right), and which widget value to use as the baseline. Press the Go button to implement the change.

## Widget Toolbar

Once you have selected a widget, the Widget Toolbar will appear, usually directly below the widget. If you have multiple widgets selected, the toolbar is for the most recently selected widget.

![WidgetToolbar](https://github.com/user-attachments/assets/8e862108-3001-4abf-b4ad-af1c78363be6)

The buttons on this toolbar perform the following functions:

![1](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/af134726-4ae1-42f8-9fc6-e7f43e87e9f7) Drag to move this toolbar without doing anything because it is in the way.

![2](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/ab9c5774-77f5-4f80-9eee-848b81b8d9d8) Drag to clone the selected widgets into a grid. Once the desired widget(s) is/are selected, click and hold this button while dragging in the direction you want the grid. Release the button when the grid is the desired size.

![3](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/5764f54e-bb76-4cc0-8800-a85d1a25bf73) Drag to adjust spacing between selected widgets. This button is only available when at least 2 widgets are selected. Click and hold this button while dragging in the direction that you want the spacing modified. Release the button when the desired spacing is attained.

![4](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/dc886aa2-1eee-48d1-af93-eaa8fa606773) Drag to rotate the selected widgets. Once the desired widget(s) is/are selected, click and hold this button while dragging left/right (or up/down) to rotate the widgets left and right. Release the button when the desired rotation angle is attained.

![5](https://github.com/user-attachments/assets/298d74bd-7d50-493f-ba43-c6b93f68e524) Drag to resize the selected widget(s).

![6](https://github.com/user-attachments/assets/8ae72227-3ccb-4840-9513-56ec2396ebad) Drage to resize the selected widget(s) and the aspect ratio will be maintained

![7](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/eed647e6-97e1-4cf3-b089-7f86d211c1a4) Drag to move the selected widgets. Once the desired widget(s) is/are selected, click and hold this button while dragging to move the widgets. Release the button when the widgets are in the desired location. While dragging, a pop up will show how far the widget has changed from its previous x/y coordinates. Note, these are not the current widget coordinates, but the change since you started dragging. The pop up also shows the distance from the play area boundaries.

## Editing widgets

Widget JSON displayed in the editing area is color-coded to make it easier for the user to interpret.  Further, commands are made available in the context-specific area that correspond to the place in the JSON where the cursor is. Note that syntax highlighting and command context detection work best when the JSON is formatted like the editor does when loading a widget. If you are having issues in this regard, try reselecting the widget.

The coloring conventions used are as follows; you can compare these with the screenshot below to see how the various elements appear:

* Gray: used to indicate a default property and value, or the `var` keyword.
* Yellow: used for properties and other keys.
* Orange: used for custom properties or keys added by the game room designer and unique to certain widget(s) in that room. This includes the names of custom variables.
* Teal: used for variable references (items enclosed in `${}`).
* Red: used for `cardType` and `cardDefault`. Also used in the context commands panel to indicate an error in the JSON.
* Green: used for strings contained within quotation marks.
* Purple: used for numbers (treated as numbers, rather than strings)
* Blue: used for `true`, `false`, and `null`.
* White: Once you type or paste something in the editing area, it will automatically be colorized in most situations. If it is invalid JSON, it will remain white, and an error indication will appear in the context panel (see below for more information). There are also cases where the JSON is valid but cannot be interpreted properly by the colorization code, and it will remain white. In this case, reselecting the widget should solve the problem.

When you place the cursor at some point in the JSON, a set of commands will appear in the context commands panel. In the screenshot below, the "K" key was selected, either by Ctrl-clicking on it or by clicking "letterK" in the tree display. Then, the cursor was placed in the highlighted area in the fist function where it says "clickable". (Note: you do not need to highlight information to use the context-dependent menus. All you need do is to have the cursor on the line or in the function where you want to edit. The screenshot highlighted this area to make it easier to describe where the cursor was.)

![JSON 1](https://github.com/user-attachments/assets/2263c4dc-c881-44d8-a213-e5d67699d37a)

The actions you are likely to want to take are divided into several sections, with the most local (deeply nested) section first. The first section, then, presents several likely replacements for the value of the `property` key. The second section gives additional properties you might wish to add to the `SET` function, and the third gives additional functions that you might want to add to the `thenRoutine`. There are additional sections further down, reachable by scrolling, that contain information for outer contexts.

Clicking on any of the blue buttons in this section will take the appropriate action. For the buttons in the first group, it will replace the existing property value `clickable` with the chosen item; for buttons in the other two groups, a new key or function will be added.

In general, the code tries to figure out where the most likely desired location is for a new function. But it is always worth checking to make sure that the software correctly interpreted your intentions.

Note that changes you make take effect immediately, but you can use the History button in the Menu to undo any unwanted changes.

If your edits produce syntactically invalid JSON, the changes will not take effect, and the context area will be replaced by information similar to the screenshot below:

[[/images/error.png|Error screen]]

When this happens, entering Ctrl-space will move the cursor to the most likely location of the error. Generally this is a nesting error, or an extra or missing comma or quote mark.
