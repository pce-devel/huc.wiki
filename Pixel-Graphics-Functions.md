# Pixel Graphics Functions

`  The Pixel Graphics functions allow the HuC programmer to plot pixels`  
`  directly to the screen.  However, bear in mind that these functions`  
`  are slow and are not suited for applications where high performance`  
`  is required.`

## gfx_setbgpal

<table>
<thead>
<tr>
<th><p>void
gfx_setbgpal(char bgcolor); [ 3.04+
]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Set default BG palette group to bgcolor.</code><br />
<code>   Used by gfx_init().</code></p>
<p><code>   Example: 'gfx_setbgpal(5)' before gfx_init() will cause the gfx_*()</code><br />
<code>            functions to use the BG palette entries from $50 through $5F</code></p></td>
</tr>
</tbody>
</table>

## gfx_init

<table>
<thead>
<tr>
<th><p>void gfx_init(int
vaddr); [ 3.04+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Initialize screen to point to sequential graphics tiles, located</code><br />
<code>   starting at address 'vaddr' in VRAM.</code></p></td>
</tr>
</tbody>
</table>

## gfx_clear

<table>
<thead>
<tr>
<th><p>void gfx_clear(int
vaddr); [ 3.04+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Clear graphical screen.</code><br />
<code>   Starting at address 'vaddr' in VRAM, this function sets sequential</code><br />
<code>   tiles in VRAM to all zeroes, with a size based on the virtual map.</code></p></td>
</tr>
</tbody>
</table>

## gfx_plot

<table>
<thead>
<tr>
<th><p>void gfx_plot(int
x, int y, int color); [
3.04+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Set a pixel at (x,y) to color listed.</code><br />
<code>   'color' should be avalue between 0 and 15.</code></p></td>
</tr>
</tbody>
</table>

## gfx_point

|char gfx_point(int x, int y); \[ 3.04+ \] |
|----|
| `   Return the color of the pixel at (x,y).` |

## gfx_line

<table>
<thead>
<tr>
<th><p>void gfx_line(int
x1, int y1, int x2,
int y2, int color); [
3.11+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Draw a line from (x1,y1) to (x2,y2) in color listed.</code><br />
<code>   'color' should be avalue between 0 and 15.</code></p></td>
</tr>
</tbody>
</table>
