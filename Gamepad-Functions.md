# Gamepad Functions

## joy

<table>
<thead>
<tr>
<th><p>??? joy(char num);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Return the current status of joypad number 'num'.</code><br />
<code>     Since version 1.5, it's 6 button compliant.</code></p></td>
</tr>
</tbody>
</table>

## joytrg

<table>
<thead>
<tr>
<th><p>??? joytrg(char num);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Return informations about newly pressed buttons</code><br />
<code>     and directions of joypad number 'num'.</code><br />
<code>     But beware of this function, these informations</code><br />
<code>     are refreshed every frame, so if your game loop</code><br />
<code>     is not fast enough you could miss some keypresses.</code><br />
<code>     In such a case use the joy_events() functions, they</code><br />
<code>     do keep trace of all the keypresses.</code></p></td>
</tr>
</tbody>
</table>

## set_joy_callback

<table>
<thead>
<tr>
<th><p>void
set_joy_callback(char num, char
mask, char keys, void
(*proc)());</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     You can program the library to call one of your function</code><br />
<code>     when a certain joypad key as been pressed.</code></p>
<p><code>     The best use of this function is to handle game pause</code><br />
<code>     mode when the player press the START button.</code></p>
<p><code>     'num' is the numero of the callback to install,</code><br />
<code>     for now there's only one callback (0), but future</code><br />
<code>     versions of the library may have more.</code></p>
<p><code>     'mask' indicates which joypad to scan (one bit</code><br />
<code>     for each joypad, with bit 0 for joypad 0, etc...),</code><br />
<code>     and 'keys' indicates which keypresses to look,</code><br />
<code>     usualy just JOY_STRT. 'proc' is the address</code><br />
<code>     of the function you want to be called by the library.</code></p>
<p><code>     </code><a href="set_joy_callback"
title="wikilink"><code> Extended Documentation</code></a></p></td>
</tr>
</tbody>
</table>

## get_joy_events

<table>
<thead>
<tr>
<th><p>??? get_joy_events(char num);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>??? get_joy_events(char num,
char rst);</p></td>
</tr>
<tr>
<td><p><code>     Return all the joypad keypresses for joypad 'num'</code><br />
<code>     that has happened since this function was last called.</code><br />
<code>     With this function you can't miss any keypress.</code><br />
<code>     'rst' tells the function if the keypress events</code><br />
<code>     will be reset after having being read, by default</code><br />
<code>     they are reset after each read, but if 'rst'</code><br />
<code>     is equal to zero events won't be reset.</code></p></td>
</tr>
</tbody>
</table>

## clear_joy_events

<table>
<thead>
<tr>
<th><p>void
clear_joy_events(char mask);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Reset the joypad keypress event list(s).</code><br />
<code>     'mask' indicates which joypad event list you want</code><br />
<code>     to reset. One bit for each joypad, bit 0 is joypad 0,</code><br />
<code>     bit 1 is joypad 1, etc... All the event lists</code><br />
<code>     can be reset by setting 'mask' to 0x1F.</code></p></td>
</tr>
</tbody>
</table>
