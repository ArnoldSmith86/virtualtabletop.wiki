Note: this is an old entry. As of March 2023 (PR #1167), a Dice widget type has been added. This should be reviewed and updated or deleted.

Dice can be represented in VTT as Spinners, Cards or BasicWidgets, each having their own merits and drawbacks as described in the following list:

|  #  |                                            Requirement                                            | Spinner  |    Card    | BasicWidget |
| --- | ------------------------------------------------------------------------------------------------- | -------- | ---------- | ----------- |
| 01  | should have various amount of sides/faces (e.g. 6-sided as well as 20-sided)                      | yes      | yes        | yes         |
| 02  | should have individual faces with text and/or images                                              | limited  | yes        | yes         |
| 03  | should allow their "value" (of "active" face) to be read for use in operations                    | yes      | face# only*| yes         |
| 04  | should allow to flip to random side by clicking (simluating rolling dice)                         | yes      | yes        | yes         |
| 05  | should allow to be flipped anywhere on the surface (instead of holder only)                       | yes      | yes        | yes         |
| 06  | should look like regular dice (for look & feel)                                                   | no       | yes        | yes         |
| 07  | should be small (optimized for space)                                                             | no       | yes        | yes         |
| 08  | should allow players to either roll or set dice to specific side (simulating setting dice)        | no       | no         | no          |
| 09  | should allow players to recognize when dice are being flipped by clicking (simulating a "roll")   | yes      | limited    | limited     |
| 10  | should allow to prevent stacking in piles                                                         | yes      | upcoming   | yes         |
| 11  | should allow for stacking (e.g. in order to drag multiple dice to another position)               | upcoming | yes        | upcoming    |

## Dice Cups and Bags
Some games make use of dice cups or bags, which have their own requirements:

Dice Cups
* should allow to toggle their state ("covered" vs "revealed") and visibility of their contained dice for everyone
* should allow players to recognize which state the dice cup is currently in
* should allow to "shake" the contained dice while hiding their active face from everyone
* should allow players to recognize when the dice cup is "shaken"
* should allow individual players (e.g. the "owner") to (temporarily) "peek" into the dice cup
* should allow to be movable (or not) by players

Dice Bags
* should allow to move dice into the bag, thereby hiding them from view and further individual manipulation
* should allow to (randomly) draw dice from the bag, thereby revealing them with a random active face
* should allow to immediately place the drawn dice somewhere (surface/holder)
* should allow to be movable (or not) by players
(to be continued)