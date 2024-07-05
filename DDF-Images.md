Stored in the DDFIMAGE lump, or in the image.ddf file.

DDFIMAGE allows you to define images to be used in the game, and is mainly useful for using PNG and JPG images inside EDGE-Classic. Once defined here, you can then use this image in all other DDF definitions.

Each entry describes an "image" and consists of an image type and a name separated by a colon (:), enclosed in square brackets, followed by a series of commands that specify additional properties.

NOTE: When using filenames, directories must be separated by / instead of the \ character which is normally used under Windows. The reason is because the \ character has a special meaning in DDF: it is the escape character, and "\n" is used to put newlines into DDF strings.

## Format

IMAGE_DATA entries have the following format:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<td>

**[ENTRY_TYPE:ENTRY_NAME]  
IMAGE_DATA=[IMAGE TYPE]:[FORMAT]:[IMAGE NAME];**

</td>

</tr>

</tbody>

</table>

Where each command is as follows:

<table border="1" cellspacing="0" cellpadding="1">

<tbody>

<tr>

<th>COMMAND</th>

<th>DESCRIPTION</th>

</tr>

<tr>

<td>[ENTRY_TYPE]</td>

<td>This can be either GFX, SPR, TEX or FLAT depending on whether the image is a graphic, a sprite, a texture or a flat.</td>

</tr>

<tr>

<td>[ENTRY_NAME]</td>

<td>The name can be something entirely new e.g. MYJPG01 or it can replace an existing entry e.g. TITLEPIC.</td>

</tr>

<tr>

<td>[IMAGE_TYPE]</td>

<td>This can be either COLOUR, BUILTIN, PACK, FILE, or LUMP. The most useful two are PACK (for images in an .EPK file) and LUMP (for internal wad lump images).</td>

</tr>

<tr>

<td>[FORMAT]</td>

<td>Only used if the image type is LUMP and must be JPG, PNG, TGA or DOOM depending on the image to be used.</td>

</tr>

<tr>

<td>[IMAGE_NAME]</td>

<td>In the case of:  
- LUMP and FILE it's the name of the actual file in the wadfile or on the hard drive.  
- COLOUR it's a hexadecimal value to define an RGB colour.  
- BUILTIN it's a type of lighting.</td>

</tr>

</tbody>

</table>

Here are some examples of IMAGE_DATA entries:  

<table border="1">

<tbody>

<tr>

<td><u>Solid colours</u>

`IMAGE_DATA = **COLOUR**:#FF7F00;`  

</td>

</tr>

<tr>

<td><u>Built-in (only used to create special images for dynamic lighting and shadows)</u>

`IMAGE_DATA = **BUILTIN**:QUADRATIC;`

</td>

</tr>

<tr>

<td><u>Internal/External Images</u>

`IMAGE_DATA = **FILE**:"retex/startan3.png"; //External image file`

`IMAGE_DATA = **LUMP**:[JPG or PNG or TGA]:"JFLOOR48"; //Internal wad lump`

</td>

</tr>

<tr>

<td><u>Internal MD2 Model skin</u>  
Up to nine skins can currently be used (1 to 9). Skins are always type SPR and follow the naming scheme [sprite base name] + "SKN" + [integer] e.g. TROOSKN3 would be the 3rd skin.

    [spr:TROOSKN3]  
    IMAGE_DATA = LUMP:PNG:"TROOSKN3";  
    FIX_TRANS=BLACKEN;  

</td>

</tr>

</tbody>

</table>

**<font size="+1">ADDITIONAL COMMANDS</font>**

The following is a list of additional commands that are accepted by each image entry:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>
<th>COMMAND</th>
<th>TYPE</th>
<th>EXPLANATION</th>
</tr>

<tr>
<td>X_OFFSET</td>
<td>[integer]</td>
<td>The X offset for sprites.</td>
</tr>

<tr>
<td>Y_OFFSET</td>
<td>[integer]</td>
<td>The Y offset for sprites.</td>
</tr>

<tr>
<td>SCALE</td>
<td>[float]</td>
<td>Bigger scale makes the image bigger (cover more space)</td>
</tr>

<tr>
<td>ASPECT</td>
<td>[float]</td>
<td>Bigger aspect makes the image wider (height is unchanged)</td>
</tr>

<tr>
<td>FIX_TRANS</td>
<td>BLACKEN</td>
<td>Ensures that every completely transparent pixel (alpha=0) in the image is black. If you are getting a wierd green/purple/white/blue border around your PNG sprites, this fixes it!</td>
</tr>

<tr>
<td>SPECIAL</td>
<td>[[special]](#special)</td>
<td>A comma separated list of special flags. See below.</td>
</tr>

<TR>
<TD>IS_FONT</TD>
<TD>[bool]</TD>
<TD>Needed when using an image in conjunction with the new IMAGE DDFFONT type. Will automatically set the background to transparent (if it isn't already), as well as apply the required mip/clamping flags to the texture</TD>
</TR>

<TR>
<TD>ROTATE_HUE </TD>
<TD>[integer]</TD>
<TD>Changes the hue of the given image while keeping other values the same. Valid range is -1800 to 1800. Default of 0</TD>
</TR>

<TR>
<TD>BRIGHTNESS </TD>
<TD>[integer]</TD>
<TD>Will affect HSV Saturation and Value color components for the specified image. Valid range is 0 to 255.</TD>
</TR>

<TR>
<TD>SATURATION </TD>
<TD>[integer]</TD>
<TD>Will affect HSV Saturation and Value color components for the specified image. Valid range is 0 to 255.</TD>
</TR>

</tbody>

</table>

<a name="special">**<font size="+1">SPECIALS</font>**</a>

<a name="special">These allow some control over the ways the image is used.</a>

<a name="special">

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<th>SPECIAL</th>

<th>EXPLANATION</th>

</tr>

<tr>

<td>FORCE_PRECACHE &nbsp;</td>
<td>Force pre-cacheing an image into memory. Useful for images used in COAL or RTS.</td>

</tr>

<tr>

<td>CROSSHAIR</td>

<td>For weapon crosshair sprites: center vertically on screen.</td>

</tr>

<tr>

<td>FORCE_NOMIP</td>

<td>Force mipmapping to be disabled. For internal use only.</td>

</tr>

<tr>

<td>FORCE_SMOOTH</td>

<td>Force smoothing to be enabled.</td>

</tr>

<tr>

<td>FORCE_CLAMP</td>

<td>Force clamping (image cannot repeat). Must be used with SkyBoxes to avoid seeing the edgse of the box.</td>

</tr>

<tr>

<td>GRAYSCALE</td>

<td>Will force image (for this definition) to be in grayscale even if the original lump/file isn't.</td>

</tr>

</tbody>

</table>

 </a>

## Examples

The following is an example of a complete image entry:

    //A fairly normal PNG image  
    [gfx:EDGETTL]  
    IMAGE_DATA = LUMP:PNG:"PNG001";  
    FIX_TRANS=BLACKEN;

\
\
\
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2024._