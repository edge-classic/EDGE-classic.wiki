Radius trigger scripts can be affected by different
conditions, such as whether all existing monsters of
a certain type are dead.  Every condition must be
satisfied before the script can run.  The script will
be stopped again if any one of the conditions becomes
false.

## Commands

<table style="text-align: left; width: 100%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<th style="text-align: center; width: 10%;">COMMAND</th>
<th style="text-align: center; width: 12%;">ARGUMENTS</th>
<th style="text-align: center; width: 40%;">DESCRIPTION</th>
<th style="text-align: center;">DETAILS</th>
</tr>
<tr>
<td><span class="rts">ON_DEATH</span></td>
<td>&lt;ThingID&gt; [count]
</td>
<td>This will cause a trigger to not activate until all things of
&lt;ThingID&gt; are killed or removed from the map.
</td>
<td>&lt;ThingID&gt; can be the name or number from THINGS.DDF, like
IMP or 3001.
<p>
The optional [count] is a numerical value which causes a counter
based on how many &lt;ThingID&gt; are left to kill. If used, the
values should be greatest to lowest as you read down your script.
</p></td>
</tr>
<tr>
<td><span class="rts">ON_HEIGHT</span></td>
<td>&lt;lowZ&gt; &lt;highZ&gt; [sector]
</td>
<td>Use this to activate a radius trigger when a sectors floor or ceiling
is within the specified height.
</td>
<td></td>
</tr>
<tr>
<td><span class="rts">ON_CONDITION</span></td>
<td>&lt;condition&gt;</td>
<td>Use this to activate a radius trigger only when a specified
condition has been met. It works in a similar manner to
ON_DEATH and ON_HEIGHT.
</td>
<td>&lt;Condition&gt; is either something that the player is holding:
<ul><li>HEALTH(num)
  </li><li>ARMOUR(num)
  </li><li>BULLETS(num) <i>-- and other ammo types</i>
  </li><li>GREEN_ARMOUR(num) <i>-- and other armour types</i>
  </li><li>KEY_BLUECARD <i> -- and the other keys</i>
  </li><li>CHAINGUN <i>-- and other weapons</i>
  </li><li>POWERUP_PARTINVIS(num) <i>-- and other powerups</i>
</li>
<li>INVENTORY01(num) <i>-- and other inventory items</i>
</li></ul>
or it is something the player is doing:
<ul><li>WALKING
  </li><li>SWIMMING
  </li><li>JUMPING
  </li><li>CROUCHING
  </li><li>ATTACKING
  </li><li>RAMPAGING
  </li><li>USING
</li></ul>
<p>
For health, ammo, armor, inventory and powerup conditions, the value (in
brackets) is optional.  When present it is the <b>minimum</b> needed to
activate the trigger.
For example: <code>HEALTH(50)</code> requires health 50 or
higher to run.
Without a value, the trigger activates with "any value above zero".
</p><p>
Any condition can be prefixed with "NOT_", which negates the
condition, e.g. NOT_KEY_REDSKULL means that the trigger will only
run when the player <b>doesn't</b> have the red skull key.
This also works with values, for example:
<code>NOT_HEALTH(50)</code> requires health <b>below</b> 50 to
run.
</p><p>
Multiple ON_CONDITION lines can be used in each trigger script,
and they <u><b>all</b></u> have to be satisfied before the
trigger will run.
</p></td>
</tr>
<tr>
<td><span class="rts">TAGGED_USE</span></td>
<td></td>
<td>This make a radius trigger script run only while the player
is within the radius and is pressing the USE key.
<p>
NOTE: you may need to add the
<span class="rts">TAGGED_INDEPENDENT</span> property
to your script, especially if it has any WAIT commands,
otherwise the script stops running as soon as the player
lets go of the USE key.
</p></td>
<td></td>
</tr>






</tbody>
</table>

## Examples

The next script will show a message when there is only one Imp left alive and also when all the Imps are killed.

    START_MAP MAP01
        RADIUS_TRIGGER 0 0 -1
            ON_DEATH IMP 1 // runs when only 1 Imp is left alive
            TIP "Only 1 Imp left!"
        END_RADIUS_TRIGGER

        RADIUS_TRIGGER 0 0 -1
            // since we don't specify a count, ALL imps must be killed
            ON_DEATH IMP
            TIP "All Imps killed!"
        END_RADIUS_TRIGGER
    END_MAP

This radius trigger script checks to see if the player has too much armour for a certain map.

    RADIUS_TRIGGER 0 0 -1
        // only runs if player has 200% blue armour
        ON_CONDITION BLUE_ARMOUR(200)
        TIP "I think you used IDKFA!"
        WAIT 3
        TIP "Goodbye cheater!"
        DAMAGE_PLAYER 1000
    END_RADIUS_TRIGGER

This radius trigger script will fire off once if we are inside it and press the USE button.

    // message when we look at something
    RECT_TRIGGER 652 1440 780 1456
        TAGGED_USE
        TIP "Nothing of interest."
    END_RADIUS_TRIGGER

\
\
\
_RTS docs written by many contributors. Original RTS Docs from <a href="http://edge.sourceforge.net/rts_online/start.htm">EDGE_
_Engine Home Page</a>. EDGE Classic updates by Yamato. Problems with the docs, errors and comments should be directed to the Yamato at DoomWorld Forums or Arcades3d.net forum._