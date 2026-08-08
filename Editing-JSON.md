If you want step-by-step instructions for how to use Edit Mode, look in the subsections of this page on the sidebar to the right.  Also check out the video on our YouTube channel for an Edit Mode Guided Tour at https://www.youtube.com/watch?v=xmdMTWuRO-E. Otherwise, this page contains just a brief overview.

There are two primary ways to enter and modify the JSON for your game: by pressing Ctrl-J or you can click on the blue and white icon on the toolbar that looks like a hammer and wrench and says "Edit Mode." A major advantage of this mode of editing is that changes you make are live and instantaneous in the room.

Edit Mode provides the ability to directly edit the JSON defining all the game elements in a live visual environment. You can add, remove, or edit widgets, execute game elements, and examine debug information that can help you diagnose problems. The images on this page show a mix of light mode and dark mode screen shots.

## Overview
From the game screens, pressing either Edit Mode or Ctrl-J will enter the Edit Mode. (Another Ctrl-J will return you to normal game mode as will pressing the X in the blue toolbar at the top.) You will be presented with a screen similar to this (note that the content in red in this graphic is a guide to the sections below describing the different areas, and does not appear in the actual editor):
![Overview](https://github.com/user-attachments/assets/3f12d6a0-bdf5-468a-ab8e-68e53c7dd875)

The room with the Game Area takes up the left-hand portion of the screen. Above it is the Top Toolbar with a blue background and white icons. To its right is the Text Display Area, which is currently empty. Following that is a column of icons and clickable buttons with blue and white text called the Widget Buttons area. This is only displayed when showing JSON. On the far right is the Menu. Each of these areas is described below or, for the individual Menu buttons, in the other subsections of [[Editing JSON]].

The very first time you enter Edit Mode, the **[[Edit Widgets|Edit-Mode-Edit-Widgets]]** panel opens by itself next to the room, so that the editor does not start out as just the room and a column of icons. It opens only as wide as it needs to be, leaving most of the screen to the room, and only where the panel and the room fit side by side — on narrow windows, or on a portrait window showing a landscape board, nothing is opened. Every module has an **x** button to close it; once you have opened or closed panels yourself, Edit Mode remembers that instead and reopens exactly what you left open.

When zoomed in, hold the Spacebar and drag with the primary mouse button to pan the Game Area. You can start the drag anywhere, including over a movable widget; the widget will not move and a selection rectangle will not be created.

## Top Toolbar
![Top Toolbar](https://github.com/user-attachments/assets/3edc6292-8fba-45d9-af75-61174634554d)

Across the top of the screen are icons that perform a variety of functions. If an icon is greyed out, it is currently not available (most likely due to the widgets you have selected or not selected). The functions of the icons are described below in icon order from left to right.

![1](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/769a80bf-81b2-491c-a7c5-997294fe1630) Start with a new blank room. This will instantly delete everything in the room and create a new blank room. You can undo this by using the [[History|Edit-Mode-History]] menu, but only if you use the History menu before you leave the room or refresh the browser.

![2](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/bbdf65a0-dc7e-4d7b-bf4c-0998c9b81703) Save changes to the currently loaded game. This feature will open a submenu with several options that allow you to make changes to the game without leaving Edit Mode and going to the Game Shelf:
 - Save to Active Variant. This immediately saves the game  to the current variant. If a game has not yet been saved, this option is not available. This option is also not available for Public Library games.
 - Save as New Variant (of ...). The button name displays the name of the game you are currently working on. This immediately creates a new variant in that game. If a game has not yet been saved, this option is not available. This option is also not available for Public Library games.
 - Save as New Game. This button prompts you for the name of the new game and then saves it to the Game Shelf.
 - Quick Download. This button will download the JSON, and only the JSON and not the assets, of the current variant. This is NOT the method you should use for saving offline versions of games. This is a simple function for limited purposes.
 - Quick Save. This button will create (if it does not already exist) a saved version called "Quicksave". The variant name will be the date and time (UTC) of the save. Each additional press of the button will create a new variant with the new date and time.
 - Auto-save every 5 minutes. If checked, this button does the same thing the Quick Save button does, but does so automatically every 5 minutes while you are in the room AND whenever you close out of the editor. This can create many, many Quicksave variants.

![3](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/106fb72f-303f-44aa-a945-f3f27ca629a7) Toggle between light and dark mode in the editor. As the description suggests, toggles the background color of the JSON editor portion of the room (on the right) from light to dark.

![4](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/c5a43e50-e559-4549-ac61-7a1ac764f703) Toggle fullscreen mode. Does exactly what it says.

![4a](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/de755aef-3caf-4177-87c0-fa387d07398d) Toggles grid lines on and off. When on, you are prompted to choose a pixel size (default is 25px), a color (default is gray), and whether to show thicker lines that divide the room into quarters, thirds, or fifths (default is quarters). When on, the grid lines are also displayed when not in edit mode. All lines are only visible to the user that turned them on and not other players. Grid lines are not visible over a background or other solid widgets. While editing, you can change the opacity of the background/widget to allow the lines to show through or set the layer to -11 or lower.

![5](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/398bab4a-1ee9-42c1-8361-e675b040d2e9) Close the editor and return to playing the game. Does exactly what it says. Pressing Ctrl-J does the same thing.

![6](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/2ceaf244-2c94-4b68-af06-52e64480f218) Undo the last change. Works in conjunction with the History menu to go back one change for each press of the button (or the hotkey z). It undoes virtually everything, including dragging widgets manually and the routine operations of buttons. The only way to redo something you just undid, however, is to use the History menu.

![7](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/2aa27e47-5006-4b51-b0e1-a0f9f1c7e274) Toggle between drag to move and drag to select. When you first enter Edit Mode, the primary mouse button (usually the left), continues to operate in "game" mode. This means that you use the primary mouse button to click on buttons in the Game Area to interact with those widgets as if you were not in Edit Mode. The secondary mouse button (usually the right), is how you select and interact with the widgets in Edit Mode. This icon toggles that behavior so the primary and secondary mouse buttons swap roles. If there is a third mouse button/clickable scroll button, clicking it always acts in game mode.

![8](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/2a8691b1-7080-4b7d-b2f5-376c14ad15bc) Toggle between the normal view and a zoomed out view that allows you to see widgets that are hidden off screen. In many rooms, some widgets are maintained offscreen and out of the view of the players. This button zooms out to display an expanded area outside of the regular playing surface. By setting sufficiently large or small values of x/y in individual widgets, they can be located even outside of the area visible using the zoomed out view.

![9](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/83cca5b5-03c8-48df-81fd-23f7b11de35a) Add a new widget. Opens a pop-up screen to allow you to add a new widget (same as pressing the hotkey a).

![10](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/4d512f17-1823-4fbf-9d3b-a0914bc7c7de) Delete the selected widgets. All currently selected widgets will be deleted (same as pressing the hotkey Delete).

![11](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/5dd63aed-9d92-43a6-941b-06983c3db3bb) Align the selected widgets to the left. All selected widgets will be aligned to the lowest x value of the widgets (same as pressing the hotkey ArrowLeft).

![12](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/b1fadb7c-d513-49b9-b8b8-a32d32f26546) Align the selected widgets to the center. All selected widgets will be aligned to the average x value of the widgets.

![13](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/50508040-68bb-4e3a-81d7-3fa2d2b683fe) Align the selected widgets to the right. All selected widgets will be aligned to the highest x value of the widgets (same as pressing the hotkey ArrowRight).

![14](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/0a4db5ff-4391-44d3-bd46-b4e75011843a) Align the selected widgets to the top. All selected widgets will be aligned to the lowest y value of the widgets (same as pressing the hotkey ArrowUp).

![15](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/8e528040-e16f-4a45-bf9e-1fdc790d4c65) Align the selected widgets to the center. All selected widgets will be aligned to the average y value of the widgets.

![16](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/093219d9-1427-4f0c-b737-a542461087fc) Align the selected widgets to the bottom. All selected widgets will be aligned to the highest y value of the widgets (same as pressing the hotkey ArrowDown).

![17](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/748dbb70-3d6b-4bcf-90c0-035b6e1d9837) Equalize the spacing between the selected widgets horizontally (same as pressing the hotkey h). Use this to create an even horizontal distribution across the selected widgets. This uses the far left and the far right widgets as anchor points that will not be moved. 

![18](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/77a005ee-8160-4cfc-8e87-9c566ac44262) Equalize the spacing between the selected widgets vertically (same as pressing the hotkey v). Use this to create an even vertical distribution across the selected widgets. This uses the topmost and the bottommost widgets as anchor points that will not be moved. 

![19](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/e26c347e-8756-443e-a07e-154fea24e915) Change the layering of the selected widgets so that the bottom and right most widgets are on top. You can optionally use this when duplicating widgets. (Depending on the direction of the duplication, widgets may otherwise be hidden because of the widget layering. This changes the z-value so the bottom and right most widgets are on top.)

![20](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/ee18d9c7-232a-4519-8ab2-59afd49eb17a) Group the selected widgets by inserting an invisible parent widget. Each of the selected widgets will become the child (in the same relative position) of a newly created parent widget.

![21](https://github.com/user-attachments/assets/14a0e81e-c7cd-44e8-b872-60d203f1cf5a) Open tutorials

![22](https://github.com/user-attachments/assets/a026824f-bd7c-45c0-b8a6-0188819c7588) Open wiki

## Menu (Right Sidebar)

When clicking on a Menu button in the Right Sidebar, the Text Area will be filled with information based on which button you press. If you Ctrl-Shift-click (on PC; Mac not tested), the menu item you select will display on top of and cover the game area. This is a good way to view very detailed JSON or debug information. Also, if you click and hold and drag the menu label to the left, you will see dotted red lines dividing the Text Area into 4 separate areas. You can drop the menu label being dragged into one of those areas and customize your workspace. For example, in the image below, the JSON (including the blue and white buttons that are part of the JSON Editor) are in the top left, debug output in the top right, widget tree in the bottom left, and history in the bottom right. Finally, the size of the Text Area in relation to the Game Area can be changed by placing the mouse over the right edge of the visible room Game Area until the cursor changes to a double-ended arrow. Then drag that dividing line to resize the Game Area.

![Menu](https://github.com/user-attachments/assets/88f07d1b-ee29-42f5-9b72-543751895c88)

Each of those buttons has its own subsection listed under this page in the sidebar:

* **[[Edit Widgets|Edit-Mode-Edit-Widgets]]** — build decks and cards, and change a widget's properties without editing JSON directly.
* **[[History|Edit-Mode-History]]** — review the changes made in the room and return it to an earlier state.
* **[[JSON|Edit-Mode-JSON]]** — the JSON editor itself. Because it is the heart of Edit Mode, that subsection also describes the overall screen layout, the Top Toolbar, the Menu, how widgets are selected, and the Widget Toolbar.
* **[[Widgets|Edit-Mode-Widgets]]** — add widgets to the room and keep a personal collection of frequently used widgets.
* **[[Debug|Edit-Mode-Debug]]** — the execution details of recently activated routines and the game validation table.
* **[[Assets|Edit-Mode-Assets]]** — download and compress the images used by the game.
* **[[Toolbox|Edit-Mode-Toolbox]]** — copy widgets between rooms, search and replace, and arrange widgets in a circle.
* **[[Game Settings|Edit-Mode-Game-Settings]]** — board size and shape, legacy modes, UI settings, and Global Room CSS.

## Alternative Editing Methods

1. You can edit the JSON in an offline text editor, or some programming developer tool that color codes various features. This would be useful, for example, in cutting and pasting significant amounts of code between JSON files or for mass searching and replacing of properties or names. You can get access to the JSON in by unzipping a downloaded .vtt file using a zip extractor; the JSON file will be extracted into your current directory.

2. If the game is already loaded into a room, you can dynamically extract the JSON from the room using curl:

    curl https://virtualtabletop.io/state/fpxb > ~/json.txt

where fpxb is the room ID. After editing, you can return it to the room using

    curl -X PUT -H "Content-Type: application/json" --data-binary @json.txt https://virtualtabletop.io/state/fpxb

(Note that if you use curl, you have to save the room in order to have your changes to the JSON persist.)

3. You can use a VSCode extension that has limited documentation and support at https://github.com/ArnoldSmith86/virtualtabletop-misc/tree/main/vscode-extension.
