# Palette Functions

## set_color

<table>
<thead>
<tr>
<th><p>void set_color(int num,
int rgb);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the specified color (0-511) to the given rgb-value.</code></p>
<p><code>     </code><a href="set_color"
title="wikilink"><code> Extended Documentation</code></a></p></td>
</tr>
</tbody>
</table>

## set_color_rgb

<table>
<thead>
<tr>
<th><p>void set_color_rgb(int
num, char r, char g,
char b);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the specified color to the given rgb component</code><br />
<code>     values. This function is easier to use than set_color(),</code><br />
<code>     but it is slower.</code></p></td>
</tr>
</tbody>
</table>

## get_color

| int get_color(int num); |
|-------------------------------------------------------------------------|
| `     Retrieve the rgb-value of the specified color.`                   |

## load_palette

<table>
<thead>
<tr>
<th><p>void load_palette(char
pal_num, int *pal, char
nb_pal);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Load one or more 16-color palette-blocks at once.</code></p>
<p><code>     'pal_num' is the index of the first block (0-31)</code><br />
<code>     to load, and 'nb_pal' the number of block.</code></p>
<p><code>     This function can be used to load palette defined</code><br />
<code>     using #defpal or included with #incpal directive.</code></p></td>
</tr>
</tbody>
</table>

## set_sprpal

<table>
<thead>
<tr>
<th><p>void set_sprpal(char
pal_num, int *pal);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void set_sprpal(char
pal_num, int *pal, int
nb_pal);</p></td>
</tr>
<tr>
<td><p><code>     Exactly the same function has load_palette(),</code><br />
<code>     but this function offers direct access to sprite</code><br />
<code>     palette-blocks. Sprite palette-blocks are</code><br />
<code>     standard block number 16 to 31, but with this function</code><br />
<code>     you can simply access them with indexes 0 to 15.</code></p>
<p><code>     This function and set_bgpal() function make sprite</code><br />
<code>     and character palette-blocks manipulation easier;</code><br />
<code>     with them you don't have to know the real block indexes.</code></p>
<p><code>     Without the third arguments, the function loads</code><br />
<code>     only one block.</code></p></td>
</tr>
</tbody>
</table>

## set_bgpal

<table>
<thead>
<tr>
<th><p>void set_bgpal(char
pal_num, int *pal);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void set_bgpal(char
pal_num, int *pal, int
nb_pal);</p></td>
</tr>
<tr>
<td><p><code>     Same function as set_sprpal() but for character</code><br />
<code>     palette-blocks.</code></p></td>
</tr>
</tbody>
</table>
