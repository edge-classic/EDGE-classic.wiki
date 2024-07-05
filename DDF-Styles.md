Stored in the DDFSTYLE data lump, or the styles.ddf file.

DDFSTYLE allows you to define the background color/image and text font/color/scaling information (and sounds too) for various parts of EDGE-Classic's user interface.

## Commands

Each entry describes a section of the UI and consists of a unique name, enclosed in square brackets, followed by a series of commands that define the "style" to use. To modify one of the default styles EDGE uses you must use the appropriate hard-coded entry name:

`MENU 
MAIN_MENU 
CHOOSE_SKILL 
CHOOSE_EPISODE 
LOAD_MENU 
SAVE_MENU 
OPTIONS 
EXIT_SCREEN 
STATS 
CONSOLE 
INTERLEVEL_TEXT 
CAST_SCREEN 
MESSAGES 
IMPORTANT_MESSAGES 
RTS_TIP 
AUTOMAP 
HOST_NETGAME`

Note that <b>RTS_TIP</b> is limited to allow only the TEXT.FONT command: other stuff like text size, colour etc. depends on the RTS tip slot definition.
<br><br>


**<font size="+1">BACKGROUND COMMANDS</font>**

The following is a list of the commands that are accepted by BACKGROUND:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<th>COMMAND</th>

<th>TYPE</th>

<th>EXPLANATION</th>

</tr>

<tr>

<td>BACKGROUND.COLOUR</td>

<td>[hex]</td>

<td>Specify a colour directly without needing any lumps.  
Example: BACKGROUND.COLOUR = #FF9030; //Orange</td>

</tr>

<tr>

<td>BACKGROUND.IMAGE</td>

<td>[image name]</td>

<td>The image to show behind any text.</td>

</tr>

<tr>

<td>BACKGROUND.TRANSLUCENCY</td>

<td>[percentage]</td>

<td>The percentage of translucency. 0% is invisible, while 100% is visible.</td>

</tr>

<tr>

<td>BACKGROUND.ASPECT</td>

<td>[float]</td>

<td>Adjusts the width of the image. 1 is normal, 0.5 makes for tall and skinny, 2.0 makes for obese.</td>

</tr>

<tr>

<td>BACKGROUND.SCALE</td>

<td>[float]</td>

<td>Stretches or shrinks the total size (width and height) of the image. 1 is normal perspective, 0.5 will make image half normal size. Used when you wish to use a larger and more detailed image than normal DOOM.</td>

</tr>

<TR><TD>SPECIAL</TD><TD>[special]</TD><TD>
A comma separated list of special flags. See below.</td></tr>

</tbody>

</table>

<br><br>

**<font size="+1">TEXT, ALT, TITLE, HELP, HEADER or SELECTED COMMANDS</font>**

The following is a list of the commands that can be used after the ".": i.e. TEXT.FONT:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<th>COMMAND</th>

<th>TYPE</th>

<th>EXPLANATION</th>

</tr>

<tr>

<td>.COLOURMAP</td>

<td>[colourmap]</td>

<td>Used to remap text colours. The value is a reference to an entry in colmap.ddf. Examples: 'TEXT_RED', 'TEXT_LT_BLUE', 'ALLWHITE'.</td>

</tr>

<tr>

<td>.FONT</td>

<td>[font name]</td>

<td>The font(defined in DDFFONTS) to use for the text.</td>

</tr>

<tr>

<td>.TRANSLUCENCY</td>

<td>[percentage]</td>

<td>The percentage of translucency. 0% is invisible, while 100% is visible.</td>

</tr>

<tr>

<td>.ASPECT</td>

<td>[float]</td>

<td>Adjusts the width of the text. 1 is normal, 0.5 makes for tall and skinny, 2.0 makes for obese.</td>

</tr>

<tr>

<td>.SCALE</td>

<td>[float]</td>

<td>Stretches or shrinks the total size (width and height) of the text. 1 is normal perspective, 0.5 will make image half normal size. Used when you wish to use a larger and more detailed image than normal DOOM.</td>

</tr>

<tr><td>.X_OFFSET</td><td>[float]</td><td>
Can be used to offset text-based menus </td></tr>

<tr><td>.Y_OFFSET</td><td>[float]</td><td>
Can be used to offset text-based menus </td></tr>

</tbody>

</table>

<br><br>

**<font size="+1">Specific COMMANDS for Menu items</font>**

The following is a list of the commands can be used to change ECs Menus:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<th>COMMAND</th>

<th>TYPE</th>

<th>EXPLANATION</th>

</tr>

<TR><TD>ENTRY_ALIGNMENT</TD><TD>[string]</TD><TD>
Used to set text/image alignment for menu item names. The value can be: 'LEFT', 'CENTER' or 'RIGHT'.</TD></TR>

<TR><TD>CURSOR.POSITION</TD><TD>[string]</TD><TD>
Used to determine cursor position relative to menu item. The value can be: 'LEFT', 'CENTER', 'RIGHT' or 'BOTH'.<br>
"BOTH" will drawn the cursor in both LEFT/RIGHT positions. Defaults to "LEFT".</TD></TR>

<tr><td>CURSOR.BORDER </td><td>[boolean]</td><td>
Only has an effect when the cursor position is set to CENTER. Will scale up to the dimensions of the tallest menu item. Good for highlights/frames/border style cursors.
</td></tr>

<tr><td>CURSOR.TRANSLUCENCY</td><td>[percentage]</td><td>
The percentage of translucency. 0% is invisible, while 100% is visible.
</td></tr>

<TR><TD>CURSOR.IMAGE</TD><TD>[image name]</TD><TD>
The image to use instead of the default for this menu's cursor.</TD></TR>

<TR><TD>CURSOR.STRING</TD><TD>[string]</TD><TD>
If present, will use these characters from the style's font as the cursor instead of an image.</TD></TR>

<tr><td>CURSOR.SCALING</td><td>[boolean]</td><td>
Will set whether or not the cursor scales proportionally to menu item heights. Defaults to true.
</td></tr>

</tbody>

</table>

<br><br>

**<font size="+1">SPECIALS</font>**

These allow some control over the ways the image is used.

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>
<th>SPECIAL</th>
<th>EXPLANATION</th>
</tr>

<TR><TD>TILED </TD><TD>
Background image should tile (otherwise covers whole area).</TD></TR>

<TR><TD>TILED_NOSCALE</TD><TD>
Background image should tile (1:1 pixels)</TD></TR>

<TR><TD>NO_STRETCH_FULLSCREEN</TD><TD>
Background image will NOT be stretched to fill the screen</TD></TR>

<TR><TD>CURSOR_RIGHT</TD><TD>
Menu cursor will be drawn on the right side of menu entries</TD></TR>

</tbody>

</table>

## Examples

The following is an example of an RTS_MENU style entry:

    [MENU3]  
    BACKGROUND.IMAGE="WNTPSTR2";//background image  
    BACKGROUND.TRANSLUCENCY=100%; //solid image  

    //TITLE controls the question part of the RTS menu  
    TITLE.FONT="DOOM";  
    TITLE.COLOURMAP="TEXT_YELLOW";  
    TITLE.SCALE=1.1; //make the text a bit bigger  

    //TEXT controls the menu options  
    TEXT.FONT="VERDANA";  
    TEXT.COLOURMAP="TEXT_GREEN";  
    TEXT.SCALE=0.9;//make the text a bit smaller  
\
\
\
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2024._