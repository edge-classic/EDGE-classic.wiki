Stored in the DDFPLAY data lump, or the playlist.ddf file.

DDFPLAY is used to define music entries in EDGE-Classic. Each entry begins with a unique reference number, in square brackets, and represents a piece of music that can be played at some point in the game. Either during a level, or as one of the intermission or title pieces of music. These entries are then referred to from the other DDF files, such as DDFLEVL/levels.ddf or DDFGAME/game.ddf.

NOTE: When using filenames, directories must be separated by / instead of the \ character which is normally used under Windows. The reason is because the \ character has a special meaning in DDF: it is the escape character, and "\n" is used to put newlines into DDF strings.

## Format

Entries in DDFPLAY have the following format:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<td>

**[ENTRY NUMBER] MUSICINFO=[TYPE]:[FORMAT]:[SONG NAME];**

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

<td>[ENTRY_NUMBER]</td>

<td>A two digit number, used to reference this entry in games.ddf and level.ddf.</td>

</tr>

<tr>

<td>[TYPE]</td>

<td>This can be MIDI, MUS, MP3, OGG, SID, FLAC, M4P, RAD, IMF280, IMF560 or IMF700 <!--, XMP, GME, VGM -->  and should refer to the type of music source that is being used.</td>

</tr>

<tr>

<td>[FORMAT]</td>

<td>If the music is in a wadfile, this must be <b>LUMP</b>. 
<br>If the music is in a pack, this must be <b>PACK</b>.
<br>If the music is a file on the hard drive this must be <b>FILE</b>.
</td>

</tr>

<tr>

<td>[SONG NAME]</td>

<td>Name of the actual file in the wadfile or on the hard drive. Entries with an underscore "_" in **require** quotes around the name (e.g. "D_DEAD").</td>

</tr>

</tbody>

</table>

## Examples

The following are examples of different playlist entries:

    [10] MUSICINFO=MUS:LUMP:"D_DEAD";      // NOTE: names with "_" in them **require** quotes

    [23] MUSICINFO=OGG:FILE:"music/QOTSA/A_Song_for_the_dead.ogg";     

\
\
\
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2024._