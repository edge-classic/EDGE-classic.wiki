Stored in the DDFFONT data lump, or the fonts.ddf file.

DDFFONT allows you to define fonts (the set of character images for drawing text).

Names should be descriptive of what the font is and/or when it is used.

## Commands

The commands used for font entries are as follows:


<TABLE BORDER=1 CELLSPACING=0 CELLPADDING=2>
<TR><TH>COMMAND</TH><TH>TYPE</TH><TH>DESCRIPTION</TH></TR>

<TR><TD>TYPE</TD><TD>[string]</TD><TD>
PATCH: usual doom style patch font.<br>
IMAGE: an image with a 16x16 ASCII character layout with either a transparent or solid color background.<br>
TRUETYPE: lump with a complete TTF or OTF font.
</TD></TR>

<TR><TD>IMAGE</TD><TD>[string]</TD><TD>
Only used with TYPE=IMAGE. Refers to a DDFIMAGE definition of the image in question. </TD></TR>

<TR><TD>SPACING</TD><TD>[integer]</TD><TD>
Only used with TYPE=IMAGE. Accepts positive or negative values to have fine-grain control over horizontal spacing of letters.</TD></TR>

<TR><TD>PATCHES</TD><TD>[string]</TD><TD>
Only used with TYPE=PATCH. What patch will be used for a character or range of characters. Put a character in "" quotes or use : for a range of characters e.g. FONTP33("!") or FONTP65("A":"Z"). </TD></TR>

<TR><TD>MISSING_PATCH</TD><TD>[string]</TD><TD>
Only used with TYPE=PATCH. Optional. The patch to be used when we're missing a character.</TD></TR>

<TR><TD>TTF</TD><TD>[string]</TD><TD>
Only used with TYPE=TRUETYPE. Refers to a TTF/OTF file or lump. </TD></TR>

<TR><TD>TTF_DEFAULT_SIZE</TD><TD>[number]</TD><TD>
Only used with TYPE=TRUETYPE. Default (scaled to HUD) rendering size for this font. If not provided, a default value of 7 will be used </TD></TR>

<TR><TD>TTF_SMOOTHING</TD><TD>[special]</TD><TD>
Only used with TYPE=TRUETYPE. "ALWAYS", "NEVER", or "ON_DEMAND". Affects behavior of the font when the Smoothing option in the Video Options menu is adjusted. Defaults to "ON_DEMAND". </TD></TR>



</TABLE>

## Examples 

The following is an example of a complete <b>PATCH</b> font entry:

    [FOO]
    TYPE=PATCH;   // PATCH type
    PATCHES=FONTP33("!"),  // put a character in "" quotes
            FONTP65("A":"Z");   // use : for a range of characters
    MISSING_PATCH=FONTP00;

Where the FONTPxx names above are the patch names.  For ranges it is the first patch, and should end with digits in order for EDGE to work out the other patches properly (FONTP66 will be "B", etc). The missing patch is optional.  Having a patch for a space (" ") is also optional.
\
\
\
The following is an example of a complete <b>IMAGE</b> font entry:

    [ENDFONT] //font used for the ENDOOM lump
    TYPE=IMAGE;
    IMAGE="ENDFONT";  //image with a 16x16 ASCII character layout
    SPACING = -3;
\
The following is an example of a complete <b>TRUETYPE</b> font entry:

    [MESSAGE_FONT] 
    TYPE=TRUETYPE;
    TTF=TTFONT03;  //the lumpname of our TrueType font 
    SPACING = -3;  //make the letters bunch up a bit closer 
\
\
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2022._