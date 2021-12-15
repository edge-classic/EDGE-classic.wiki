These commands are used to define which levels a script can be triggered on, and the range or scope in which they can be triggered.

## Commands
<br>
<table style="text-align: left; width: 100%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<th style="text-align: center; width: 10%;">COMMAND</th>
<th style="text-align: center; width: 10%;">ARGUMENTS</th>
<th style="text-align: center; width: 40%;">DESCRIPTION</th>
<th style="text-align: center;">DETAILS</th>
</tr>
<tr>
<td><span class="rts">START_MAP</span></td>
<td>&nbsp;<map name=""></map>
</td>
<td>All triggers after this tag are associated with the
specified map number. </td>
<td><map name="">is the same as the lump name, for example e#m# for DOOM1, and map## for
DOOM2.
If you use the keyword "ALL" (without quotes) instead of a mapname then
the trigger will apply to ALL the maps, almost like a global function. </map>
</td>
</tr>
<tr>
<td><span class="rts">END_MAP</span></td>
<td><br></td>
<td>This labels the end of a particular map section. </td>
<td></td>
</tr>
<tr>
<td><span class="rts">RADIUS_TRIGGER</span></td>
<td><x><y><radius>[Low Z] [High Z]</radius></y></x></td>
<td>This defines where the center point of your trigger is,
how large
its radius is, and optionally, where its high and low trigger areas
are. </td>
<td>It's best to use your map editor to determine the exact
points for
the X and Y values you want (most map editors show the grid location in
real time).<br>
To create a trigger that covers the entire map, use x=0, y=0, and
radius=-1 (-1 means everywhere).
<br>
The optional [low Z] and [high Z] values are to create a "3D"
trigger: one that can be walked over or under without being triggered.
The [low Z] must be a value below [high Z] (you cannot invert the low
and high Z values). If you use Low Z then high Z is also required. </td>
</tr>
<tr>
<td><span class="rts">RECT_TRIGGER</span></td>
<td><x1><y1><x2><y2>[Low Z] [High Z] </y2></x2></y1></x1></td>
<td>This defines a rectangular radius trigger instead of
the normal square one. This is most useful to place a thin trigger area
in front of a door, or some place you need a wide but narrow trigger
area (since normal radius triggers are square, one that you need to
cover a wide area covers a lot of unnecessary space).</td>
<td><x1> <y1> define the lower left corner of
the rectangle.
<x2> <y2> define the upper right corner of the
rectangle.
<br>
It's best to use your map editor to determine the exact points for the
X and Y values you want (most map editors show the grid location in
real time).
<br>
The optional [low Z] and [high Z] values are to create a "3D" trigger:
one that can be walked over or under without being triggered. The [low
Z] must be a value below [high Z] (you cannot invert the low and high Z
values). If you use Low Z then high Z is also required.
<br>
<br>
NOTE: close a RECT_TRIGGER with 'END_RADIUS_TRIGGER', just like a
normal radius trigger. </y2></x2></y1></x1></td>
</tr>
<tr>
<td><span class="rts">END_RADIUS_TRIGGER</span></td>
<td> </td>
<td>This labels the end of a particular radius trigger. </td>
<td></td>
</tr>
</tbody>
</table>

## Examples

This script is designed for DOOM2 MAP29 ("The Living End").
Hop on the lowering floor near the start and wait.
When you get to the bottom, the monsters near the start
will get a nasty surprise.

    START_MAP map29
        RADIUS_TRIGGER 1120 544 250 304 312
            TIP "Die monsters!"
            DAMAGE_MONSTERS ANY 200
        END_RADIUS_TRIGGER
    END_MAP

\
\
\
_RTS docs written by many contributors. Original RTS Docs from <a href="http://edge.sourceforge.net/rts_online/start.htm">EDGE_
_Engine Home Page</a>. EDGE Classic updates by Yamato.  Problems with the docs, errors and comments should be directed to the Yamato at DoomWorld Forums or Arcades3d.net forum._