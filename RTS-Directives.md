Directives are lines which begin with a '#' character,
immediately followed by the directive name.
These are used to specify something very special about
the script, e.g. the EDGE-Classic version which the script needs.
<p>Directives should be placed at the beginning of your scripts,
before everything else (e.g. start_map). It is OK though
to have comments before the directives.

## Commands
<br>
<table style="text-align: left; width: 100%;" border="1" cellpadding="2" cellspacing="0">
<tbody>
<tr>
<th style="text-align: center; width: 10%;">COMMAND</th>
<th style="text-align: center; width: 10%;">ARGUMENTS</th>
<th style="text-align: center; width: 45%;">DESCRIPTION</th>
<th style="text-align: center;">DETAILS</th>
</tr>
<tr>
<td><span class="rts">#CLEAR_ALL</span></td>
<td></td>
<td>It clears all scripts that are contained within the DOOM or
DOOM2 game that might mess up your map and script.

</td>
<td>NOTE: if you put #CLEAR_ALL in the middle of your script, all
scripts above this point will be cleared.  For this reason it
should be placed at the top of your script.
</td>
</tr>
<tr>
<td><span class="rts">#CLEAR_MAP</span></td>
<td>&lt;MapName&gt;</td>
<td>It clears all scripts that are associated with a given map.

</td>
<td>For example, DOOM2 MAP07's functions that lower the four outer walls and raise the exit step being triggered by certain monsters deaths probably wouldn't be good to have if map07 in your TC doesn't need this effect. 
</td>
</tr>
<tr>
<td><span class="rts">#VERSION</span></td>
<td></td>
<td>This entry specifies the version of EDGE that the RTS
is for.
It should be at the top of your script, but below #CLEAR_ALL (if used).</td>
<td></td>
</tr>
<tr>
<td><span class="rts">#DEFINE</span></td>
<td>&lt;identifier&gt; &lt;value&gt;</td>
<td><b></b>
This is used to define things to use globally in your script.
It should be at the top of your script, but below #CLEARALL (if used).
</td>
<td>
The &lt;identifier&gt; is any name up to 80 characters long.
<br>
The &lt;value&gt; could be an offset value for your RTS tips.</td>
</tr>
</tbody>
</table>

\
\
\
_RTS docs written by many contributors. _