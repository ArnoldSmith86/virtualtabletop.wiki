This page contains a step-by-step demonstration of how to build a basic deck of cards from scratch. Let's assume you want a deck that has 4 solid color background with a shape also representing the color (for color-impaired people). Each color will also have a number from 1 to 4, so this deck will have 16 (4 x 4) cards.

1. On the Add Widget overlay, add a blank deck (the one with a holder and recall button but with no cards in it - middle of the far left column).
2. Open the JSON Editor.
3. Select the deck (use the mouse and F-keys in the room or select the deck in the widget tree).
4. Place your cursor on a line in the JSON in the editor that is not inside of something with brackets. A good place to put it is at the top.
5. Click the blue button "cardDefaults".
6. A new property is created and your cursor is placed there. Enter this a width and height so that it looks like this: 
```
  "cardDefaults": {
    "width": 100,
    "height": 100
  },
```
7. Place your cursor on the "cardTypes" row.
8. Click the blue button "card type template."
9. Change the name of the card to something meaningful like "Blue 1".
10. Change "image" to "text" and enter the number 1 so it looks like this:
```
  "cardTypes": {
    "Blue 1": {
      "text": 1
    }
  },
```
11. In the "faceTemplates" area, there will be two faces to this card. We are going to change what is there.  Face 0 (listed first) is the back of the card. By default, it has an image of a card back on it. We want to make it an image of the VTT logo on a white background.  Make the first face JSON look like this:
```
   {
      "border": 1,
      "radius": 8,
      "objects": [
        {
          "type": "image",
          "x": 0,
          "y": 0,
          "width": 100,
          "height": 100,
          "color": "white",
          "value": "/i/icons/vtt_logo.svg",
          "svgReplaces": {
            "currentColor": "newColor"
          }
        }
      ]
    },
```
12. Because we are using an SVG file that we want to recolor, we put that information on the "cardDefaults." Add this new line there `"newColor": "#1f5ca6"`.
