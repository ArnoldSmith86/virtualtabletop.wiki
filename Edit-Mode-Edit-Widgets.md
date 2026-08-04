The Edit Widgets button is the top button of the Edit Mode Menu (right sidebar). It is where decks and cards are built and where a widget's properties can be changed without editing JSON directly.

![Menu1](https://github.com/ArnoldSmith86/virtualtabletop/assets/76912527/367ef59d-2e26-4b52-8888-13cd49f32e9d) Operates in two different modes:
1. When no widgets are selected. Select one of the radio button options to either generate a custom deck of cards by choosing suits and properties or by uploading individual images, groups of images, or tiles of images. After following the prompts, the deck will be added to the room (but not placed into a holder). You can also select the number of each type of card to immediately add to the room.
2. When a widget is selected.

   a. If the widget selected is anything but a card or a deck, the Text Area displays a type-aware Properties editor. It groups commonly used settings into sections such as Basic, Content, Appearance, Behavior, links to other widgets, and CSS; use the inputs, checkboxes, sliders, pickers, and drop-downs to change them directly. Less common or custom settings remain available in the Other properties section. The editor also provides controls for assigning a parent widget and for choosing the sources and properties used by `inheritFrom`.

   b. If the widget selected is a card, you see the card properties, which can be changed directly. It also shows information about the card type. There you can immediately add or remove the count of that type of card in the room or click on the edit button below the card to make additional changes to the details from the card's faceTemplate.

   c. If the widget selected is a deck, you see an abbreviated version of the same Properties editor: an **Open deck editor** button at the top, the **Basic** section (position, size and generic settings, as for any other widget), and an **Other properties** section for everything else. The parts of a deck that the [[Deck Editor|Cards-and-Decks#deck-editor]] owns (`cardDefaults`, `cardTypes` and `faceTemplates`) are not listed here — click **Open deck editor** to edit those. Selecting a deck does not open the Deck Editor by itself.

(Note:  Some changes in the deck manager are instant and some require you to push the apply changes button. Instant: adding or removing cards using +/- buttons; card default properties, and card properties if viewing a single card and not the whole deck. Button approval: card layers and edits to cardTypes properties on individual cards.
