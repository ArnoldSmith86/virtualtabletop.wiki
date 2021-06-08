VTT offers the following widgets (in alphabetical order):

* [BasicWidget](#basicwidget)
* [Button](#button)
* [Canvas](#canvas) - still in draft
* [Card](#card)
* [Deck](#deck)
* [Holder](#holder)
* [Label](#label)
* [Pile](#pile)
* [Spinner](#spinner)
* [Timer](#timer)

See the [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#Overview) page for more details.

## Introduction to Widgets

VTT uses _widgets_ as a visual representation of objects you need for playing a particular game. To better illustrate their usage, it's helpful to consider typical pieces you find in a game box:

* Boards. A board is typically represented as a _BasicWidget_ as it's mostly just a background image. Many boards have designated areas to place cards on. Represent these areas with _Holders_, which are drop-zones that automatically align cards dragged onto them. They can be configured with a background image, but also be made transparent or invisible as needed.

* Tokens (e.g. "flat" game pieces made out of cardboard or plastic). A token is typically represented as a _BasicWidget_ or a _Card_. Use _BasicWidgets_ if all you need is to display an image and/or text. Use _Cards_ when you need the tokens to be stackable in a pile, so players can see how many are stacked together and move them as a group.

* Writeable objects (e.g. paper/cardboard with blank areas to write on). A writeable object is typically represented by a _Label_ because this widget type allows players to write and update the label text.

* 3D objects (e.g. meeples, chess pieces, etc.). A 3D object is typically represented as a _BasicWidget_, a _Card_ or a _Holder_. Use _Cards_ when you need the object to be stackable in a pile, so players can see how many are stacked together and move them as a group. Use a _Holder_ when you need the object to have one or more "slots" where other game pieces can be placed in or taken out (e.g. a card holder).

* Randomizer objects (e.g. dice, spin wheels, "tossable" figures, etc.). Anything that is used to determine a random value is typically represented as a _Spinner_ or a _Card_. Use _Cards_ if you need the object to be stackable in a pile, so players can see how many are stacked together and move them as a group. Note that _Cards_ in VTT can have more than two sides/faces, so a typical die could be represented by a 6-sided _Card_ which can be flipped to a random side using _Buttons_.

* Cards are typically represented by _Cards_. However, you may want to look at the other widget types to see which type is most appropriate for your game.

Note that _Cards_ are related to two other widget types:
* **Pile**. A _Pile_ represents a momentary group of stacked _Cards_ and is visually represented by a circular handle displaying the amount of _Cards_ contained. The handle can be used to move the cards as a group. Clicking on the handle also allows players to shuffle or flip the _Cards_ within the _Pile_.
* **Deck**. In contrast to _Piles_, a _Deck_ doesn't "contain" _Cards_, it "defines" them. Think of _Cards_ as blank pieces of cardboard. The _Deck_ defines what image is shown on the card sides and how many cards of the same type should exist in the game. A standard deck with 52 playing cards has 52 individual card definitions, but many game boxes come with multiple cards of identical look, and that's where _Deck_ definitions become useful.

Last but not least, VTT offers **Button** widgets which can be configured to execute one or more actions, such as moving _Cards_ or updating a _Label_.

## BasicWidget
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#basicWidget) for now

## Button
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#button) for now

## Card
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#card) for now

## Deck
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#deck) for now

## Holder
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#holder) for now

## Label
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#label) for now

## Pile
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#pile) for now

## Spinner
see [Widget Properties](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Widget-Properties#spinner) for now