Properties declare something special about the current radius trigger,
or give it a certain attribute (name, tag, etc).
For example, TAGGED_DISABLED says that this script will not run
straight away but will start off in a disabled state.
<p>Because properties are not commands, it doesn't matter where
in
the script they are or what order they are in.
To keep scripts readable it is highly recommended to place all
properties at the beginning of the script,
before the very first action command.

## Commands

<table style="text-align: left; width: 100%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<th style="text-align: center; width: 10%;">COMMAND</th>
<th style="text-align: center; width: 10%;">ARGUMENTS</th>
<th style="text-align: center; width: 40%;">DESCRIPTION</th>
<th style="text-align: center;">DETAILS</th>
</tr>
<tr>
<td><span class="rts">TAG</span></td>
<td>&lt;Number&gt;</td>
<td>This allows a script to be identified with a number,
similar to how lines and sectors can be given tags in your
level editor.
It should be used in conjunction with TAGGED_DISABLED
or the SLEEP command.
</td>
<td>&lt;Number&gt; is an integer tag number to
assign to this script.
<p>The tag allows the script to be enabled from an external
source,
which could be another script, a linedef on the map, or
even a custom DDF thing or weapon using the RTS_ENABLE_TAG()
action.&nbsp;</p>
<p>Please see blow for some common line-types used to
activate scripts.</p>
</td>
</tr>
<tr>
<td><span class="rts">NAME</span></td>
<td>&lt;Name&gt;</td>
<td>This associates a radius trigger script with a
&lt;Name&gt;.
It's similar to the LABEL function, but refers to a <b>whole</b>
radius trigger script, not just a part of one.</td>
<td>&lt;Name&gt; is the name which we can use to
make reference to
this script.
This then allows the radius trigger script to be affected by
other scripts using TAGGED_PATH, ENABLE_SCRIPT and DISABLE_SCRIPT.
</td>
</tr>
<tr>
<td><span class="rts">TAGGED_DISABLED</span></td>
<td>
</td>
<td>Use this to make a radius trigger script inactive until
another
radius trigger script activates it.
</td>
<td>You can use it in conjuction with <span class="rts">ENABLE_SCRIPT</span>
in the <i>Flow Control</i> section.
</td>
</tr>
<tr>
<td><span class="rts">TAGGED_IMMEDIATE</span></td>
<td></td>
<td>Use this to make a radius trigger script run
immediately
upon starting the map, without waiting until the player
enters the trigger area.
<p>Note: if the script has conditions (like ON_DEATH),
then it still waits for them.
</p>
</td>
<td>Useful when you want the trigger to cover a certain
part
of the map (for example, to damage all the monsters in that area)
but you don't want the trigger to wait for the player
to enter that area.
<p>Immediate trigger scripts are also useful for setting
things up
on the map, e.g. spawning monsters or items on top of an extrafloor.
</p>
<p>TIP: you don't need to use TAGGED_IMMEDIATE in a script
which
begins with "RADIUS_TRIGGER 0 0 -1". They both mean the same
thing, basically "ignore where the player is".
</p>
</td>
</tr>
<tr>
<td><span class="rts">TAGGED_INDEPENDENT</span></td>
<td></td>
<td>This makes a radius trigger script complete even if the
player leaves the trigger area.
<p>Without the TAGGED_INDEPENDENT property, the
script will become paused whenever the player leaves the trigger
area, and only starts again if the player re-enters that area.
</p>
<p>Note: TAGGED_INDEPENDENT is not needed when using
TAGGED_IMMEDIATE
or "RADIUS_TRIGGER 0&nbsp;0&nbsp;-1" scripts,
because the player can never get outside of the
script to make it pause.
</p>
</td>
<td>Useful if you use a radius trigger script to open a
door
completely. If the player walks into the radius trigger area,
then backs out, TAGGED_INDEPENDENT will allow the radius trigger
script to keep going.
</td>
</tr>
<tr>
<td><span class="rts">TAGGED_REPEATABLE</span></td>
<td>&lt;Times&gt;
&lt;Rate&gt;</td>
<td>Use this to make looping radius trigger scripts.
It is most useful when used with TIP and MOVE_SECTOR commands.</td>
<td>&lt;times&gt; is the number of times
we want the script
to execute. If we specify 0 then it will repeat forever.
<p>&lt;Rate&gt; a time value indicating how long
before it repeats
(in either ticks or seconds).
</p>
<ul>
<li>0 = no delay </li>
<li>0.5 = half a second </li>
<li class="nobullet">2 = two seconds </li>
<li>1T = one tick (shortest possible time) </li>
<li>35T = one second
</li>
</ul>
</td>
</tr>
<tr>
<td><span class="rts">WHEN_APPEAR</span></td>
<td>&lt;appear flags&gt;</td>
<td>Controls when triggers exist on your map, based on
skill level
and game mode. It's <b>not</b> required if you want the
trigger
to exist on every skill and net mode, since that is the default
setting for scripts.
</td>
<td>The &lt;appear flags&gt; is a bunch of numbers
and/or keywords,
which must be separated by the colon (':') character. These
values can be:
<ul class="params">
<li>the <b>skill levels</b> which this
script will be run on. These are numbers in the range 1 to 5, and there
can be multiple skill levels present.
<p> E.g. <code class="rts">WHEN_APPEAR
1:2:3:4:5</code>
</p>
</li>
<li>the <b>net mode</b> of the current game.
Valid values are:
<ul class="none">
<li>"sp" for Single-Player, </li>
<li>"coop" for Co-operative, </li>
<li>"dm" for Death-Match. </li>
</ul>
<p> E.g. <code class="rts">WHEN_APPEAR
sp:coop:dm</code>
</p>
</li>
<li>you can <b>negate</b> the flags by
adding the '!' character
to the beginning.
<p> E.g. <code class="rts">WHEN_APPEAR
!4:5</code></p>
</li>
</ul>
</td>
</tr>
<tr>
<td><span class="rts">WHEN_PLAYER_NUM</span></td>
<td>&lt;min&gt; [max]
</td>
<td>Use this to define how many COOP or DM players have to be in a game
for this trigger to exist.
</td>
<td>&lt;min&gt; gives the minimum number of players.<br>
[max] gives the maximum number of players, with no limit when
this value is absent.<br><br>Valid numbers are 1 to 8, since EDGE can handle up to 8 players.<br><br>Use <a class="rts" href="http://edge.sourceforge.net/rts_online/when_appear.htm">WHEN_APPEAR</a>
to define what game modes (like DeathMatch)
the script appears in.
</td>
</tr>
<tr>
<td><span class="rts">TAGGED_PATH</span></td>
<td>&lt;Name&gt;</td>
<td>Used for defining a path which a monster with the "PATH_FOLLOW" action
in its states will follow.
</td>
<td>&lt;Name&gt; references the name of another radius trigger script.
This allows us to "daisy chain" the path nodes together.
<p>
Use the NAME command to name your radius triggers,
then use the TAGGED_PATH property to create a path
for a monster to follow. This is similar to how Quake
makes monsters follow a path before they encounter
the player.
</p><p>
All monsters spawned in a TAGGED_PATH script will be able
to follow the path.
Use the SPAWN_THING command to spawn the monster
you want to walk the path in the first radius trigger script
(using TAGGED_IMMEDIATE too), the monster will start here
and then follow the path based on the TAGGED_PATH names.
</p><p>
You <b>must</b> use the "PATH_FOLLOW" action in the
monster's states in THINGS.DDF (normally the IDLE states).
This action makes the monster follow the path.
(See DDF Online/THINGS.DDF for more info)
</p><p>
To make a looping path, the last radius trigger should use
TAGGED_PATH with the name of the first node.
Omitting the last TAGGED_PATH means that the monster will
stop there.
</p><p>
NOTE: it's best to make the radius of this trigger about 10,
otherwise the monster following the path will starting moving
to the next node as soon as it hits the outer radius.
Making the radius a small area forces the monster
along a more precise path.
</p></td>
</tr>
<tr>
<td><span class="rts">PATH_EVENT</span></td>
<td>&lt;State&gt;</td>
<td>When the "path-following" monster reaches this node it will enter
the &lt;State&gt; we have defined. Must be used with TAGGED_PATH.
</td>
<td>&lt;State&gt; is the state we want the monster to go into
when he reaches this path-node. Useful for making a thing
"talk" when he gets to certain points on the map for example.
</td>
</tr>
</tbody>
</table>

### Common Linetypes used to Activate Scripts

The following are some common line-types which
can be used to enable the script.&nbsp;There are additional
line-types
(e.g. ones which can DISABLE scripts).
See DDFLINE for the full list.</p>
<br>
<table style="text-align: left; width: 30%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<th style="width: 15%;">Type</th>
<th style="width: 35%;">Description</th>
<th>Activator</th>
<th>Mode</th>
</tr>
<tr>
<td>418</td>
<td>Enable Tagged RTS</td>
<td>Player</td>
<td>S1</td>
</tr>
<tr>
<td>419</td>
<td>Enable Tagged RTS</td>
<td>Player</td>
<td>SR</td>
</tr>
<tr>
<td>420</td>
<td>Enable Tagged RTS</td>
<td>Player</td>
<td>W1</td>
</tr>
<tr>
<td>421</td>
<td>Enable Tagged RTS</td>
<td>Player</td>
<td>WR</td>
</tr>
<tr>
<td>454</td>
<td>Enable Tagged RTS</td>
<td>Monster</td>
<td>W1</td>
</tr>
<tr>
<td>455</td>
<td>Enable Tagged RTS</td>
<td>Monster</td>
<td>WR</td>
</tr>
</tbody>
</table>
<br>
<h3><b><font><b><font size="+1">EXAMPLES</font></b></font></b></h3>
<br>
This radius trigger script will fire off everytime we
stand on the green-armor pedestal (in DOOM's E1M1)
and press the USE button.
It waits 4 seconds before "reactivating".
<br>
<br>
<table style="text-align: left; width: 30%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<td>
<pre class="rts">START_MAP e1m1<br> <br>  RECT_TRIGGER -256 -3264 -192 -3200<br>    TAGGED_USE<br>    TAGGED_REPEATABLE 0 4<br><br>    TIP "Nothing of interest."<br><br>  END_RADIUS_TRIGGER<br><br>END_MAP</pre>
</td>
</tr>
</tbody>
</table>
<br><br>This script will only appear and run if we are playing a single player game on skill 1. <br><br><table style="text-align: left; width: 30%;" border="1" cellpadding="2" cellspacing="0"><tbody><tr><td><pre class="rts">RADIUS_TRIGGER 0 0 -1<br>  WHEN_APPEAR 1:sp<br><br>  TIP "You're using a low skill setting!"<br>END_RADIUS_TRIGGER</pre></td></tr></tbody></table><br><br>This script shows how to use TAGGED_PATH<br><br><table style="text-align: left; width: 30%;" border="1" cellpadding="2" cellspacing="0"><tbody><tr><td><pre class="rts">START_MAP map01<br><br>  RADIUS_TRIGGER 0 0 10<br>    NAME walk_1<br>    TAGGED_PATH walk_2<br><br>    TAGGED_IMMEDIATE<br>    SPAWN_THING imp<br>  END_RADIUS_TRIGGER<br><br>  RADIUS_TRIGGER 150 200 10<br>    NAME walk_2<br>    TAGGED_PATH walk_3<br>  END_RADIUS_TRIGGER<br><br>  RADIUS_TRIGGER 300 0 10<br>    NAME walk_3<br>    TAGGED_PATH walk_1<br>  END_RADIUS_TRIGGER<br><br>END_MAP</pre></td></tr></tbody></table><br>

\
\
\
_RTS docs written by many contributors. Original RTS Docs from <a href="http://edge.sourceforge.net/rts_online/start.htm">EDGE_
_Engine Home Page</a>. EDGE Classic updates by Yamato. Problems with the docs, errors and comments should be directed to the Yamato at DoomWorld Forums or Arcades3d.net forum._