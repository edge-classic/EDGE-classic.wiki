Stored in the DDFSWTH data lump, or the switch.ddf file.

DDFSWTH allows you to change the animations shown when switches are activated. Each entry consists of a unique name, enclosed in square brackets, plus a series of commands that specify the on and off frames of animation and switching sounds.

Names should be descriptive of the background and switch textures, but are used in the map editor when adding switches to your maps, so should be no longer than 8 characters (without spaces).  

## Commands

The commands used for switch entries are as follows:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<th>COMMAND</th>

<th>TYPE</th>

<th>EXPLANATION</th>

</tr>

<tr>

<td>ON_TEXTURE</td>

<td>[string]</td>

<td>The texture shown when the switch is 'on' -- Refer to name of entry in wadfile.</td>

</tr>

<tr>

<td>OFF_TEXTURE</td>

<td>[string]</td>

<td>The texture shown when the switch is 'off' -- Refer to name of entry in wadfile.</td>

</tr>

<tr>

<td>ON_SOUND</td>

<td>[sound]</td>

<td>The sound the switch makes when switched to the 'on' position -- Refer to entry in sounds.ddf</td>

</tr>

<tr>

<td>OFF_SOUND</td>

<td>[sound]</td>

<td>The sound the switch makes when switched to the 'off' position -- Refer to entry in sounds.ddf</td>

</tr>

<tr>

<td>TIME</td>

<td>[time]</td>

<td>How long the button stays with the ON texture until it changes back to the OFF texture</td>

</tr>

</tbody>

</table>

## Notes

Exit-level switches always use the [SWTCHX] sound regardless of the sounds listed in this file.  

## Examples

The following is an example of complete switch entry:

    [SW1BRCOM]  
    ON_TEXTURE = "SW1BRCOM";  
    OFF_TEXTURE = "SW2BRCOM";  
    ON_SOUND=SWTCHN1;  
    OFF_SOUND=SWTCHN2;  
\
\
\
_DDF docs written by Andy Baker and Ziggy Gnarly, with updates by Andrew Apted, Andy Brewood and Luke Brennan. © EDGE Team, et al. 1998 - 2024._