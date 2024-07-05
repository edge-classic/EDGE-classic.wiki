RTS contains many commands for interacting with the
current level.  You can move sectors, change the lighting,
modify the textures on walls and floors, and even play sounds.

## Commands

<table style="text-align: left; width: 100%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<th style="text-align: center; width: 10%;">COMMAND</th>
<th style="text-align: center; width: 14%;">ARGUMENTS</th>
<th style="text-align: center; width: 40%;">DESCRIPTION</th>
<th style="text-align: center;">DETAILS</th>
</tr>
<tr>
<td><span class="rts">ACTIVATE_LINETYPE</span></td>
<td>&lt;type&gt; &lt;sector tag&gt;</td>
<td>Use this to activate a line effect that is tagged to a sector,
just as if the player had walked over (or pushed) a linedef with
the same type and tag numbers.
</td>
<td>&lt;type&gt; is the type number from LINES.DDF.
<p>
&lt;sector tag&gt; is the tag number you give a sector in your
map editor.
</p><p>
This is most useful for triggering multiple line types with one
trigger, using multiple ACTIVATE_LINETYPE commands in the
script.
</p></td>
</tr>
<tr>
<td><span class="rts">CHANGE_MUSIC</span></td>
<td>&lt;music number&gt;</td>
<td>When this is triggered, the music changes in the game, just like
using IDMUS ##.
</td>
<td>&lt;music number&gt; references a music entry number from PLAYLIST.DDF.
<p>
Useful for triggering music changes for special events, like
action music for a fight area (same way Unreal handled music).
</p></td>
</tr>
<tr>
<td><span class="rts">CHANGE_TEX</span></td>
<td>&lt;surface&gt; &lt;tex&gt; &lt;tag&gt;</td>
<td>Use this to change textures.
</td>
<td>&lt;surface&gt; is what surface we want to change.
<br>Allowed values are:
<ul><li>FLOOR
	</li><li>CEILING
	</li><li>SKY
	</li><li>RIGHT_UPPER
	</li><li>RIGHT_MIDDLE
	</li><li>RIGHT_LOWER
	</li><li>LEFT_UPPER
	</li><li>LEFT_MIDDLE
	</li><li>LEFT_LOWER
</li></ul>
<p>
&lt;text&gt; is the texture or flat we want to
  assign (Note that in EDGE flats and textures are
  interchangeable).
</p><p>
&lt;map tag&gt; is the line or sector tag in your map editor.
</p><p>
Useful mostly for special events, like making the sky
change from day to night, making a TV that is switched on or
off (or shows different programs), special animations, etc.
</p><p>
Also, you can only change one surface texture at a time. For
example, if you want to change an entire right side of a wall
(upper/middle/lower), you must use three different entries.
Same if you want to change the ceiling and floor, you'll need
to use two seperate entries.
</p></td>
</tr>


<tr>
<td><span class="rts">FOG_SECTOR</span></td>
<td>&lt;tag&gt; &lt;fog colour&gt; &lt;fog density&gt; &lt;ABSOLUTE&gt;</td>
<td>Use this to change the fog level of a sector (or multiple sectors, if they share the same tag).</td>
<td>&lt;tag&gt; is the sector tag in your map editor.
<p>
&lt;fog colour&gt; references a colormap entry in COLMAP.DDF. Can also be set to SAME (preserves the existing value) or CLEAR (sets it to the default (no fog) values).
</p>
<p>
&lt;fog density&gt; is the amount to add to the current level. Use a positive number to raise the fog level, and a negative number to lower it. The maximum is 100%, the minimum is -100%. Can also be set to SAME (preserves the existing value) or CLEAR (sets it to the default (no fog) values).
</p>
<p>
&lt;ABSOLUTE&gt; if used means the amount will be set to the current level, not added to the current level.
</p>
<p>
You can use this command multiple times, for example to change the fog level of multiple sectors in a single script. You could also combine it with TAGGED_REPEATABLE for a gradual fog change instead of an instant change to the desired level (obviously this won't work with ABSOLUTE).
</p>
</td>


<tr>
<td><span class="rts">LIGHT_SECTOR</span></td>
<td>&lt;tag&gt; &lt;light change&gt;</td>
<td>Use this to change the light level of a sector
(or multiple sectors, if they share the same tag).
</td>
<td>&lt;tag&gt; is the sector tag in your map editor.
<p>
&lt;light change&gt; is the amount to add to the current level.
Use a positive number to raise the light level,
and a negative number to lower it.
The maximum is <b>255</b>, the minimum is <b>-255</b>.
</p><p>
You can use this command multiple times, for example to change
the light level of multiple sectors in a single script.
You could also combine it with TAGGED_REPEATABLE for a faded
light change instead of an instant change to the desired level.
</p></td>
</tr>
<tr>
<td><span class="rts">MOVE_SECTOR</span></td>
<td>&lt;tag&gt; &lt;change&gt; &lt;surface&gt;</td>
<td>Use this to move the floor or ceiling of a sector
(or multiple sectors, if they share the same tag).</td>
<td>&lt;tag&gt; is the sector tag in your map editor.
<p>
&lt;change&gt; is how far the sector is to move.
Use a positive number to raise, and a negative number to lower.
</p><p>
&lt;surface&gt; specifies whether you want to move the floor or the ceiling.
Possible values are:
</p><ul><li>FLOOR
	</li><li>CEILING
</li></ul>
<p>
You can use MOVE_SECTOR multiple times,
for example to raise or lower the floor <b>and</b> ceiling
of a sector at the same time.
</p><p>
Combine a small &lt;height change&gt; with TAGGED_REPEATABLE
for a gradual movement (like a door or platform),
instead of an instant movement to the specified height.
</p></td>
</tr><tr><td><span class="rts">UNBLOCK_LINES</span></td><td>&lt;line tag&gt;</td><td>All lines on the map with the same tag will be unblocked,
allowing players and monsters to pass. Only affects two-sided
lines.
</td><td>&lt;line tag&gt; is the line tag in your map editor.</td></tr><tr><td><span class="rts">BLOCK_LINES</span></td><td>&lt;line tag&gt;</td><td>Almost the same as UNBLOCK_LINES except that all lines on the map
with the same tag will be blocked, and will NOT allow players
and monsters to pass. Only affects two-sided lines.<br><br><b>NOTE:</b> Any things (including the player) touching the line
will get permanently stuck. Use with care!</td><td>&lt;line tag&gt; is the line tag in your map editor.
</td></tr>

<tr><td>PLAY_MOVIE</td><td>&lt;movie name&gt;
</td><td>Play a movie
</td><td>&lt;movie name&gt; references a lump in a wad or file in a packfile<br><br></td></tr>

<tr><td><span class="rts">PLAY_SOUND</span></td><td>&lt;sound name&gt; [X] [Y] [Z]
</td><td>Play a sound and (optionally) define the location from where the
sound will come.</td><td>&lt;sound&gt; references a sound name from SOUNDS.DDF.
<p>
It's best to use your map editor to determine the exact points
for the [X] and [Y] values you want (most map editors show the
grid location in real time).
</p><p>
NOTE: if you define [X] then obviously [Y] is required.
</p><p>
The optional [Z] value is to create a sound in the air for
example. If you use [Z] then both [X] and [Y] are required.
</p><p>
When the coordinates are omitted, the sound will be played at
the origin of the trigger.
</p></td></tr>
<tr><td>PLAY_SOUND_BOSSMAN</td><td>&lt;sound name&gt; [X] [Y] [Z]
</td><td>Play a sound at max volume
  throughout the entire level.<span style="font-weight: bold;"><br></span>
</td><td>&lt;sound&gt; references a sound name from SOUNDS.DDF.<br><br><span style="font-weight: bold;">EDGE Classic 1.35.1 or Higher:</span> sfx location is set on player</td></tr>
<tr><td><span class="rts">SKILL</span></td><td>&lt;skill&gt; &lt;respawn&gt; &lt;fast&gt;</td><td>Use this to change the skill setting in mid-game.
This won't have much effect until the next level is
loaded.</td><td>&lt;skill&gt; is a number from 1 to 5, as follows:
<ol><li>I'm too young to die
  </li><li>Hey not too rough
  </li><li>Hurt me plenty
  </li><li>Ultra violence
  </li><li>Nightmare!
</li></ol>
<p>
&lt;respawn&gt; monsters. It is either TRUE or FALSE.
</p><p>
&lt;fast&gt; mosters. It is either TRUE or FALSE.
</p><p>
For Skill 5 (Nightmare), you should also set &lt;respawn
monsters&gt; and &lt;fast monsters&gt; to TRUE.
</p><p>
The main usage for this command is to make a skill
selection level like in Quake 1.
</p></td></tr><tr><td><span class="rts">GOTO_MAP</span></td><td>&lt;Map Name&gt; [options]
</td><td>This causes the level to end when triggered, but goes to the
next level entered as &lt;Map Name&gt; instead of the one
defined in LEVELS.DDF.
</td><td>&lt;Map Name&gt; is the same as the lump name, for example e#m#
for DOOM1, and map## for DOOM2.
<p>
[options] At the moment the only value allowed is SKIP_ALL. If
used this allows you to HIDE the level's PreText, EndText and
Intermission screens which you would normally see when you
finish a level.
</p><p>
SKIP_ALL is useful when you are using GOTO_MAP to "punish a player"
and make him repeat the same map. In this case you don't want to
see the map's PRETEXT screen again.
</p></td></tr><tr><td><span class="rts">EXIT_LEVEL</span></td><td> [delay]
</td><td>This causes the level to end.
</td><td>[delay] is an optional time value indicating how long before the
level exits after this trigger is activated (in either ticks or
seconds).
</td></tr><tr><td>EXIT_GAME</td><td></td><td>Exits out of the map and back to the main title screen.<br><br><span style="font-weight: bold;">EDGE Classic 1.35.1 or Higher</span></td><td></td></tr>
</tbody>
</table>

## Examples

This example will teleport the player to the sector with tag 4444
whenever he presses the USE button.
(The target sector must also contain the teleport object, type 14,
like you need for normal teleporter linedefs).

    RADIUS_TRIGGER 0 0 -1
        TAGGED_USE
        TAGGED_INDEPENDENT
        TAGGED_REPEATABLE
        TIP "Prepare for teleport!" 2
        WAIT 2
        ACTIVATE_LINETYPE 97 4444
    END_RADIUS_TRIGGER

Changing the music

    START_MAP map01
        RADIUS_TRIGGER 0 0 -1
            TAGGED_USE
            CHANGE_MUSIC 02
        END_RADIUS_TRIGGER
    END_MAP

This script will slowly darken the starting area on DOOM2's
MAP08 (Tricks and Traps).

    START_MAP map08
        RADIUS_TRIGGER 0 0 -1
            TAGGED_REPEATABLE 255 1T
            LIGHT_SECTOR 8 -2<
        END_RADIUS_TRIGGER
    END_MAP

This script will slowly raise the starting area on
DOOM2's MAP08 (Tricks and Traps).

    START_MAP map08
        RADIUS_TRIGGER 0 0 -1
            TAGGED_REPEATABLE 64 1T
            MOVE_SECTOR 8 1 floor
        END_RADIUS_TRIGGER
    END_MAP

\
\
\
_RTS docs written by many contributors._