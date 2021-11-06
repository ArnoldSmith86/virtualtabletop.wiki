# Frequently Asked Questions (FAQ) for Newcomers

This wiki will give you answers to many common questions, including those involving the interface.  We know the user interface needs work. It is on our project list. For now, we have been focused on bringing as much capability as possible to the substantive aspects of the website. If you want to help with the user interface, see [Helping](#Helping). This wiki is divided into 3 sections:

* [Playing](#Playing) - For questions about how to play games and use the rooms. This section also contains helpful information about how to use the interface to save, download, and remove games. It is easy to accidentally overwrite or delete a game, even for experienced users. Read this part of the FAQ carefully. 
 
* [Creating](#Creating) - For questions about how to customize, design, and develop your own games.

* [Helping](#Helping) - For questions about how to get involved in the project.

## Playing

<details>
<summary>How do I play a game?</summary>

In a modern browser or newish mobile device, go to [https://virtualtabletop.io](https://virtualtabletop.io). This will create a new "room" with a random 4-digit alphanumeric code as the URL. From there, you can scroll down and choose a game from the public library and click on the "Add" button.

Alternatively, if you have an existing .vtt or .pcio file, you can upload it from the same screen using the blue "Upload files" button. For .pcio files, some of its newest features may not be incorporated into VirtualTabletop.io yet. Compatibility is something we are always working on.

Finally, if you have been given a link such as [https://virtualtabletop.io/library/Flora.vtt#VTT](https://virtualtabletop.io/library/Flora.vtt#VTT), you can input that by using the blue "Enter link" button.

</details>

<details>
<summary>Do I need to run my own copy of the program?</summary>

No. Everything the average user needs is available on the VirtualTabletop.io website. The code is, however, open source and available for more advanced users to download, tweak, and run their own game servers if they want.  More information about that is available in [[Internals]].

</details>

<details>
<summary>How is the public library organized?</summary>

The library is sorted alphabetically using the "Similar to" column.  For right now, there are no other ways to sort the results.

</details>

<details>
<summary>How can I create a custom URL for my room?</summary>

Type in the first part of the URL (https://virtualtabletop.io/).  After that, just enter whatever text you want to use as the URL for your room. For example, https://virtualtabletop.io/Icons.  URL names are case sensitive.  If the room already exists, you will be taken to that existing room.

</details>

<details>
<summary>Is there any way to protect what is in my room or limit access to specific players?</summary>

No.  Anyone can enter any room and do anything in that room that you can do.

</details>

<details>
<summary>What information do I need to give my friends so they can join me in the room?</summary>

Just provide them the full URL (either the random 4-digit characters or the custom URL you created).

</details>

<details>
<summary>Can I have multiple games in the same room? (User interface instructions Part 1)</summary>

Yes. Once the room is created, on the far left of the screen (on most devices, but it may be on the bottom of the screen on some devices), click on the icon with the chess pieces. This brings up a graphical table of the games in the room. They are sorted alphabetically. To add a new game click on the large plus sign that will be at the end of the table. From there, click "Public library," "Enter link," or "Upload files."

From this screen, you can also select another game to play. Mouse over the game you want, then choose one of the variants and click on the grey box with the blue play icon. Variants are different variations of the same game (usually based on the number of players or on expansion packs for the game).

Once you click on the blue play icon, your new game will load. All progress or changes from the previous game will be lost and the next time you go to that game, it will start from its default saved state. If you made a mistake and want to keep playing the same game, press the Escape key or click on the chess pieces icon again.

</details>

<details>
<summary>How does the player list work? (User interface instructions Part 2)</summary>

Click on the blue and white icon that looks like people from the far left (or bottom) of the screen. The player list shows all unique player IDs of everyone that has been in the room. Your personal player name is at the top in the area labeled "Me."  Currently active, in the room, players are in bold, bright text in the area labeled "Other Players."  The non-bold player names have been in the room, but are not currently in it. A player can customize their name by clicking on the text by their default assigned name ("Guest" followed by 3 random numbers). Players can also change their color by clicking on the color icon by their name and then choosing a color in the pop up screen that follows.  This color is displayed to everyone else in the room when the user moves the mouse or clicks/touches the screen.

Some games display player names in the position they have chosen to "sit" in by clicking on a seat widget or other object in the game room. Having customized player names will help identify the players to one another. In other games, players type their name in to a designated space on the screen. In that case, the player name from this player list screen will not be used.

</details>

<details>
<summary>Can I save a game that is in progress? (User interface instructions Part 3)</summary>

Yes. There are four ways you can do this. The first one is when you enter a blank new room for the first time.  Look for the save room button towards the top left of the screen.  That button (and the rest of that overlay) are available until you save the room or add a room from another source (upload, public library, etc.).

The other three ways begin by clicking on the chess pieces game list icon. Second, you can create a new game within the same room by clicking on the large plus sign at the end of the graphical table. Then click on the blue "Save room state" button. This will open the Edit game menu. The only thing you must do is, at the bottom, click on the blue "Save" icon. You can also, optionally, give the game a name, enter information about the game in the large white space for the variant. If you start making a game from an empty room, this is how you will need to save the game, but first you must add a game to the room. So add any game from the public library to your room.  Then click on the big plus sign in the square next to the game you just added.  From there, click on save room state and you will be able to save what you started. Be sure to click the save icon when done.

Third, you can mouse over the current game and click on the blue "Edit" button. This takes you to the same Edit game screen as before. However, instead of using the save button, you will want to find the text right above that saying "Add variant." From there, click on the "Use current room state" blue button. This will add a variant into the same room. From there you can enter information about the variant into the text boxes. When done, click on the blue "Save" button.

Finally, and be careful with this one, you can mouse over the current game and click on the blue "Edit" button to go back to the same Edit game screen. From there, look for the text "Attribution" and then click on the "Update variant using current room state" blue button. As soon as you do that, the default saved/starting state of the game will be overwritten with the current room state. This cannot be reversed except by uploading a new version of the room from the public library or .vtt file.

</details>

<details>
<summary>How do I manage the games and variants in my room? (User interface instructions Part 4)</summary>

See some of the previous questions above about how to add or save games. To remove games completely, go to the Edit games menu by clicking on the chess pieces game list icon and then the "Edit" button for the game you want. Then scroll to the bottom and look for the blue "Remove" button.  This will immediately remove the game completely from your library without further prompt. It is permanently gone at that point and can only be retrieved by adding it back from the public library or a .vtt file.

If you just want to remove a variant, in the Edit game menu, look for the blue "Remove variant" button that is just below the large block of white space for the variant you want to remove. Click that button and the variant will be permanently and instantly removed.

</details>

<details>
<summary>How do I save a backup copy of my room offline? (User interface instructions Part 5)</summary>

There are two ways to do this.  If you want to save everything in your room exactly as it is, click on the chess pieces game list icon and then find the large plus sign in the graphical table. Mouse over it then click on the blue "Download all" button. This will create a .vttc file that has all the games in the room.

If you just want to save a single game or variant, go to the Edit games menu by clicking on the chess pieces game list icon and then the "Edit" button for the game you want. To save all variants, scroll to the bottom and click the blue "Download" button. To save just one variant, click the blue "Download variant" button below the large block of white space for the variant you want to save.

</details>

<details>
<summary>I experienced a problem while playing a game. What should I do?</summary>

Have you tried turning it off and on? Seriously, sometimes just refreshing the browser will fix a few simple problems. If that doesn't work, you can ask for assistance in the #help channel of our Discord server. If you have not yet joined the server, see the link in [[Guidelines for Use and Privacy Policy]].

</details>

## Creating

<details>
<summary>I want to make my own game. What resources are available to help me?</summary>

Start by:
* Reviewing games in the public library and looking at their JSON.
* Reading the other wiki pages devoted to explaining how the code and how the JSON works. The [[Creating Games]] page will get you started.
* Look at the tutorials (and the JSON in them) available as individual files in the public library or conveniently placed in one room at [https://virtualtabletop.io/Tutorials](https://virtualtabletop.io/Tutorials). Note, this room may be used by multiple people at the same time, so please be considerate if changing to a different tutorial while someone else is in the room. Also, please do not modify these tutorials or add or delete any tutorials from that room.

</details>

<details>
<summary>Do I have to know how to program?</summary>

No. VirtualTabletop.io runs mostly on JavaScript, a little CSS, and some HTML. But games are all built in JavaScript Object Notation ([JSON](https://www.json.org/json-en.html)). While it doesn't hurt to have some knowledge of how computers work, if you can follow the examples in the resources listed in the answer to the previous question, you can adapt the JSON to suit your needs.

</details>

<details>
<summary>What if I need more help?</summary>

Post your questions in the #help channel on our Discord server. If you have not yet joined the server, see the link in [[Guidelines for Use and Privacy Policy]].

</details>

<details>
<summary>I'm ready to get started.  What should I do?</summary>

Make sure you know how to open, play, save, update, download, and remove games. See the questions and answers in the [Playing](#Playing) section above.

If you want to start with a pre-existing game, then just load that game up.

If you want to start with an empty room, just open a new default URL and instead of loading a game from the public library or a file, just click on the chess pieces Game list icon and you will be presented with an empty room. If the room already has existing content in it, you cannot just open an empty room.  You will need to load a .vtt file that has an empty room or use the JSON Editor to copy the state from another empty room. You can find one at https://virtualtabletop.io/EmptyRoom.

</details>

<details>
<summary>How do I add items to my room?</summary>

To add new items to the room, click on the blue and white plus sign "Add widget" button on the main toolbar. From there, you can add several types of widgets (we refer to anything in the room as a widget, although some have special names and properties). Most of the items are self explanatory and you can add any of them by just clicking on the representative image.

On the far right, you will see a column labeled "Custom." Click the "Upload board" button to load a file that will default to a full-screen background image (with a negative layer number so it will be "below" other objects in the room).  Click on the "Upload token" button to upload any image you want to use in the room. Click on the "Add custom widget" button to open a light JSON editor that starts with nothing more than one entry.

If you see an image in another game you want, you don't have to upload it again.  You just need the file location/URL. For example, to use one of the red marbles from Chinese Checkers, you could put "image": "/assets/1885401927_2961" in your JSON. If you want to download a copy of the image to edit or save for other purposes, just include that information in the URL like this: https://virtualtabletop.io/assets/1885401927_2961.

</details>

<details>
<summary>How do I edit the JSON?</summary>

###  
There are three ways.  

The most powerful and popular edit mode, the JSON editor, can be accessed by pressing Ctrl-J. There is a detailed description of this editor [here](https://github.com/ArnoldSmith86/virtualtabletop/wiki/JSON-editor), and there is also an editor tutorial at 
[https://virtualtabletop.io/JSONUserGuide](https://virtualtabletop.io/JSONUserGuide) or in the public library. Initially, the editor will show the IDs of every widget in the room. If you click on one of those widget names, it will then open the JSON for that widget. To access this menu again, click on the square blue icon at the top right of the screen. You can also access the JSON in the graphical depiction of the room by Ctrl-clicking the widget. If there are multiple widgets stacked on top of one another, then use the specified function key to access the JSON for the widget you want. From there, you can edit the JSON text directly, use Ctrl letter/number combinations to automatically add properties, or click on the name of the property as those are actually buttons. You'll get the hang of it.

Alternatively, you can click on the blue and white icon on the main toolbar that looks like a pencil on paper labeled "Edit mode" [[/images/editmode.png|Edit mode]]. This will change the view of the room to the edit mode view. From there, click on any object in the room and an Edit widget JSON menu will pop up. From there you can edit the JSON directly by typing in any changes. To leave the edit screen without making any changes, press the Escape key. To keep changes, click on the "Update widget" button at the bottom of the screen. At the bottom, you can also duplicate the widget or remove it by pressing the appropriate button. If you want to reposition items on the board, you can click and drag on some (by default) on the main playing screen.  Some will move (by default) only in this edit mode. And others will not move (by default) in either mode. See [[Widget Properties]] for more information about that. This mode of editing is good for quickly adding widgets and prototyping, and has some advantages when defining decks of cards as well.

Lastly, from the same Edit widget JSON screen, in the text above the JSON, click on the hyperlinked text "the legacy editor." This will take you to an editor that was initially developed for ease of editing in PCIO, another on-line game development platform. The legacy editor is not fully supported by VTT (or by PCIO). It can be useful for precise aligning of widgets, mass duplication or deletion of widgets, and using  macros to make large scale changes to widgets. Casual game creators probably do not need to use the legacy editor.

There is arguably a fourth way as well, but one with limited utility. You can edit the JSON in an offline text editor, or some programming developer tool that color codes various features. This would be useful, for example, in cutting and pasting significant amounts of code between JSON files or for mass searching and replacing of properties or names. You can get access to the JSON in two ways. First, you can unzip the .vtt file using a zip extractor; the JSON file will be extracted into your current directory. Alternatively, if the game is already loaded into a room, you can dynamically extract the JSON from the room using `curl`:
```
    curl https://virtualtabletop.io/state/fpxb > ~/json.txt
```
where `fpxb` is the room ID. After editing, you can return it to the room using
```
    curl -X PUT -H "Content-Type: application/json" --data-binary "$(<json.txt)" https://virtualtabletop.io/state/fpxb
```
(Note that if you use `curl`, you have to save the room in order to have your changes to the JSON persisted.)

</details>

<details>
<summary>How do I upload and edit cards?</summary>

If you have a deck from PCIO, you can import the PCIO file into VirtualTabletop.io and edit it from there.

To upload card decks in VirtualTabletop.io, first add an empty card holder widget (the middle one in the first column). Then go to the edit mode by clicking the blue and white icon on the main toolbar that looks like a pencil on paper. Click on the circle with two overlapping rectangles and the number 0 in it (representing a deck with 0 cards). In the edit widget menu that appears, you can then click on the button that says "Upload Card Image(s)." From here, you can bulk upload multiple images that you want to appear on the faces of your cards. After upload, you can see each card listed and can adjust the number of each type of cards individually in the "Count" column, or by pressing the "All -1" or "All +1" buttons towards the bottom of the screen.  To edit the back image of the card, the sizes of the cards, or to add any text to the cards, click on the "Advanced: manually edit JSON" button at the bottom of the screen (you can also do this by using the Ctrl-J JSON editor). Don't forget to click on "Update" to save your changes.

</details>

<details>
<summary>Any additional tips from the pros?</summary>

Save often! Create a new variant after making significant changes. That way you have something to go back to if everything gets messed up. Also, download a personal copy of the .vtt file just as often.

If you need help and post a question in Discord, share a link to a room, but not the room you are actually working in. Have a spare, second room available for people to come in and tinker with your problem.

Also, when asking for help in Discord, it's okay to ask "can I do x?" But it is better to explain what you are trying to accomplish and then ask about how to do something. The more experienced room creators may have an alternative solution that you weren't thinking about and explaining the background will help with that thought process.

</details>

<details>
<summary>Can I make a game for the public library?</summary>

Yes! Read the [[Public Library Guidelines]]. Post any questions or links to games you want comments about in the #public-library channel on Discord.

</details>

<details>
<summary>My game isn't for the public library but I still want to share it. How can I do that?</summary>

Post the room or .vtt file in the #sharing-games channel on Discord.

</details>

<details>
<summary>I was creating a game in a PR-test room that was closed. Can I recover it?</summary>

If the PR was merged your room should be transferred to https: //virtualtabletop.io/PR(NUMBER)-(OLD ROOM NAME).

The (NUMBER) should not contain a #.

To search for old pull requests go to the "Pull Requests" tab and remove the "is:open" tag from the search bar.

</details>

## Helping

<details>
<summary>What areas can I help in?</summary>

Probably more than anything else, right now we need help with the **user interface**. If you want to help, let us know in the #general channel in Discord.

If you can **program in JavaScript** and want to help write code to address issues posted on GitHub, go ahead and start coding. We need people who want to focus on client-side issues and server-side issues, although most are client-side.

Even if you don't know JavaScript, you can help by **joining GitHub and reviewing and commenting** on issues (highlighting bugs or requested features) and pull requests (used to make changes to the code).

**Report any bugs** you find. It's best to do that by creating an issue in GitHub, but even if you haven't joined GitHub, you can report in any appropriate channel in Discord.

Please take a look at [this section](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Use-of-GitHub) for some basic information on how we use GitHub, including a link to a video on how to create a Pull Request.

We need people to help **write tutorials**.  If you had to figure something out on your own and you did, then turn that into a tutorial. Contact us on the #tutorials channel in Discord for advice and support.

We also need people to **edit the wikis**. There are many things we would like to cross-reference, but just haven't had the time yet. Let us know on the #wiki channel if you want to help.

We are always looking to **expand our public library**. Build a game that meets those criteria and submit it.  We also have a "Dev Game Night" (night being relative to where you are since our users are located all around the globe) where we play public library games and try to make them better.  Join in on one of those (see the #dev-game-night channel in Discord).

We also have **meetings about once a week** to discuss the project. Look in the #meetings room for details and feel free to join us.

</details>

