Radius Trigger Scripts can be used to interact with players or
monsters, by making them enter certain states,
giving benefits to players, and damaging monsters or players.
Monsters and items can also be dynamically spawned, which
can be useful for placing them onto ExtraFloors.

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
<td>DAMAGE_MONSTERS</td>
<td>&lt;thing id&gt; &lt;amount&gt;</td>
<td>This takes away health from a specific species of monster,
or all monsters within the trigger radius. Combine a low
&lt;amount&gt; with TAGGED_REPEATABLE if you want to do
damage in increments.
</td>
<td>&lt;thing id&gt; is to specify a species of monster to be
damaged. Can be the name or number from THINGS.DDF, like IMP or
3001. For example, 3001 will cause only Imps within the radius
trigger to be damaged, but no other monsters will be harmed.
<p>
If you use the value "ANY" instead of a thing ID then <b>all</b>
monsters within the trigger radius will be damaged.
</p><p>
&lt;amount&gt; is the amount of damage to be inflicted. In
higher skills, this does more damage, so be sure to test how
much damage you do on all skill levels. For example, on skill 5,
"DAMAGE_MONSTERS ANY 50" would likely clobber all monsters,
instead of just hurt them a bit.
</p></td>
</tr>
<tr><td>DAMAGE_PLAYER</td><td>&lt;amount&gt;</td><td>This takes away from the players health and armor within the
radius of the trigger. Combine a low &lt;amount&gt; with
TAGGED_REPEATABLE if you want to do damage in increments.
</td><td>&lt;amount&gt; is the amount of damage to be inflicted. In
higher skills, this does more damage, so be sure to test how
much damage you do on all skill levels. For example, on skill 5,
"DAMAGE_PLAYER 50" would likely clobber the player, instead of
just hurting him a bit.
</td></tr><tr>
<td>HEAL_PLAYER</td>
<td>&lt;amount&gt; [limit]
</td>
<td>This gives the players health within the radius of the trigger.
Combine a low &lt;amount&gt; with TAGGED_REPEATABLE if you want
to give health in increments.
</td>
<td>&lt;amount&gt; is the amount of health to give.
<p>
&lt;limit&gt; sets the max the players health can reach based on
the amount.  If you want to award 100 health, but not allow the
player to exceed 100 max health, set the &lt;amount&gt; and
&lt;limit&gt; to 100. That would mean that if the player has 30
health, they are awarded only 70 health, since the &lt;limit&gt;
is set to 100. That is how the health pick-ups work.
</p><p>
NOTE: &lt;limit&gt; is optional, but defaults to 200 if left
empty. Also note that the &lt;limit&gt; cannot exceed 200
(rules of normal DOOM)
</p></td>
</tr>
<tr>
<td>GIVE_ARMOUR</td>
<td>&lt;class&gt; &lt;amount&gt; &lt;limit&gt;</td>
<td>This gives armour to the player. Combine a low &lt;amount&gt;
with TAGGED_REPEATABLE if you want to give armour in increments.
</td>
<td>&lt;class&gt; is the strength of armor to give. Higher
absorption results in less damage to the player.
<br>Possible values are:
<ul><li><code>GREEN </code> - 33% absorption
  </li><li><code>BLUE  </code> - 50% absorption
  </li><li><code>YELLOW</code> - 75% absorption
  </li><li><code>RED   </code> - 90% absorption
</li></ul>
<p>
&lt;amount&gt; is how much armour is awarded.
</p><p>
&lt;limit&gt; sets the max the players armour can reach based on
the amount.
</p><p>
If you want to award 100 armour, but not allow the player to
exceed 100 max armour, set the &lt;amount&gt; and &lt;limit&gt;
to 100. That would mean that if the player has 30 armour, they
are awarded only 70 armour, since the &lt;limit&gt; is set to
100. This is how the pick-up armour works.
</p><p>
NOTE: the &lt;limit&gt; can not exceed 200 (rules of normal DOOM).
</p></td>
</tr>
<tr>
<td>GIVE_BENEFIT</td>
<td>&lt;benefit&gt; [amount]
</td>
<td>Use this to give the player ammo, weapons, powerups etc.
</td>
<td>&lt;benefit&gt; is the type of benefit to give the player (ammo
names, armour types, inventory items, keys, weapons and powerups).
<p>
Some examples:
</p><ul><li>BULLETS
  </li><li>GREEN_ARMOUR
  </li><li>KEY_BLUECARD
  </li><li>CHAINGUN
  </li><li>POWERUP_PARTINVIS
</li><li>INVENTORY01
</li></ul>
<p>
[amount] is how much of the benefit is given, and is only
required in the case of ammo types, armour, inventory and powerups. Note
that the amount must be enclosed in ().
</p><p>
Some examples:
</p><ul><li>ROCKETS(10)
  </li><li>BLUE_ARMOUR(40)
  </li><li>POWERUP_JETPACK(30)
</li><li>INVENTORY03(5)
</li></ul>
<p>
Note: for powerups, if you don't specify an [amount] the
powerup will last the entire level.
</p></td>
</tr>
<tr>
<td>LOSE_BENEFIT</td>
<td>&lt;benefit&gt; [amount]
</td>
<td>Use this to take away ammo, inventory items, weapons, powerups etc. from the player.</td>
<td>&lt;benefit&gt; is the type of benefit to take from player (ammo
names, armour types, inventory items, keys, and weapons).
<p>
[amount] is how much of the benefit to be taken, and is only
required in the case of ammo types, armour, inventory items and powerups.
The amount must be enclosed in ().
</p></td>
</tr><tr><td>SPAWN_THING</td><td>&lt;thing id&gt; &lt;X&gt; &lt;Y&gt; &lt;Angle&gt; &lt;Z&gt; &lt;mlook&gt;</td><td>This command spawns a new monster or item on the map.
You can set the point where you want the monster to spawn, the
angle to face, the z height to spawn, and the mlook angle.</td><td>&lt;thing id&gt; specifies the type of monster or item to be
spawned, and can be either the name or the number from THINGS.DDF,
like "IMP" or "3001".
<p>
&lt;X&gt; &lt;Y&gt; is the spawn coordinates.
It's best to use your map editor to determine the exact points
for the &lt;X&gt; and &lt;Y&gt; values you want (most map
editors show the grid location in real time).
</p><p>
&lt;Angle&gt; the monster will be facing.
Common map angles are:
</p><ul><li class="nobullet"><code>0&nbsp;&nbsp;</code> - East
  </li><li class="nobullet"><code>90&nbsp;</code> - North
  </li><li class="nobullet"><code>180</code> - West
  </li><li class="nobullet"><code>270</code> - South
  </li><li class="nobullet"><code>45&nbsp;</code> - North East
  </li><li class="nobullet"><code>135</code> - North West
  </li><li class="nobullet"><code>225</code> - South West
  </li><li class="nobullet"><code>315</code> - South East
</li></ul>
but you can fine-tune where the angle is facing using any number
between 0 (zero) and 359.
<p>
&lt;Z&gt; is the vertical coordinate, useful to spawn monsters
or items on top of extrafloors, where the &lt;Z&gt; can equal
the top of an extrafloor.
Most things spawned above the floor will fall with gravity
(just like a Quake entity).
</p><p>
NOTE: you cannot spawn players anywhere (OUR_HERO or PLAYER2-8).
You must use a level editor to spawn players.
</p><p>
&lt;mlook&gt; this is the vertical looking angle of the
thing, which ranges from -89 to 89, and 0 (zero) is straight
ahead.
Use this for laser shooters, special aiming attacks, and for
end of map cameras.
</p></td></tr><tr><td>SPAWN_THING_FLASH</td><td>&lt;thing id&gt; &lt;X&gt; &lt;Y&gt; &lt;Angle&gt; &lt;Z&gt; &lt;mlook&gt;</td><td>This command spawns a new monster or item on the map.
You can set the point where you want the monster to spawn, the
angle to face, the z height to spawn, and the mlook angle. Makes the thing spawn as if it teleported in,
      displaying the flash associated with the event.
  </td><td>(Same as above)</td></tr><tr><td>SPAWN_THING_AMBUSH</td><td>&lt;thing id&gt; &lt;X&gt; &lt;Y&gt; &lt;Angle&gt; &lt;Z&gt; &lt;mlook&gt;</td><td>This command spawns a new monster or item on the map.
You can set the point where you want the monster to spawn, the
angle to face, the z height to spawn, and the mlook angle. Spawns the thing in ambush mode
  (some editors call this deaf mode).</td><td>(Same as above)</td></tr>
  
<tr><td>THING_EVENT</td><td>&lt;thing id&gt; &lt;State&gt; TAG=[TAG] </td><td>This is used to force a thing to certain states (defined in its
THINGS.DDF entry).
</td><td>&lt;thing id&gt; can be the name or number from THINGS.DDF, like
"IMP" or "3001".
<p>
&lt;State&gt; is the state we want the monster to go into. Most
useful for special events, like walking up to a human, pressing
space (the use button) which causes a friendly monster to
enter states that make him talk, give advice, or a hint. You
could also do events like make a weapons house, and a merchant
inside that talks to you, or sells weapons and ammo.
</p>
<p>
[Tag] is the specific ID for this &quot;thing&quot; which uniquely identifies it from amongst other &quot;things&quot; of the same type. Basically this is EDGEs implementation of the &quot;TID&quot; used in Hexen editing. Say you have 3 IMPS and you want to single out one in particular for a messy death later on: you assign a unique [Tag] to that IMP when you SPAWN_THING him, and then later in the script you could use either THING_EVENT or DAMAGE_MONSTERS with the [Tag] of our unfortunate Imp to hurt only him, and not ALL the other Imps.
</p>
</td></tr>

<tr><td>REPLACE_THING</td><td>&lt;Old Thing&gt; &lt;New Thing&gt;</td>
<td>Use this to substitute one map thing with another. For randomizer scripts.</td>
<td>&lt;Old Thing&gt; is the thing to be replaced.
<br>&lt;New Thing&gt; is the thing to change to.
</td>
</tr>

<tr><td>TELEPORT_TO_START</td><td>no arguments</td>
<td>Simply teleport the player back to player 1 start</td>
<td>--</td>
</tr>
<tr><td>SWITCH_WEAPON</td><td>&lt;weapon&gt;</td>
<td>Use this to force toggle a weapon change for the player</td>
<td>&lt;weapon&gt; is the weapon to change to</td>
</tr>

<tr><td>REPLACE_WEAPON</td><td>&lt;Old weapon&gt; &lt;New weapon&gt;</td>
<td>Use this to replace one weapon with another instantly(no up/down states run) if the player has it. 
It doesn't matter if we have the old one currently selected or not</td>
<td>&lt;Old weapon&gt; is the weapon to be replaced.
<br>&lt;New weapon&gt; is the weapon to change to.
</td>
</tr>

<tr><td>WEAPON_EVENT</td><td>&lt;Weapon&gt; &lt;State&gt;</td>
<td>This is used to force select a weapon and go to a certain state (defined in its WEAPONS.DDF entry)</td>
<td>&lt;Weapon&gt; the name from WEAPONS.DDF, like 'PISTOL'
<br>&lt;State&gt; is the state we want the weapon to go into.
</td>
</tr>

</tbody>
</table>

## Examples

This example gives the player the Chaingun, a Blue Keycard and 50 bullets:

    RADIUS_TRIGGER 0 0 -1
        TAGGED_USE
        TIP "You got a chaingun, ammo and a blue key!"
        GIVE_BENEFIT CHAINGUN
        GIVE_BENEFIT KEY_BLUECARD
        GIVE_BENEFIT BULLETS(50)
    END_RADIUS_TRIGGER

Similar to the previous example but this removes the items instead of giving to the player.

    RADIUS_TRIGGER 0 0 -1
        TAGGED_USE
        TIP "You lose a chaingun, 50 bullets and a blue key!"
        LOSE_BENEFIT CHAINGUN
        LOSE_BENEFIT KEY_BLUECARD
        LOSE_BENEFIT BULLETS(50)
    END_RADIUS_TRIGGER

This script forces the thing with tag #200 to enter the MISSILE state.

    RADIUS_TRIGGER 0 0 -1
        TAGGED_USE
        THING_EVENT 200 MISSILE
    END_RADIUS_TRIGGER

\
\
\
_RTS docs written by many contributors. _