# Font Functions

## set_font_color

<table>
<thead>
<tr>
<th><p>void set_font_color(char
fg, char bg);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the default font foreground and background colors</code><br />
<code>     (colors range from 0 to 15). Changes won't take effect</code><br />
<code>     immediately, you must re-load the font by calling</code><br />
<code>     load_default_font().</code></p></td>
</tr>
</tbody>
</table>

## set_font_pal

| void set_font_pal(char pal); |
|----|
| `     Set the font palette index (0-15).` |

## set_font_addr

<table>
<thead>
<tr>
<th><p>void set_font_addr(int
vaddr);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Set the font address in video memory.</code></p>
<p><code>     Use this function to change the current font;</code><br />
<code>     to use several font on the same screen, or when</code><br />
<code>     you load yourself a font and need to tell the</code><br />
<code>     library where it is.</code></p></td>
</tr>
</tbody>
</table>

## get_font_pal

| ??? get_font_pal(void); |
|--------------------------------------------------|
| `     Return the current font palette index.`    |

## get_font_addr

| ??? get_font_addr(void);       |
|---------------------------------------------------------|
| `     Return the current font address in video memory.` |

## load_default_font

<table>
<thead>
<tr>
<th><p>void
load_default_font(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void
load_default_font(char num);</p></td>
</tr>
<tr>
<td><p>void
load_default_font(char num, int
vaddr);</p></td>
</tr>
<tr>
<td><p><code>     Load a default font in video memory. Without parameters</code><br />
<code>     the first default font is loaded just above the</code><br />
<code>     BAT in video memory; usualy it's address 0x800.</code></p>
<p><code>     Otherwise you can select the font number, and eventualy</code><br />
<code>     the address in video memory.</code></p>
<p><code>     In its current implementation the library support only</code><br />
<code>     one default font, but in the future more fonts could</code><br />
<code>     be available.</code></p></td>
</tr>
</tbody>
</table>

## load_font

<table>
<thead>
<tr>
<th><p>void load_font(char
*font, char nb_char);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void load_font(char
*font, char nb_char,
int vaddr);</p></td>
</tr>
<tr>
<td><p><code>     Load a custom font in video memory. Used together</code><br />
<code>     with the #incchr directive it will allow you to load</code><br />
<code>     a font from a PCX file. Note that custom fonts are</code><br />
<code>     colored fonts, so they won't be affected by any</code><br />
<code>     previous call to set_font_color().</code></p>
<p><code>     The number of character to load range from 0 to 224,</code><br />
<code>     ASCII characters 0 to 31 are never used, and can't</code><br />
<code>     be defined, you must start your font at the space</code><br />
<code>     character, which is ASCII code 32.</code></p>
<p><code>     If you don't implicitely give a video memory address,</code><br />
<code>     the function will load your font just above</code><br />
<code>     the BAT (usualy it's address 0x800).</code></p></td>
</tr>
</tbody>
</table>
