# Fonts

There are several different fonts supported directly in VTT. A given text property cannot mix elements from more than one of these fonts.  The default font is Roboto. 

There are several fonts available for display of regular alphabetic characters.  All of the following are from the Google family of fonts, except for Handwriting. To use these fonts, change the "classes" property to one of the categories below.
* [Roboto](#roboto)
* [Handwriting](#handwriting)
* [Condensed](#condensed)
* [Serif](#serif)
* [Fantasy](#fantasy)
* [Gothic](#gothic)
* [Horror](#horror)
* [Tech](#tech)

Another group of fonts are web-based fonts implemented through a css style-sheet using `@font-face`.
* [@font-face](#font-face)

If a user declares an unlisted font, for example Arial, in the css of a widget, that font will display for a user if it is available for use in that user's browser. The only way to be sure to provide a consistent experience across a multitude of devices is to use one of the VTT defined fonts or import a font using @font-face. Even then, room designers should keep in mind that smaller displays such as tablets and phones may have a different appearance depending on how the css on a widget is structured.

## Roboto

The default font in VTT is Google's Roboto. No "classes" property needs to be set. If you simply delete any font-related "classes" property, Roboto will be applied by default, But if you need to change it back programmatically, use `"classes":"standard_font"`. Because css properties of parents are passed on to the child, all child widgets of a widget will use the same font. To restore a child widget to the Roboto font, also use `"classes":"standard_font"`.

Within Roboto, the following options are available. The default is Regular. For more information about this font, see https://fonts.google.com/specimen/Roboto.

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

`"classes":"handwriting_font"` or ` "classes":"handwriting_casual_font"`

VTT offers two less formal styles called handwriting and handwriting_casual. Both fonts have been created by a user of VTT and made available for use on VTT. To use a handwriting custom font, specify the font name in the `classes` property.  For example:

## Condensed

`"classes":"condensed_font"`

This is based on the Google Roboto font, but the kerning between characters is more condensed. Similar to Roboto, VTT offers this font in bold, bolditalic, italic, lightitalic, light, and regular styles.

## Serif

`"classes":"serif_font"`

This is based on the Google Neuton font. Similar to Roboto, VTT offers this font in bold, italic, and regular styles.

## Fantasy

`"classes":"fantasy_font"`

This is based on the Google Bokor font. No customization is available. 

## Gothic

`"classes":"gothic_font"`

This is based on the Google Matamorphous font. No customization is available.

## Horror

`"classes":"horror_font"`

This is based on the Google Creepster font. No customization is available.

## Tech

`"classes":"tech_font"`

This is based on the Google Gugi font. No customization is available.

## @font-face

Google has over 1,000 fonts available under free-to-use licenses.  Other fonts are also widely available.  To use those, you only need to use the following css techniques as well as either have access to the font file or know the URL address where the font is available.  For public library games, all fonts must be incorporated as assets on the server and external URL links are not allowed.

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

To find and use a Google font, go to https://fonts.google.com.  Browse for the font you want and click on it.  When looking at the various styles offered, you can download the entire font family by clicking the "Download family" button at the top right of the page.  That is a compressed version of the file you would upload as described in the previous paragraph.  Or to just use the web-based version of the font, press the "+ Select this style button".  Then click on the button in the far right upper portion of your screen that is 3 squares and a plus sign. Once that side window opens, copy the link the appears after `<link href=`.  Copy the complete URL that appears between the quotation marks (it will likely start with "http://fonts" and end with "swap").  For example, if you were looking for the hurricane font, you would find and copy "https://fonts.googleapis.com/css2?family=Hurricane&display=swap".  Paste that link into a new browser window.  Then look around to find the appropriate "src" link to use in VTT.  Note, you will probably need to use the "latin" variation and not "latin-ext".

# Symbols

In addition to fonts, VTT also provides easy access to thousands of symbols. Some symbols can be added in the "text" property and others are added in the "image" property.

## Searching for Symbols

Both the symbol picker overlay and the icon picker in the properties sidebar use the same search. Every symbol carries a set of tags describing what it actually shows, so an icon can be found by what it depicts and not only by its file name: `first aid`, `cthulhu`, `trick taking` and `oktoberfest` all give sensible results even though nothing is named that way. Hovering a symbol shows the tags it is known by.

A few things are worth knowing about how a search term is matched:

* It matches **the beginning of a word of the name** - typing `swor` already fills the picker with swords - and **a whole word of a tag**, so `bear` finds bears and bear traps but not a razor tagged "beard" or a compass tagged "bearing".
* Singular and plural both work (`horses` finds the horse icons, `knives` the knife ones), accents are dropped (`épée` searches for `epee`), and British and American spellings find each other (`defence` finds everything tagged `defense`, `saber` finds `lorc/crossed-sabres`).
* Results are ranked: symbols actually named what you typed come before symbols that are only tagged with it, so `dragon` leads with the dragons rather than with the dragonfly. The symbol whose name is *exactly* what you typed leads them all, in whichever number or spelling you typed it, so `soul` and `souls` both start with `delapouite/soul` and not with `delapouite/soul-vessel`.
* If nothing matches that way - a half typed word such as `cthulh`, or a pasted emoji - the search falls back to matching anywhere in the name and the tags. When that finds nothing either, the picker says so instead of showing everything.

The sidebar icon picker shows the first 100 matches and says how many there are in total ("393 icons match, showing the first 100"), so add a second word to narrow the search down if what you want is not among them.

The sidebar picker's **Browse more...** button, below the icon list, opens the fullscreen symbol picker on what you were already looking at: the search term and the **Libraries:** checkboxes are carried over, so nothing has to be typed twice and the big picker can no longer answer a search with icons from libraries that were switched off. The term arrives selected, so typing another search replaces it right away.

The picker then says how far the list is narrowed down in a status line under its search field - `32 of 13361 icons match "dragon"`, or `304 of 13361 icons from 4 of 5 libraries match "flag"` when libraries came over as well - with a **Show all icons** button next to it that drops both filters at once. The line is only there while something is filtered. A search hides the category headings, because it ranks its matches across the whole list; a library filter leaves the list in its own order and keeps the headings of the sections it did not empty.

Opened from an image property, the picker is worded for images throughout: **Pick image**, and "29 of 6095 images match ...".

## Skin Tones

The picker lists one entry per emoji, but the people, hands and couples among them also exist in the five Unicode skin tones. Those are marked with a small **blue corner triangle**, both in the fullscreen symbol picker and on the icon chips of the properties sidebar and the deck editor.

Clicking a marked icon opens a flyout with that emoji's complete set and does nothing else - it does not pick the icon and does not close the picker. Clicking a tone in the flyout is what picks one. The flyout shows a row of five tones for a single person (👍 → 👍🏻 👍🏼 👍🏽 👍🏾 👍🏿), or the full 5x5 matrix where two people can be toned separately (the couples, the kiss, people holding hands and the handshake). It also has a **No tone** cell for the plain yellow form, which is how a tone is taken back off again. An icon that already carries a tone opens the same flyout with its own cell marked, so a tone can be changed as well as chosen. The flyout is dismissed by clicking its icon again, by clicking anywhere else, by pressing Escape, or by scrolling the list it hangs off.

Once a search has narrowed the result down far enough, the tones are shown in the list itself instead, right behind the icon they belong to: searching `thumbs` lists the three thumb emoji and their five tones each, `handshake` the whole matrix. There is then no corner marker and no flyout - every icon of the list is picked by a single click like any other. The limit is 50 icons in the symbol picker overlay and the usual 100 in the sidebar and deck editor pickers.

Material Symbols already have separate outlined and filled entries in the list and deliberately get no flyout.

## Symbols as Text

To add a symbol as text, change the "classes" property to one of the categories below. Once the "classes" property is set, put the cursor on the "text" property. A "pick an asset from the symbol picker" button will appear at the top of the JSON Editor buttons. Click that and you can view icons by category or search as described in [Searching for Symbols](#searching-for-symbols). Note that as stated above, it is not possible to combine regular text with a symbol font, or symbols from different fonts. 

### VTT-Symbols

`"classes":"symbols"` or `"css":"font-family:VTT-Symbols"`

About 200 glyphs have been incorporated into a special font with icons specifically tailored for use on VTT as either icon fonts or SVGs. To use these fonts, add a `classes` property or a `font-family` parameter as follows:

Although it is not possible to combine regular text with one of these symbols in the same widget, there is a workaround using SVGs. For example, you can create a button with the number 2 and the 3d meeple using the following:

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
For an explanation of how to edit the VTT-Symbols font, see [[Internals Overview|Internals]].

### Material Symbols

- Filled: `"classes":"material-symbols"` or `"css":"font-family:Material Symbols"`
- Not Filled: `"classes":"material-symbols-nofill"` or `"css":"font-family:Material Symbols NoFill"`

Nearly 4,000 more glyphs are available through Google's Material Symbols font. VTT uses a subset of the font that limits css customization. According to Google document, you can change aspects of the font through `"font-variation-settings": "'FILL' 1, 'wght' 400, 'GRAD' 0, 'opsz' 24"`. However, that is not possible on VTT. The only options are for filled or not filled as specified in the "classes" property. When using the symbol picker, you are shown both filled and not filled versions. The version you choose in the picker overlay will automatically update the "classes" property as appropriate.

### Noto Emoji

`"classes": "emoji-monochrome"`or `"css":"font-family:Noto Emoji"`

About 1,900 monochrome emojis are available for selection. If you use emojis, remember that each operating system and/or browser may display the emoji slightly differently.

## Symbols as Images

To add a symbol as an image, put the cursor on the "image" property. A "pick an asset from the symbol picker" button will appear at the top of the JSON Editor buttons. Click that and you can view icons by category or search as described in [Searching for Symbols](#searching-for-symbols). You can combine symbols from images with regular text or symbols from text on the same widget.

### VTT Symbols

These are the same glyphs that are available as text, but these are in an SVG format. Each of the symbols works with `svgReplaces` (using "currentColor" as the color to be replaced). Although you can use these as images, they are not available in the symbol picker overlay, so you must manually enter the URL in the image property. For example: `"image":"i/icons/meeple_3d.svg"`. You can get the name of the symbol by looking at the font version of it as described above or by looking in https://github.com/ArnoldSmith86/virtualtabletop/tree/main/assets/icons.

### Game-Icons.Net

Over 4,100 SVGs from https://game-icons.net/ are available for insertion. These work with `svgReplaces`. Try using "#000" as the color to be replaced. That should work for most of them, but if not, open the SVG file in a text editor and see what the default value is.

### Noto Emoji

These are the same standard emojis as in the text version, except that these are in full color. 