There are several different fonts supported directly in VTT. A given text property cannot mix elements from more than one of these fonts.  The default font is Roboto. 

There are several fonts available for display of regular alphabetic characters.  All of the following are from the Google family of fonts, except for Handwriting.
* [Roboto](#roboto)
* [Handwriting](#handwriting)
* [Condensed](#condensed)
* [Serif](#serif)
* [Fantasy](#fantasy)
* [Gothic](#gothic)
* [Horror](#horror)
* [Tech](#tech)

The second group of fonts provide symbols designed specifically for use in VTT as well as the Google Material Icon font set. Note that (as stated in the general comment above) it is not possible to combine regular text with a VTT-Symbol or Material Icon.
* [VTT-Symbols](#vtt-symbols)
* [Material Icon](#material-icon)

The third group of fonts are web-based fonts implemented through a css style-sheet using `@font-face`.
* [@font-face](#font-face)

If a user declares an unlisted font, for example Arial, in the css of a widget, that font will display for a user if it is available for use in that user's browser. The only way to be sure to provide a consistent experience across a multitude of devices is to use one of the fonts listed above. Even then, room designers should keep in mind that smaller displays such as tablets and phones may have a different appearance depending on how the css on a widget is structured.

## Roboto

The default font in VTT is Google's Roboto. Within Roboto, the following options are available. The default is Regular. For more information about this font, see https://fonts.google.com/specimen/Roboto.

|Name|Font-Weight|Font-Style|
| -------- | ------------ | ----------- |
|Black|900|Normal|
|BlackItalic|900|Italic
|Bold|Bold|Normal|
|BoldItalic|Bold|Italic|
|Italic|Normal|Italic|
|Light|300|Normal|
|LightItalic|300|Normal|
|Medium|500|Normal|
|MediumItalic|500|Italic|
|Regular|Normal|Normal|
|Thin|100|Normal|
|ThinItalic|100|Italic|

To use a Roboto font style other than regular, specify the font-weight or font-style in CSS.  For example, to use BlackItalic:

`"css":"font-weight:900; font-style:italic"`

## Handwriting
VTT offers two less formal styles called handwriting and handwriting_casual. Both fonts have been created by a user of VTT and made available for use on VTT. To use a handwriting custom font, specify the font name in the `classes` property.  For example:

`"classes":"handwriting_font"` or ` "classes":"handwriting_casual_font"`

Because css properties of parents are passed on to the child, all child widgets of a widget will use the same font. To restore a child widget to the Roboto font, use the following:

`"classes":"standard_font"`

## Condensed

This is based on the Google Roboto font, but the kerning between characters is more condensed.  Use it by including the following line in the appropriate widget: `"classes":"condensed_font"`. Similar to Roboto, VTT offers this font in bold, bolditalic, italic, lightitalic, light, and regular styles.

## Serif

This is based on the Google Neuton font.  Use it by including the following line in the appropriate widget: `"classes":"serif_font"`. Similar to Roboto, VTT offers this font in bold, italic, and regular styles.

## Fantasy

This is based on the Google Bokor font.  Use it by including the following line in the appropriate widget: `"classes":"fantasy_font"`.

## Gothic

This is based on the Google Matamorphous font.  Use it by including the following line in the appropriate widget: `"classes":"gothic_font"`.

## Horror

This is based on the Google Creepster font.  Use it by including the following line in the appropriate widget: `"classes":"horror_font"`.

## Tech

This is based on the Google Gugi font.  Use it by including the following line in the appropriate widget: `"classes":"tech_font"`.

## VTT-Symbols

About 200 glyphs have been incorporated into a special font with icons specifically tailored for use on VTT as either icon fonts or SVGs. To use these fonts, add a `classes` property or a `font-family` parameter as follows:

`"classes":"symbols"` or `"css":"font-family:VTT-Symbols" `

To see examples of what each symbol looks like, go to [https://virtualtabletop.io/Symbols](https://virtualtabletop.io/Symbols). Once the font has been activated, the text property of the widget should be changed to the liga shorthand for the symbol according to the following list. Items listed in parenthesis are alternate liga for the same icon:

* +0 (add_circle_hollow)
* +O (add_circle)
* +[] (add_square)
* +(add)
* v- (arrow_down)
* <- (←) (arrow_left)
* -> (→) (arrow_right)
* ^- (arrow_up)
* book (book_closed)
* book_open
* book_open_lines
* book_page
* card_0
* card_1
* card_2
* card_3
* card_4
* card_5
* card_6
* card_7
* card_8
* card_9
* card_10
* card_10plus
* card_A
* card_add (+card)
* card_B
* card_!
* card_C
* card_clubs
* card_D
* card_diamonds
* card_E
* card_= (card_equal)
* card_F
* card_G
* card_H
* card_hand
* card_hearts
* card_horizontal
* card_I
* card_J
* card_K
* card_L
* card_M
* card_N
* card_not_equal
* card_O
* card_P
* card_Q
* card_R
* card_remove (-card)
* card_S
* card_spades
* card_T
* card_U
* card_V
* card_W
* card_X
* card_Y
* card_Z
* card
* cards
* chair
* check
* check_double (double_check)
* check_round_hollow
* check_round
* chair_square
* circle_hollow
* circle (cylinder)
* close_circle_hollow (cancel_circle_hollow)
* close_circle (cancel_circle)
* close_square (cancel_square)
* close (cancel)
* clubs
* coin_3d
* collection
* color (palette)
* copy_clipboard
* cube_3d
* cylinder_3d
* deal_face_down
* deal_face_up
* deck_add (+deck)
* deck_remove (-deck)
* deck
* delete
* diamonds
* die_add (+die)
* die_face_1
* die_face_2
* die_face_3
* die_face_4
* die_face_5
* die_face_6
* die_face_7
* die_face_8
* die_face_9
* die_remove (-die)
* die
* discard
* download
* edit_mode
* edit (pencil)
* enter_fullscreen (fullscreen) (+fullscreen)
* exit_fullscreen (-fullscreen)
* face (player_face)
* flip_face_down
* flip_face_up
* functions (function)
* grid
* group (team)
* hand_back (hand)
* hand_front
* hearts
* height
* help_circle_hollow
* help_circle (help)
* help_square
* hex_grid_horizontal
* hex_grid_vertical
* hexagon_horizontal (hexagon)
* hexagon_vertical
* hide_side_bar
* holder_add (+holder)
* holder_hand
* holder_remove (-holder)
* holder
* house_3d
* house
* import_room
* library
* link
* location_pin
* location_target (location)
* locked
* magic (auto_awesome)
* magic_settings (auto_settings)
* map
* meeple_3d
* meeple
* nolock (lock\)
* paw_print (track)
* pawn
* people (couple)
* person_circle
* person_square
* person
* pile_cards
* pile_widgets
* pile
* play_arrow
* play_pause
* poker_chip
* property_add (+property)
* property_off (property\)
* property_remove (-property)
* property
* recall_dice
* recall_dice_right
* recall (recall_cards)
* recall_right (recall_cards to the right)
* redo
* reload
* remove_circle_hollow
* remove_circle
* remove_square
* remove
* restart
* rotate_card_down_ccw (rotate_card_down_acw)
* rotate_card_down_cw
* rotate_card_left_ccw (rotate_card_left_acw)
* rotate_card_left_cw
* rotate_card_right_ccw (rotate_card_right_acw)
* rotate_card_right_cw
* rotate_card_up_ccw (rotate_card_up_acw)
* rotate_card_up_cw
* rotate_left (rotate_cw)
* rotate_clockwise (rotate_right)
* rotate_ccw (rotate_acw) (rotate_counterclockwise) (rotate_anticlockwise)
* routine_add (+routine)
* routine_remove (-routine)
* routine
* sand_timer
* save
* scoreboard
* screen_change
* screen
* seat
* shuffle
* skip_next (next_turn)
* skip_previous (previous_turn)
* sort_ascending
* sort_descending
* spades
* square (cube)
* square (cube)
* subproperty_add (+subproperty)
* subproperty_remove (-subproperty)
* subproperty
* tag
* thumbs_down
* thumbs_up
* time
* timer
* to_bottom
* to_top
* trash
* triangle
* triangle_hollow
* tutorial
* undo
* unlocked (unlock)
* up_one_level
* upload
* users_settings
* village_3d
* village
* visibility_off (visibility\)
* visibility
* volume_down (volume-)
* volume_off (volume\)
* volume_up (volume+)
* vtt_logo
* warning
* widget_add (+widget)
* widget_remove (-widget)
* widget
* width
* zoom_in
* zoom_out

Although it is not possible to combine regular text with one of these symbols in the same widget, there is a workaround using SVGs. Each of the symbols is also represented as an SVG that works with `svgReplaces` (using "currentColor" as the color to be replaced).  You can access the SVG as follows: `"image": "i/icons/zoom_out.svg"`. For example, you can create a button with the number 2 and the 3d meeple using the following:

```JS
{
  "type": "button",
  "id": "button",
  "width": 60,
  "height": 50,
  "color": "white",
  "css": "padding-bottom:31px;font-size:25px;text-align:left;background-position:25px;background-size:40%",
  "image": "i/icons/meeple_3d.svg",
  "svgReplaces": {
    "currentColor": "color"
  },
  "text": "       2"
}
```
For an explanation of how to edit the VTT-Symbols font, see [Internals Overview](https://github.com/ArnoldSmith86/virtualtabletop/wiki/Internals).

## Material Icon

Hundreds more glyphs are available through Google's Material Icon font.  To use these fonts, add a `classes` property as follows:

`"classes":"material-icons"`

This is the equivalent of the "filled" style. You can also use the other styles. Instead of "material-icons", you can also use "material-icons-outline", "material-icons-round", "material-icons-sharp", and "material-icons-twotone".

Once the font has been activated, the text property of the widget should be changed to the name of the icon as it appears on https://fonts.google.com/icons?icon.set=Material+Icons. There are too many to list here, but you should use all lowercase letters and if the name of the icon is more than one word, use an underscore, just like is used in the VTT-Symbols font.

On the Google page, you will also options to view Material Symbols. These are a newer version of Material Icons and there is not perfect overlap between the two groups.  VTT does not natively support Material Symbols but you could also download the icons you need as SVGs and just upload it to your room as an image.

## @font-face

Google has over 1,000 fonts available under a free-to-use license.  Other fonts are also widely available.  To use those, you only need to use the following css techniques as well either have access to the font file or know the URL address where the font is available.  For public library games, all fonts must be incorporated as assets on the server and external URL links are not allowed.

To put a font in your room, use the following css syntax:

```JS
"css": {
    "default": {
      "font-family": "hurricane"   
    },
    "@font-face": {
      "font-family": "hurricane",
      "src": "url(https://fonts.gstatic.com/s/hurricane/v3/pe0sMIuULZxTolZ5YldCBfe_.woff2) format('woff2')"
    }
  },
```
Alternatively, you can use `"src": "url(/assets/-2087183141_373892)"`. To get the "asset" URL, upload the font file using the "Upload Token" link from the Add Widget menu or upload it as an `image` to any widget type that supports images.  That will upload the file and give you the link. For public library games, you must use this method to avoid the external link.

To find and use a Google font, go to https://fonts.google.com.  Browse for the font you want and click on it.  When looking at the various styles offered, you can download the entire font family by clicking the "Download family" button at the top right of the page.  That is a compressed version of the file you would upload as described in the previous paragraph.  Or to just use the web-based version of the font, press the "+ Select this style button".  Then click on the button in the far right upper portion of your screen that is 3 squares and a plus sign. Once that side window opens, copy the link the appears after <link href=.  Copy the complete URL that appears between the quotation marks (it will likely start with "http://fonts" and end with "swap").  For example, if you were looking for the hurricane font, you would find and copy "https://fonts.googleapis.com/css2?family=Hurricane&display=swap".  Paste that link into a new browser window.  Then look around to find the appropriate "src" link to use in VTT.  Note, you will probably need to use the "latin" variation and not "latin-ext".