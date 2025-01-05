# Backup RAM Functions

## bm_check

<table>
<thead>
<tr>
<th><p>char bm_check(void); [
1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return whether the backup ram is available.  </code></p>
<p><code>    0 = false</code><br />
<code>    1 = true</code></p></td>
</tr>
</tbody>
</table>

## bm_free

<table>
<thead>
<tr>
<th><p>int bm_free(void); [
1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return the number of free bytes available for user data.  The amount</code><br />
<code>    required for the data header and the necessary 2-byte termination are</code><br />
<code>    alreadt deducted from this amount.  The value returned is the number</code><br />
<code>    of bytes free for user data.</code></p>
<p><code>    </code><a href="bm_free"
title="wikilink"><code> Extended Documentation</code></a></p></td>
</tr>
</tbody>
</table>

## bm_size

<table>
<thead>
<tr>
<th><p>int bm_size(void); [
3.03+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return the total number of bytes in backup memory.</code></p>
<p><code>    This should be 2KB on actual systems, but backup memory will work with</code><br />
<code>    a value as large as 8KB, in case some strange hardware exists out there.</code></p></td>
</tr>
</tbody>
</table>

## bm_rawread

<table>
<thead>
<tr>
<th><p>char bm_rawread(int ptr);
[ 3.03+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Similar to peek(), but handles accesses to BRAM.</code></p>
<p><code>    Automatically handles mapping of memory and addresing range</code><br />
<code>    (ie. address doesn't need to be in the range $8000-$A000)</code></p></td>
</tr>
</tbody>
</table>

## bm_rawwrite

<table>
<thead>
<tr>
<th><p>void bm_rawwrite(int
offset, char val); [ 3.03+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Similar to poke(), but handles accesses to BRAM.</code></p>
<p><code>    Automatically handles mapping of memory and addresing range</code><br />
<code>    (ie. address doesn't need to be in the range $8000-$A000)</code></p></td>
</tr>
</tbody>
</table>

## bm_format

<table>
<thead>
<tr>
<th><p>char bm_format(void);
[ 1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Format the whole backup ram.  Does not format if data is already formatted.</code></p>
<p><code>    Actually, data aren't erased but header data reports so. You should be able</code><br />
<code>    to find old data in the bram using raw reads in the backup ram bank but not</code><br />
<code>    through the usual HuC functions.</code></p>
<p><code>    Return backup ram status as defined in the huc.h file.</code></p></td>
</tr>
</tbody>
</table>

## bm_exist

<table>
<thead>
<tr>
<th><p>char bm_exist(char* name);
[ 1.5+ / 3.03+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Check whether a backup ram file exists.</code><br />
<code>    Note: The return value changed in version 3.03 .</code></p>
<p><code>          Before 3.03, it would return the bm_error code ( 0 is OK, != 0 is bad ),</code><br />
<code>          but this did not match the sense of the function name.</code></p>
<p><code>          From 3.03 forward, it returns TRUE (!= 0) if good; FALSE (0) if bad.</code><br />
<code>          The error type can be retrieved from bm_errno().</code></p>
<p><code>    Note2: The name structure is not just an ASCII name; it begins with a</code><br />
<code>           2-byte "uniqueness ID" which is almost always 00 00, followed by</code><br />
<code>           10 bytes of ASCII name - which should be padded with trailing</code><br />
<code>           spaces.</code></p></td>
</tr>
</tbody>
</table>

## bm_sizeof

<table>
<thead>
<tr>
<th><p>int bm_sizeof(char* name);
[ 3.03+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return size of user data for a BRAM file with a given name</code></p>
<p><code>     </code><a href="bm_sizeof"
title="wikilink"><code> Extended Documentation</code></a></p></td>
</tr>
</tbody>
</table>

## bm_getptr

<table>
<thead>
<tr>
<th><p>int bm_getptr(int ptr,
char* name); [ 3.03+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Useful for browsing through the list of files in BRAM.</code></p>
<p><code>    Use 'BRAM_STARTPTR' for the first iteration, and it will return the name</code><br />
<code>    of this entry, and the next pointer in the list (to use for next iteration).</code></p>
<p><code>    When the return value is 0, there is no entry at the current location (ie.</code><br />
<code>    don't expect a name to be returned), and no subsequent entry.</code></p>
<p><code>    This one is easier to use than it sounds, so here's some sample code:</code></p>
<p><code>    char namebuf[13];</code><br />
<code>    int nextptr;</code><br />
<code>    int  line_cnt;</code><br />
<code>    namebuf[12] = 0;</code><br />
<code>    nextptr = BRAM_STARTPTR;</code><br />
<code>    line_cnt = 5;</code></p>
<p><code>    while (nextptr = bm_getptr(nextptr, namebuf) {</code><br />
<code>       put_string(&amp;namebuf[2], 2, line_cnt);</code><br />
<code>       put_number(bm_sizeof(namebuf), 4, 15, line_cnt);</code><br />
<code>       line_cnt++;</code><br />
<code>    }</code></p>
<p><code>    </code><a href="bm_getptr"
title="wikilink"><code> Extended Documentation</code></a></p></td>
</tr>
</tbody>
</table>

## bm_delete

| void bm_delete(char\* name); \[ 3.03+ \] |
|----|
| `    Delete BRAM entry with a given name.` |

## bm_write

<table>
<thead>
<tr>
<th><p>char bm_write(char *buf,
char *name, int offset,
int nb); [ 1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Write into the file named 'name'. Data to write are in the buffer 'buf'</code><br />
<code>    and 'nb' bytes are written from offset 'offset' in the buffer.</code></p>
<p><code>    Return backup ram status as defined in the huc.h file.</code></p></td>
</tr>
</tbody>
</table>

## bm_read

<table>
<thead>
<tr>
<th><p>char bm_read(char *buf,
char *name, int offset,
int nb); [ 1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Read 'nb' bytes from file named 'name' and put them into 'buf'. I'm</code><br />
<code>    not sure whether the 'offset' is relative to the buffer or the file ...</code></p>
<p><code>    Return backup ram status as defined in the huc.h file.</code></p></td>
</tr>
</tbody>
</table>

## bm_create

<table>
<thead>
<tr>
<th><p>char bm_create(char *name,
int size); [ 1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Create a new file names 'name' with a size of 'size' bytes.</code></p>
<p><code>    Return backup ram status as defined in the huc.h file.</code></p></td>
</tr>
</tbody>
</table>

## bm_errno

<table>
<thead>
<tr>
<th><p>char bm_errno(void); [
1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>    Return backup ram status as defined in the huc.h file. The error (or</code><br />
<code>    success) is relative to the last backup ram operation.</code></p></td>
</tr>
</tbody>
</table>

# Internal Backup RAM Functions

## bm_open

| void bm_open(char \*name); \[ 1.5+ \] |
|----|
| `    Obtain access to a named file.` |

## bm_enable

| void bm_enable(void); \[ 1.5+ \] |
|----|
| `    Enable the BRAM area and do a quick check.` |

## bm_disable

| void bm_disable(void); \[ 1.5+ \] |
|----|
| `    Handles the fixup of BRAM segment/locking.` |

## bm_unlock

| void bm_unlock(void); \[ 1.5+ \] |
|----|
| `    Handles only the map/unlock of the BRAM area.` |

## bm_checksum

| void bm_checksum(char \*fcb); \[ 1.5+ \] |
|----|
| `    internal function, not for direct use.` |

## bm_setup_ptr

| void bm_setup_ptr(char \*fcb, char \*buf, int offset, int nb); \[ 1.5+ \] |
|----|
| `    internal function, not for direct use.` |
