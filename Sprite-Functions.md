# Sprite Functions

## load_sprites

<table>
<thead>
<tr>
<th><p>void load_sprites(int
vaddr, int *spr_data, int
nb_spr);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Load sprite graphics data in video memory, at address</code><br />
<code>     'vaddr'. This function load sprites by chunk of 8 sprites</code><br />
<code>     of 16x16 pixels. 'nb_spr' is the number of chunk to load.</code><br />
<code>     If you need to load less 16x16 sprites than the eight</code><br />
<code>     contained in a chunk, use load_vram() function instead.</code></p></td>
</tr>
</tbody>
</table>

## init_satb

<table>
<thead>
<tr>
<th><p>void
init_satb(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Initialize the internal sprite attribute table</code><br />
<code>     (SATB) used by the library to handle sprites.</code><br />
<code>     This function must be called before any other</code><br />
<code>     sprite function is called.</code></p></td>
</tr>
</tbody>
</table>

## reset_satb

<table>
<thead>
<tr>
<th><p>void
reset_satb(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Reset the internal SATB, this has the effect</code><br />
<code>     to disable and reset all the sprites.</code></p></td>
</tr>
</tbody>
</table>

## satb_update

<table>
<thead>
<tr>
<th><p>void
satb_update(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void satb_update(char
nb);</p></td>
</tr>
<tr>
<td><p><code>     Copy the internal sprite attribute table</code><br />
<code>     to the video ram. This will refresh sprites</code><br />
<code>     on the screen. Use this function regularly</code><br />
<code>     to update the sprite display. The best place</code><br />
<code>     to call satb_update() is after every vsync()</code><br />
<code>     call, but no need to call satb_update if you</code><br />
<code>     didn't change any sprite attribute.</code></p>
<p><code>     'nb' specifys the number of sprite to refresh;</code><br />
<code>     starting from sprite 0. By default the library</code><br />
<code>     refreshes only the sprites you use, but if you</code><br />
<code>     need to implicitely refresh a certain number</code><br />
<code>     of sprites then you can use 'nb'.</code></p></td>
</tr>
</tbody>
</table>

## spr_set

| void spr_set(char num); |
|-------------------------------------------------------------------------|
| `     Select sprite 'num' (0-63) as the current sprite.`                |

## spr_x

<table>
<thead>
<tr>
<th><p>void spr_x(int
value);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the x coordinate of the current sprite.</code></p>
<p><code>     Negative values will make the sprite disappear</code><br />
<code>     under the left border, while values higher than</code><br />
<code>     the screen width will make it disappear under</code><br />
<code>     the right border.</code></p></td>
</tr>
</tbody>
</table>

## spr_y

| void spr_y(int value); |
|-------------------------------------------------------------------------|
| `     Set the y coordinate of the current sprite.`                      |

## spr_pattern

<table>
<thead>
<tr>
<th><p>void spr_pattern(int
vaddr);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the pattern address in video memory of</code><br />
<code>     the current sprite.</code></p></td>
</tr>
</tbody>
</table>

## spr_ctrl

<table>
<thead>
<tr>
<th><p>void spr_ctrl(char mask,
char value);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set different attributes of the current sprite.</code></p>
<p><code>     With this function you can change the sprite</code><br />
<code>     size (16x16, 32x32, ...) and the sprite</code><br />
<code>     orientation (horizontal/vertical flipping).</code></p></td>
</tr>
</tbody>
</table>

## spr_pal

| void spr_pal(char pal); |
|-------------------------------------------------------------------------|
| `     Set the palette-block index (0-15) of the current sprite.`        |

## spr_pri

<table>
<thead>
<tr>
<th><p>void spr_pri(char
pri);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the priority of the current sprite. '0' will make</code><br />
<code>     it appear behind the background (through color 0),</code><br />
<code>     '1' will make it appear in front of the background.</code></p></td>
</tr>
</tbody>
</table>

## spr_get_x

| ??? spr_get_x(void);         |
|-------------------------------------------------------|
| `     Return the x coordinate of the current sprite.` |

## spr_get_y

| ??? spr_get_y(void);         |
|-------------------------------------------------------|
| `     Return the y coordinate of the current sprite.` |

## spr_get_pal

<table>
<thead>
<tr>
<th><p>char
spr_get_pal(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Return the palette-block index (0-15) of the current</code><br />
<code>     sprite.</code></p></td>
</tr>
</tbody>
</table>

## spr_get_pattern

<table>
<thead>
<tr>
<th><p>??? spr_get_pattern(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Return the pattern address in video memory of</code><br />
<code>     the current sprite.</code></p></td>
</tr>
</tbody>
</table>

## spr_hide

<table>
<thead>
<tr>
<th><p>void
spr_hide(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void spr_hide(char
num);</p></td>
</tr>
<tr>
<td><p><code>     Without parameters this function will hide the current</code><br />
<code>     sprite. Use 'num' to hide a different sprite than</code><br />
<code>     the current one.</code></p></td>
</tr>
</tbody>
</table>

## spr_show

<table>
<thead>
<tr>
<th><p>void
spr_show(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void spr_show(char
num);</p></td>
</tr>
<tr>
<td><p><code>     Show a sprite that has been hidden using the spr_hide()</code><br />
<code>     function.</code></p></td>
</tr>
</tbody>
</table>
