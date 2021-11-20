To play a game, in a modern browser or newish mobile device, go to [https://virtualtabletop.io](https://virtualtabletop.io). This will create a new "room" with a random 4-digit alphanumeric code as the URL. From there, you can scroll down and choose a game from the public library and click on the "Add" button.

Alternatively, if you have an existing .vtt or .pcio file, you can upload it from the same screen using the blue "Upload files" button. For .pcio files, some of its newest features may not be incorporated into VirtualTabletop.io yet. Compatibility is something we are always working on.

While everything you need to run your own games or one of the public library games (see [[Games]]) is provided by the VirtualTabletop.io website, you should know that the code is open source and available for more advanced users to download, tweak, and run their own game servers if they want.  More information about that is available in [[Internals]].

## Room URLs and naming
You can also work in a room with a custom name that you choose yourself. To do this, just type in the first part of the URL (https://virtualtabletop.io/).  After that, just enter whatever text you want to use as the URL for your room. For example, https://virtualtabletop.io/Icons.  URL names are case sensitive.  If the room already exists, you will be taken to that existing room.

If you have an existing room, you can invite others to join the room simply by giving them the complete URL (e.g. https://virtualtabletop.io/Icons).

Finally, if you have been given a link such as https: //virtualtabletop.io/library/Flora.vtt#VTT, you can input that by using the blue "Enter link" button.


## Room controls

Once a room is loaded, you will see several icons in a blue stripe on the far left of the screen (on some devices, they may be along the bottom of the screen). Each of these is discussed below.


### Selecting a game

Clicking the first icon, [[/images/game_library.png|Game List]], brings up a graphical table of the games in the room. They are sorted alphabetically. To add a new game click on the large plus sign that will be at the end of the table. From there, click "Public library," "Enter link," or "Upload files."

From this screen, you can also select another game to play. Mouse over the game you want, then choose one of the variants and click on the grey box with the blue play icon. Variants are different variations of the same game (usually based on the number of players, expansion packs for the game, or language).

Once you click on the blue play icon, your new game will load. All progress or changes from the previous game will be lost and the next time you go to that game, it will start from its default saved state. If you made a mistake and want to keep playing the same game, press the Escape key or click [[/images/game_library.png|Game List]] icon again.

### The Player list

The second icon, [[/images/players_and_settings.png|Player list]], displays the player list. This list shows all unique player IDs of everyone that has been in the room. Your personal player name is at the top in the area labeled "Me."  Currently active, in the room, players are in bold, bright text in the area labeled "Other Players."  The non-bold player names have been in the room, but are not currently in it. A player can customize their name by clicking on the text by their default assigned name ("Guest" followed by 3 random numbers). Players can also change their color by clicking on the color icon by their name and then choosing a color in the pop up screen that follows.  This color is displayed to everyone else in the room when the user moves the mouse or clicks/touches the screen.

Some games display player names in the position they have chosen to "sit" in by clicking on a seat widget or other object in the game room. Having customized player names will help identify the players to one another. In other games, players type their name in to a designated space on the screen. In that case, the player name from this player list screen will not be used.

### Entering edit mode

The third button, [[/images/edit_mode.png|Edit mode]], opens Edit mode. This is described further in [[Editing-JSON]].

### Adding widgets

The fourth button, [[/images/add_widget.png|Add widget]],allows you to add widgets to your room. This is discussed further in [[Creating-Games]].

### Full-screen

The fifth button, [[/images/enter_fullscreen.png|Enter Fullscreen]], puts the game into fullscreen mode. When in fullscreen mode, pressing the [[/images/exit_fullscreen.png|Exit Fullscreen]] button or hitting ESC will exit fullscreen mode. Also when you are in fullscreen mode, pressing [[/images/hide_sidebar.png|Hide sidebar]] will hide the bar containing these buttons. Note that if you hide the sidebar, the only way to exit fullscreen mode is using the ESC key.

### About

The final [[/images/vtt_logo.png|Information]] button, at the bottom (or right edge) of the stripe, provides some basic information about virtualtabletop.io.

## Managing games

### Saving games

There are several ways to save a game. The first one is when you enter a blank new room for the first time.  Look for the save room button towards the top left of the screen.  That button (and the rest of that overlay) are available until you save the room or add a room from another source (upload, public library, etc.).

The other three ways begin by clicking on the chess pieces game list icon. You can create a new game within the same room by clicking on the large plus sign at the end of the graphical table. Then click on the blue "Save room state" button. This will open the Edit game menu. The only thing you must do is, at the bottom, click on the blue "Save" icon. You can also, optionally, give the game a name, enter information about the game in the large white space for the variant. If you start making a game from an empty room, this is how you will need to save the game, but first you must add a game to the room. So add any game from the public library to your room.  Then click on the big plus sign in the square next to the game you just added.  From there, click on save room state and you will be able to save what you started. Be sure to click the save icon when done.

Alternatively, having clicked the game list icon, you can mouse over the current game and click on the blue "Edit" button. This takes you to the same Edit game screen as before. However, instead of using the save button, you will want to find the text right above that saying "Add variant." From there, click on the "Use current room state" blue button. This will add a variant into the same room. From there you can enter information about the variant into the text boxes. When done, click on the blue "Save" button.

Finally, and be careful with this one, you can mouse over the current game and click on the blue "Edit" button to go back to the same Edit game screen. From there, look for the text "Attribution" and then click on the "Update variant using current room state" blue button. As soon as you do that, the default saved/starting state of the game will be overwritten with the current room state. This cannot be reversed except by uploading a new version of the room from the public library or .vtt file.

### Managing games and variants

See some of the previous topics above about how to add or save games for more information about this. To remove games completely, go to the Edit games menu by clicking on the chess pieces game list icon and then the "Edit" button for the game you want. Then scroll to the bottom and look for the blue "Remove" button.  This will immediately remove the game completely from your library without further prompt. It is permanently gone at that point and can only be retrieved by adding it back from the public library or a .vtt file.

If you just want to remove a variant, in the Edit game menu, look for the blue "Remove variant" button that is just below the large block of white space for the variant you want to remove. Click that button and the variant will be permanently and instantly removed.

### Saving an offline copy

There are two ways to do this.  If you just want to save a single game or variant, go to the Edit games menu by clicking on the chess pieces game list icon and then the "Edit" button for the game you want. To save all variants, scroll to the bottom and click the blue "Download" button. To save just one variant, click the blue "Download variant" button below the large block of white space for the variant you want to save.

If you want to save everything in your room exactly as it is, click on the chess pieces game list icon and then find the large plus sign in the graphical table. Mouse over it then click on the blue "Download all" button. This will create a .vttc file that has all the games in the room.  This is not a common way to save or use VTT.  Most games are saved as individual .vtt files.

## Troubleshooting

Have you tried turning it off and on? Seriously, sometimes just refreshing the browser will fix a few simple problems. If that doesn't work, you can ask for assistance in the #help channel of our Discord server. If you have not yet joined the server, see the link in [[Guidelines for Use and Privacy Policy]].

## Privacy and security
All rooms in VTT are public. Anyone can enter any room and do anything in that room that you can do. The fact that the room identifier may be known only to you will provide some protection against unwanted intrustion. However, this warning applies equally to people you have invited into your room. It is extremely easy to alter a room, or to cheat, in VTT, and there is no way to prevent it programmatically.
