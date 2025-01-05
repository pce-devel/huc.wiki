# CDROM Functions

## cd_reset

| void cd_reset(void); \[ 3.01+ \] |
|----|
| `    Reset the CDROM drive, and stop motor` |

## cd_pause

<table>
<thead>
<tr>
<th><p>void cd_pause(void);
[ 3.01+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Pause the CDROM drive during play of an audio track.</code></p>
<p><code>    Probably most useful if the player pauses the game in the middle of</code><br />
<code>    a level which is synchronized to music.</code></p></td>
</tr>
</tbody>
</table>

## cd_unpause

| void cd_unpause(void); \[ 3.02+ \] |
|----|
| `    Continue the CDROM audio audio track after pause.` |

## cd_status

<table>
<thead>
<tr>
<th><p>char cd_status(int mode);
[ 3.20+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Checks status of CDROM device.</code></p>
<p><code>    Valid Mode   Meaning           Return value &amp; meaning</code><br />
<code>    ----------   -------           ----------------------</code><br />
<code>       0         Drive Busy Check   0     = Drive Not Busy</code><br />
<code>                                    other = Drive Busy</code><br />
<code>       other     Drive Ready Check  0     = Drive Ready</code><br />
<code>                                    other = Sub Error Code</code></p></td>
</tr>
</tbody>
</table>

## cd_playtrk

<table>
<thead>
<tr>
<th><p>char cd_playtrk(int start,
int end, int mode); [ 3.01+
]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Play one or more CDROM audio tracks in a few different modes.</code></p>
<p><code>    This will not play 'end' track, so 'end' &gt;= 'start'+1.  If you wish to</code><br />
<code>    play until end of disc (or if 'start' track is final track), then set</code><br />
<code>    'end' to value 'CDPLAY_ENDOFDISC'.</code></p>
<p><code>    Attempts to play data tracks will not play, and will return non-zero</code><br />
<code>    error code.</code></p>
<p><code>     Valid modes          Meaning</code><br />
<code>     -----------          -------</code><br />
<code>     CDPLAY_MUTE        Plays audio without sound (muted)</code><br />
<code>     CDPLAY_REPEAT      Plays audio, repeating when track(s) complete</code><br />
<code>     CDPLAY_NORMAL      Plays audio only until completion of track(s)</code></p></td>
</tr>
</tbody>
</table>

## cd_playmsf

<table>
<thead>
<tr>
<th><p>void cd_playmsf(int
strt_m, int strt_s, int strt_f,
int end_m, int end_s,
int end_f, int mode); [ 3.02+
]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Play CDROM audio in a few different modes, as above.</code><br />
<code>    M/S/F = minute/second/frame indexing technique.</code><br />
<code>    (Note: there are 75 frames per second)</code><br />
<code>    (See cd_plytrk() for valid values of 'mode')</code></p></td>
</tr>
</tbody>
</table>

## cd_getver

<table>
<thead>
<tr>
<th><p>int cd_getver(void);
[ 3.01+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Returns CDROM system card version number in BCD.</code><br />
<code>    (ie. Japanese Super System card = 0x0300, American Duo = 0x301)</code></p></td>
</tr>
</tbody>
</table>

## cd_numtrk

| char cd_numtrk(void); \[ 3.02+ \] |
|----|
| `    Returns number of tracks on CD.` |

## cd_trktype

<table>
<thead>
<tr>
<th><p>char cd_trktype(int
track); [ 3.02+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Returns type of track indicated.</code></p>
<p><code>    Valid values are:</code><br />
<code>     - CDTRK_AUDIO</code><br />
<code>     - CDTRK_DATA</code></p></td>
</tr>
</tbody>
</table>

## cd_trkinfo

<table>
<thead>
<tr>
<th><p>int cd_trkinfo(int track,
char * min, char * sec,
char * frame); [ 3.10+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Given track number:</code><br />
<code>    - Returns type of track indicated (see cd_trktype() ).</code><br />
<code>    - Fills min/sec/frame values (char size, but must be sent as addresses)</code><br />
<code>      with the starting point for the track</code><br />
<code>    - If track == 0, track type is undefined but min/sec/frame is the</code><br />
<code>      end of the final track (ie. end of disc)</code></p></td>
</tr>
</tbody>
</table>

## cd_loaddata

<table>
<thead>
<tr>
<th><p>char cd_loaddata(int
ovl_idx, int sector_offset, farptr destaddr,
int bytes); [ 3.10+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Read data from CDROM into area (or overlay 'const' or other data)</code><br />
<code>    specified by 'destaddr', for a length of 'bytes'.</code></p>
<p><code>    Read it from the overlay segment specified by 'ovl_idx', with sector</code><br />
<code>    offset (ie. multiples of 2048 bytes) of 'sector_offset'.</code></p>
<p><code>    Non-zero return values indicate errors.</code></p></td>
</tr>
</tbody>
</table>

## cd_loadvram

<table>
<thead>
<tr>
<th><p>char cd_loadvram(int
ovl_idx, int sector_offset, int
vramaddr, int bytes); [ 3.10+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Read data from CDROM directly into video RAM at address specified</code><br />
<code>    by 'destaddr', for a length of 'bytes'.  Note that 2 bytes are required</code><br />
<code>    to fill one VRAM word.</code></p>
<p><code>    Read it from the overlay segment specified by 'ovl_idx', with sector</code><br />
<code>    offset (ie. multiples of 2048 bytes) of 'sector_offset'.</code></p>
<p><code>    Non-zero return values indicate errors.</code></p></td>
</tr>
</tbody>
</table>

## cd_execoverlay

<table>
<thead>
<tr>
<th><p>char cd_execoverlay(int
ovl_idx); [ 3.10+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Load program overlay specified by 'ovl_idx', and execute it.</code></p>
<p><code>    If an error occurs during loading, the previous context (ie. the overlay</code><br />
<code>    running until that moment) is reloaded and an error value is returned</code><br />
<code>    to the program.</code></p></td>
</tr>
</tbody>
</table>

## cd_fade

<table>
<thead>
<tr>
<th><p>char cd_fade(char type);
[ 3.10+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Fades CD-ROM or ADPCM audio out and remains muted until cancelled.  </code></p>
<p><code>    No return value.</code></p>
<p><code>    Type           Byte value    Meaning           </code><br />
<code>    ----------     ----------    ---------          </code><br />
<code>    CDFADE_CANCEL    0x00        Cancels fade</code><br />
<code>    CDFADE_PCM6      0x08        6.0 second fade of CD audio</code><br />
<code>    CDFADE_ADPCM6    0x0A        6.0 second fade of ADPCM</code><br />
<code>    CDFADE_PCM2      0x0C        2.5 second fade of CD audio</code><br />
<code>    CDFADE_ADPCM2    0x0E        2.5 second fade of ADPCM       </code></p></td>
</tr>
</tbody>
</table>
