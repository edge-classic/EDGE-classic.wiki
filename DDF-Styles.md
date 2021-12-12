Stored in the DDFSTYLE data lump, or the styles.ddf file.

DDFSTYLE allows you to define the background color/image and text font/color/scaling information (and sounds too) for various parts of EDGE-Classic's user interface.

## Commands

Each entry describes a section of the UI and consists of a unique name, enclosed in square brackets, followed by a series of commands that define the "style" to use. To modify one of the default styles EDGE uses you must use the appropriate hard-coded entry name:

`DEFAULT   RTS_MENU   MENU  MAIN_MENU   OPTIONS   GAMEPLAY_OPTIONS   DIALOG   CONSOLE   STATS   AUTOMAP   CHOOSE_EPISODE   CHOOSE_SKILL`

Note that RTS_MENU is limited to allow only the BACKGROUND.???? commands, others like TEXT.???? do not work.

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

</tbody>

</table>

**<font size="+1">TEXT, ALT, TITLE or HELP COMMANDS</font>**

The following is a list of the commands can be used after the ".": i.e. TEXT.FONT:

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
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2021._