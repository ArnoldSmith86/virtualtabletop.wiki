This page holds small CSS snippets that you might find useful when building a game. These snippets should be added under the sidebar menu option for Game Settings --> Global Room CSS. The intent is that they should require minimal modification to be used and should include an image or video of what the css does.

### [[Shaking dice|Useful-global-css-snippets#shaking-dice-1]]


## Shaking dice

https://github.com/user-attachments/assets/5d89fe57-05a3-4f46-adb5-11ff1c7eeb3f

Use this with a button that has a DELAY that adds the "mixing" class to the dice and then removes the class. Dice in VTT already have a "shaking" class that is used when they are clicked so that functionality should be retained.

CSS:

```
/* Dice shaking */

@property --dx {
  syntax: "<length>";
  inherits: true;
  initial-value: 0px;
}
@property --dy {
  syntax: "<length>";
  inherits: true;
  initial-value: 0px;
}

.mixing {
  --dx: 0px;
  --dy: 0px;

  margin-left: var(--dx);
  margin-top:  var(--dy);

  animation: diceMix 2s ease-out forwards;
  will-change: margin-left, margin-top;
}

.mixing:nth-child(odd)  { animation-delay: 0.06s; }
.mixing:nth-child(3n)   { animation-delay: 0.12s; }

@keyframes diceMix {
  0%   { --dx: 0px;   --dy: 0px; }
  10%  { --dx: -25px; --dy:  20px; }
  20%  { --dx:  25px; --dy: -25px; }
  35%  { --dx: -18px; --dy: -12px; }
  50%  { --dx:  15px; --dy:  15px; }
  65%  { --dx: -10px; --dy:  10px; }
  80%  { --dx:  8px;  --dy: -8px; }
  90%  { --dx: 4px;   --dy: 2px; }
  100% { --dx: 0px;   --dy: 0px; }
}
```

clickRoutine:
```
   {
      "func": "SELECT",
      "type": "dice",
      "property": "id",
      "relation": "!=",
      "value": null
    },
    {
      "func": "CLICK"
    },
    {
      "func": "SET",
      "property": "classes",
      "value": "shaking mixing"
    },
    {
      "func": "SET",
      "collection": "thisButton",
      "property": "clickable",
      "value": false
    },
    {
      "func": "DELAY",
      "milliseconds": 1000
    },
    {
      "func": "SET",
      "property": "classes",
      "value": "shaking"
    },
    {
      "func": "SET",
      "collection": "thisButton",
      "property": "clickable",
      "value": true
    }
```
