# ADPCM Functions

## ad_reset

| void ad_reset(void); \[ 3.02+ \] |
|----|
| ` Resets ADPCM hardware.` |

## ad_stop

| void ad_stop(void); \[ 3.21+ \] |
|----|
| ` Stop playing adpcm.` |

## ad_stat

<table>
<thead>
<tr>
<th><p>int ad_stat(void); [
3.21+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Returns current adpcm status. Return FALSE(0) if adpcm</code><br />
<code>    playing isn't in progress else non zero value.</code></p></td>
</tr>
</tbody>
</table>

## ad_trans

<table>
<thead>
<tr>
<th><p>char ad_trans(int
ovl_index, int sect_offset, char
nb_sectors, int ad_addr); [ 3.21+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Transfer data from CDROM into adpcm buffer.</code></p>
<p><code>    Read it from the overlay segment specified by 'ovl_idx', with sector</code><br />
<code>    offset (ie. multiples of 2048 bytes) of 'sect_offset'.</code></p>
<p><code>    Read 'nb_sectors' sectors and store data into adpcm buffer starting</code><br />
<code>    from offset 'ad_addr'.</code></p>
<p><code>    Non-zero return values indicate errors.</code></p></td>
</tr>
</tbody>
</table>

## ad_read

<table>
<thead>
<tr>
<th><p>char ad_read(int ad_addr,
char mode, int buf,
int bytes); [ 3.21+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Read data from the adpcm buffer.</code><br />
<code>    Read 'bytes' bytes starting at offset 'ad_addr' in adpcm buffer.</code><br />
<code>    The mode 'mode' determines the meaning of the 'buf' offset.</code></p>
<p><code>     Valid modes          Meaning of 'buf'</code><br />
<code>     -----------          ----------------</code><br />
<code>     0                  Offset in the mapped ram.</code><br />
<code>     2-6                Directly into memory mapped to MMR #'mode'</code><br />
<code>     0xFF               Offset in video ram.</code></p>
<p><code>    Non-zero return values indicate errors.</code></p></td>
</tr>
</tbody>
</table>

## ad_write

<table>
<thead>
<tr>
<th><p>char ad_write(int ad_addr,
char mode, int buf,
int bytes); [ 3.21+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Write data into the adpcm buffer.</code><br />
<code>    Write 'bytes' bytes starting at offset 'ad_addr' in adpcm buffer.</code><br />
<code>    The mode 'mode' determines the meaning of the 'buf' offset.</code></p>
<p><code>     Valid modes          Meaning of 'buf'</code><br />
<code>     -----------          ----------------</code><br />
<code>     0                  Offset in the mapped ram.</code><br />
<code>     2-6                Directly into memory mapped to MMR #'mode'</code><br />
<code>     0xFF               Offset in video ram.</code></p>
<p><code>    Non-zero return values indicate errors.</code></p></td>
</tr>
</tbody>
</table>

## ad_play

<table>
<thead>
<tr>
<th><p>char ad_play(int ad_addr,
int bytes, char freq,
char mode); [ 3.21+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>     Play adpcm sound from data loaded in the adpcm buffer.</code><br />
<code>     Start playing from 'ad_addr' offset in the adpcm buffer, for 'bytes' bytes.</code><br />
<code>     The frequency used for playback is computed from 'freq' using the</code><br />
<code>     following formula : real_frequency_in_khz = 32 / (16 - 'freq'). Valid range</code><br />
<code>     for 'freq' is 0-15.</code><br />
<code>     If bit 0 of 'mode' is on, values of 'ad_addr', 'bytes' and 'freq' from</code><br />
<code>     the previous ad_play call are reused.</code><br />
<code>     If bit 7 of 'mode' is on, playback loops instead of stopping at the end</code><br />
<code>     of the range.</code></p></td>
</tr>
</tbody>
</table>
