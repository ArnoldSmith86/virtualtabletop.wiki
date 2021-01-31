Dice can be represented in VTT as Spinners, Cards or BasicWidgets, each having their own merits and drawbacks as described in the following list:

|  #  |                                            Requirement                                            | Spinner |    Card    | BasicWidget |
| --- | ------------------------------------------------------------------------------------------------- | ------- | ---------- | ----------- |
| 01  | should have various amount of sides/faces (e.g. 6-sided as well as 20-sided)                      | yes     | yes        |             |
| 02  | should have individual faces with text and/or images                                              | limited | yes        |             |
| 03  | should allow their "value" (of "active" face) to be read for use in operations                    | yes     | face# only |             |
| 04  | should allow to flip to random side by clicking (simluating rolling dice)                         | yes     | yes        |             |
| 05  | should allow to be flipped anywhere on the surface (instead of holder only)                       | yes     | yes        |             |
| 06  | should look like regular dice (for look & feel)                                                   | no      | yes        |             |
| 07  | should be small (optimized for space)                                                             | no      | yes        |             |
| 08  | should allow to flip to next side by clicking (simulating setting dice)                           | no      | yes        |             |
| 09  | should allow to flip to specific side by clicking (simulating setting dice)                       | no      | no         |             |
| 10  | should allow players to recognize when dice are being flipped by clicking (simulating a "roll")   | yes     | limited    |             |
| 11  | should allow to prevent stacking in piles                                                         | yes     | upcoming   |             |
| 12  | should allow for stacking (in order to drag multiple dice to another position)                    | no      | yes        |             |
| 13  | should allow for dice to be flipped in bulk by clicking (simulating rolling a handful of dice)    | no      | no         |             |
| 14  | should allow to be toggled visible/hidden for all (simulating dice cups)                          | *       | *          |             |
| 15  | should allow to be toggled visible/hidden for other players (simulating "peeking" into dice cups) | *       | *          |             |
| 16  | should allow to be moved into and (randomly) drawn out of a dice bag                              | *       | *          |             |

## Dice Cups and Bags
Some games make use of dice cups or bags, which have their own requirements:

Dice Cups
* should allow to toggle their state ("covered" vs "revealed") and visibility of their contained dice for everyone
* should allow players to recognize which state the dice cup is currently in
* should allow to "shake" the contained dice while hiding their active face from everyone
* should allow players to recognize when the dice cup is "shaken"
* should allow individual players (e.g. the "owner") to (temporarily) "peek" into the dice cup

Dice Bags
* should allow to move dice into the bag, thereby hiding them from view and further individual manipulation
* should allow to (randomly) draw dice from the bag, thereby revealing them with a random active face
* should allow to immediately place the drawn dice somewhere (surface/holder)

(to be continued)