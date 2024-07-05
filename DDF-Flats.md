Stored in flats.ddf file or in the DDFFLAT data lump.

flats.ddf allows you to associate certain sounds, objects etc. with specific flats. Each entry consists of the flats lump name as defined in the wadfile, enclosed in square brackets, plus a series of commands that specify the characteristics of how it will behave.


## Commands

The commands used for flat entries are as follows:

<table border="1" cellspacing="0" cellpadding="2">

<tbody>

<TR><TD>FOOTSTEP</TD><TD>[sound]</TD><TD>
The name of the sound associated with this flat. Mainly useful when used via COALHUDS to make appropriate footfall noises when moving across this flat </TD></TR>

<TR><TD>LIQUID</TD><TD>[special]</TD><TD>
Options are "THIN" or "THICK". Currently affects swirl/dynamic liquid parameters.</td></tr>

<TR><TD>IMPACT_OBJECT</TD><TD>[thing]</TD><TD>
where [thing] is an entry in THINGS.DDF. When the flat is shot, the [thing] will be spawned at the impact point (e.g. for splashes from water).</td></tr>

<TR><TD>SINK_DEPTH</TD><TD>[percentage]</TD><TD>
Will drop player's view height by the given percentage when standing on the flat in question and will also clip sprites on this flat and sink them by a roughly equivalent amount.
<br>Does not apply when the sector is using 3D floors, swimmable/deep water, or similar effects</td></tr>

<TR><TD>BOB_DEPTH</TD><TD>[percentage]</TD><TD>
Corpses and items will bob up and down while resting on the flat in question.
<br>Does not apply when the sector is using 3D floors, swimmable/deep water, or similar effects</td></tr>

</tbody>

</table>

## Examples

The following is an example of a complete flat entry for Heretic basic water flat "FLTWAWA1"::

`[FLTWAWA1]`  
`FOOTSTEP = "FSWAT?";  // the noise our footsteps will make`  
`IMPACT_OBJECT="WATER_SPLASH";  // the object spawned by shooting this flat`  
`LIQUID = "THIN";  // water swirls faster than mud`  

\
\
\
_DDF doc written by Luke Brennan. © EDGE Team, et al. 1998 - 2024._