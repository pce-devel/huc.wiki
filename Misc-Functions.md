# Misc. Functions

## clock_reset

<table>
<thead>
<tr>
<th><p>void
clock_reset(void); [ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Reset the internal clock's hour, minute, second, and 'tick'</code><br />
<code>   counters to zero.</code></p></td>
</tr>
</tbody>
</table>

## clock_hh / clock_mm / clock_ss / clock_tt

<table>
<thead>
<tr>
<th><p>char
clock_hh(void);</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>char
clock_mm(void);</p></td>
</tr>
<tr>
<td><p>char
clock_ss(void);</p></td>
</tr>
<tr>
<td><p>char
clock_tt(void);</p></td>
</tr>
<tr>
<td><p><code>   Return the number of hours, minutes, seconds, or 'ticks'</code><br />
<code>   (one VSYNC interval, or 1/6th of a second) since the last</code><br />
<code>   clock_reset().</code></p>
<p><code>   Note: the accuracy of this clock is off by about 2 seconds per hour,</code><br />
<code>         due to the fact that NTSC VSYNC frequency is 59.97Hz, rather</code><br />
<code>         than 60Hz</code></p></td>
</tr>
</tbody>
</table>

## poke / pokew

<table>
<thead>
<tr>
<th><p>void poke(int
offset, char val); [ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void pokew(int
offset, int val);</p></td>
</tr>
<tr>
<td><p><code>   Write 'val' value at memory location 'offset'.</code><br />
<code>   poke() is char-sized access, whereas pokew() is word-sized.</code></p>
<p><code>   This function can be used to access the hardware</code><br />
<code>   I/O ports located at 0x0000 to 0x1FFF.</code></p></td>
</tr>
</tbody>
</table>

## peek / peekw / farpeekb / farpeekw

<table>
<thead>
<tr>
<th><p>char peek(int
offset); [ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>int peekw(int
offset);</p></td>
</tr>
<tr>
<td><p>char
farpeekb(farptr offset);</p></td>
</tr>
<tr>
<td><p>int farpeekw(farptr
offset);</p></td>
</tr>
<tr>
<td><p><code>   Read the content of memory location 'offset'.</code><br />
<code>   peek() is char-sized access, whereas peekw() is word-sized.</code></p></td>
</tr>
</tbody>
</table>

## farmemget

| void farmemget(void \*dst, far void \*base, int len); \[ 3.20+ \] |
|----|
| `   Copy 'len' bytes of memory location 'base' into 'dest'.` |

## rand

| #0000AA\]int rand(void); \[ 3.20+ \] |
|----|
| `   Return a 16-bit random number.` |

## srand / srand32

<table>
<thead>
<tr>
<th><p>void srand(int
seed); [ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>void srand32(int
seed1, int seed2); [ 3.20+ ]</p></td>
</tr>
<tr>
<td><p><code>   Change the random seed. You can use this function to improve randomness by</code><br />
<code>   giving a value based on when the player press start first for example.</code></p></td>
</tr>
</tbody>
</table>

## random

|char random(char max); \[ 3.20+ \] |
|----|
| `   Return a random value between 0 and max-1.` |
