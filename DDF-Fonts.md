Stored in the DDFFONT data lump, or the fonts.ddf file.

DDFFONT allows you to define fonts (the set of character images for drawing text).

Names should be descriptive of what the font is and/or when it is used.

## Commands

The commands used for font entries are as follows:


<TABLE BORDER=1 CELLSPACING=0 CELLPADDING=2>
<TR><TH>COMMAND</TH><TH>TYPE</TH><TH>DESCRIPTION</TH></TR>

<TR><TD>TYPE</TD><TD>[string]</TD><TD>
PATCH is the only type so far.
<!-- IMAGE: takes an image and assumes each char is 16x16? --></TD></TR>

<TR><TD>PATCHES</TD><TD>[string]</TD><TD>
What patch will be used for a character or range of characters. Put a character in "" quotes or use : for a range of characters e.g. FONTP33("!") or FONTP65("A":"Z")</TD></TR>

<TR><TD>MISSING_PATCH</TD><TD>[string]</TD><TD>
Optional. The patch to be used when we're missing a character. </td></tr>

</TABLE>

## Examples 

The following is an example of a complete font entry:

    [FOO]
    TYPE=PATCH;   // PATCH is the only type so far
    PATCHES=FONTP33("!"),  // put a character in "" quotes
            FONTP65("A":"Z");   // use : for a range of characters
    MISSING_PATCH=FONTP00;

Where the FONTPxx names above are the patch names.  For ranges it is the first patch, and should end with digits in order for EDGE to work out the other patches properly (FONTP66 will be "B", etc). The missing patch is optional.  Having a patch for a space (" ") is also optional.
\
\
\
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2021._