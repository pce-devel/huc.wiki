# Video Functions

## disp_off

| void disp_off(void); |
|------------------------------------------------------------------------|
| `     Blank the display.`                                              |

## disp_on

| void disp_on(void); |
|-----------------------------------------------------------------------|
| `     Enable display output.`                                         |

## cls

<table>
<thead>
<tr>
<th><p>void
cls(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void cls(int
val);</p></td>
</tr>
<tr>
<td><p><code>     Clear all the screen. Without parameters the screen</code><br />
<code>     is filled with a space character, else it's filled</code><br />
<code>     with the bat-value given as argument.</code></p></td>
</tr>
</tbody>
</table>

## vsync

<table>
<thead>
<tr>
<th><p>void
vsync(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void vsync(char
nb_frame);</p></td>
</tr>
<tr>
<td><p><code>     Synchronize your program to the video vertical blanking</code><br />
<code>     signal (VBL), which is 1/60th of a second.</code></p>
<p><code>     Without parameters this function return as soon as</code><br />
<code>     a VBL signal has been received, else your program will</code><br />
<code>     be synchronized to the number of frame you requested.</code><br />
<code>     So for example to run your game at 20fps, just use</code><br />
<code>     vsync(3) at the end of your game loop.</code></p></td>
</tr>
</tbody>
</table>

## vreg

<table>
<thead>
<tr>
<th><p>void vreg(char
idx);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void vreg(char idx,
int val);</p></td>
</tr>
<tr>
<td><p><code>     This function gives you direct access to the video</code><br />
<code>     processor (VDC) registers. The first form of this function</code><br />
<code>     is used to just select a VDC register (for custom accesses),</code><br />
<code>     and the second is used to set the value of a register</code><br />
<code>     (it also selects this register).</code></p></td>
</tr>
</tbody>
</table>

## vram_addr

<table>
<thead>
<tr>
<th><p>char vram_addr(char x,
char y);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Simple function to return the screen video memory address</code><br />
<code>     of the character located at position x/y.</code></p></td>
</tr>
</tbody>
</table>

## set_screen_size

<table>
<thead>
<tr>
<th><p>void set_screen_size(char
size);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Change the virtual screen size. By default the startup</code><br />
<code>     code initialize a virtual screen of 64 characters wide</code><br />
<code>     and 32 character tall, but other values are possible,</code><br />
<code>     namely : 32x32, 128x32, 32x64, 64x64, or 128x64.</code></p>
<p><code>     More the virtual screen is big, less video memory</code><br />
<code>     you have for your graphics (font, tiles, sprites).</code></p></td>
</tr>
</tbody>
</table>

## load_vram

<table>
<thead>
<tr>
<th><p>void load_vram(int
vaddr, int *data, int
nb);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Generic function to load data (BAT, CG, sprites)</code><br />
<code>     in video memory, at address 'vaddr'.</code></p>
<p><code>     'nb' is the number of 16-bit words to load.</code></p></td>
</tr>
</tbody>
</table>

## load_bat

<table>
<thead>
<tr>
<th><p>void load_bat(int vaddr,
int *bat_data, char w,
char h);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Load a rectangular character attribute table (BAT)</code><br />
<code>     of width 'w' and of height 'h' in video memory,</code><br />
<code>     at address 'vaddr'.</code></p></td>
</tr>
</tbody>
</table>

## load_background

<table>
<thead>
<tr>
<th><p>void load_background(char
*gfx, int *pal, int *bat,
char width, char height);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     This function is an all-in-one function, it is used</code><br />
<code>     to display a whole background image on the screen, like</code><br />
<code>     a game title image. It will load BG character data,</code></p>
<p><code>     it will load the palette, and finaly if will load the BAT.</code></p>
<p><code>     Use it with directives #incchr, #incpal and #incbat</code><br />
<code>     to manage the different type of data. The BG character</code><br />
<code>     data will be stored at address 0x1000 to 0x5000 in video</code><br />
<code>     memory.</code></p></td>
</tr>
</tbody>
</table>

## set_xres

<table>
<thead>
<tr>
<th><p>void set_xres(int xres);
[ 1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void set_xres(int
x_resolution, int color_correct_flag); [ 3.11+
]</p></td>
</tr>
<tr>
<td><p><code>     Change the horizontal resolution to 'xres' (in pixels).</code><br />
<code>     This changes the video controller's registers to display</code><br />
<code>     more pixels on the screen; it does not affect virtual</code><br />
<code>     calculations.</code></p>
<p><code>     color_correct_flag indicates what kind of smoothing must be</code><br />
<code>     used, XRES_SHARP or XRES_SOFT.</code></p>
<p><code>     The 5MHz pixel clock will be used up to horizontal resolutions</code><br />
<code>     of 268.  7 MHz pixel clok will be used up to 356.  10MHz pixel clock</code><br />
<code>     will be used beyond this.  Maximum visible resolution seems to be</code><br />
<code>     about 512.</code></p></td>
</tr>
</tbody>
</table>
