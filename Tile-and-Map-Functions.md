# Tile and Map Functions

## set_tile_data

<table>
<thead>
<tr>
<th><p>void
set_tile_data(char *tile_ex); [ 3.20+
]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void
set_tile_data(char *tile_data,
int nb_tile, char
*pal_ref);</p></td>
</tr>
<tr>
<td><p><code>    Define an array of tile to be used by all the tile</code><br />
<code>    and map functions. 'tile_data' is the address of</code><br />
<code>    the tile graphics data in memory, 'nb_tile' is</code><br />
<code>    the number of tile (max. 255), and 'pal_ref' is</code><br />
<code>    the address of a palette-index array to use</code><br />
<code>    for tiles; each tile has its own palette index</code><br />
<code>    attached to it (note that palette indexes must be</code><br />
<code>    shifted to the left by four bits, ie. 0x40 for</code><br />
<code>    palette index 4).</code></p>
<p><code>    The new 1-parameter form is used together with #inctile_ex()</code><br />
<code>    or #incchr_ex() directives, where all other relevant data is</code><br />
<code>    already conveyed in the #incxxx_ex() directive.  Also, this</code><br />
<code>    form automatically recognizes whether it is being used with</code><br />
<code>    8x8 (incchr_ex) or 16x16 (inctile_ex) tiles.</code></p></td>
</tr>
</tbody>
</table>

## load_tile

<table>
<thead>
<tr>
<th><p>void load_tile(int
vaddr);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Load tile graphics data in video memory, at address</code><br />
<code>    'vaddr'. You must first have defined a tile array with</code><br />
<code>    set_tile_data() before using this function.</code></p></td>
</tr>
</tbody>
</table>

## put_tile

<table>
<thead>
<tr>
<th><p>void put_tile(int
num, int vaddr);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void put_tile(int
num, char x, char
y);</p></td>
</tr>
<tr>
<td><p><code>    Put individual tiles on the screen, either directly</code><br />
<code>    at video memory location 'vaddr', or at screen coordinates</code><br />
<code>    'x/y' (in tile unit). 'num' is a tile index in the tile</code><br />
<code>    array defined by the most recent call to set_tile_data().</code></p></td>
</tr>
</tbody>
</table>

## map_put_tile

<table>
<thead>
<tr>
<th><p>void
map_put_tile(char x, char
y, char tile); [ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
</tr>
<tr>
<td><p><code>    Modifies the map data (sets a map element to a new tile ID), but</code><br />
<code>    works only when the map is stored in RAM - ie. a Super CDROM game</code><br />
<code>    which is loaded into RAM, and executes there.  'x' and 'y' are</code><br />
<code>    specified in the same units as map_get_tile() (ie. pixels, not tiles).</code></p></td>
</tr>
</tbody>
</table>

## get_tile

<table>
<thead>
<tr>
<th><p>char get_tile(char
x, char y); [ 1.5 - 3.11, RENAMED IN 3.20
]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return the tile index as defined in the tile array used in the most</code><br />
<code>    recent call to set_tile_data(). The 'x/y' argument is in pixel</code><br />
<code>    units, unlike the put_tile functions and thus this function is ideal</code><br />
<code>    for colision routines.</code></p></td>
</tr>
</tbody>
</table>

## map_get_tile

<table>
<thead>
<tr>
<th><p>char
map_get_tile(char x, char
y); [ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return the tile index as defined in the tile array used in the most</code><br />
<code>    recent call to set_tile_data(). The 'x/y' argument is in tile</code><br />
<code>    units, unlike the put_tile functions and thus this function is ideal</code><br />
<code>    for colision routines.</code></p></td>
</tr>
</tbody>
</table>

## set_map_data

<table>
<thead>
<tr>
<th><p>void
set_map_data(char *map,
char w, char h);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Define a tile-index map to be used by load_map().</code><br />
<code>    'map' is the address of a map of width 'w' (max. 255)</code><br />
<code>    and of height 'h' (max. 255).</code></p></td>
</tr>
</tbody>
</table>

## load_map

<table>
<thead>
<tr>
<th><p>void load_map(char
sx, char sy, int mx,
int my, char w,
char h);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Load a part of a map on the screen. 'sx' and 'sy' are</code><br />
<code>    screen coordinates (in tile unit; 16 pixels), 'mx' and 'my'</code><br />
<code>    are position in the map, and 'w' and 'h' are respectively</code><br />
<code>    the number of tile-index to load horizontaly and verticaly.</code><br />
<code>    This function doesn't do any screen clipping, so you must</code><br />
<code>    not pass incorrect or too big screen coordinates to it,</code><br />
<code>    that would corrupt the video memory.</code></p></td>
</tr>
</tbody>
</table>

## scroll

<table>
<thead>
<tr>
<th><p>void scroll(char
num, int x, int y,
char top, char bottom,
char disp);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Define screen window 'num'. Up to four window can be defined.</code><br />
<code>    'top' and 'bottom' are the screen top and bottom limits</code><br />
<code>    of the window (limits are included in the window area).</code><br />
<code>    'disp' controls the type of the window, if bit 7 is set</code><br />
<code>    background graphics will be displayed in this window,</code><br />
<code>    and if bit 6 is set sprites will also be displayed.</code><br />
<code>    If none of these bits are set the window will stay blank.</code><br />
<code>    'x' and 'y' are the top-left coordinates of the area</code><br />
<code>    in the virtual screen that will be displayed in</code><br />
<code>    the window.</code></p></td>
</tr>
</tbody>
</table>

## scroll_disable

| void scroll_disable(char num); \[ 1.5+ \] |
|----|
| `    Disable scrolling for the screen window 'num'.` |
