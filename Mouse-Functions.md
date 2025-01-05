# Mouse Functions

## mouse_exists

<table>
<thead>
<tr>
<th><p>char
mouse_exists(void); [ 1.5+ ]</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>   Check whether a mouse is installed. Return true if it was detected</code><br />
<code>   during initialization.</code></p></td>
</tr>
</tbody>
</table>

## mouse_enable

| void mouse_enable(void); \[ 1.5+ \] |
|----|
| ` Turn on mouse. Return true if a mouse actually exists.` |

## mouse_disable

| void mouse_disable(void); \[ 1.5+ \] |
|----|
| ` Turn off mouse support.` |

## mouse_x

| int mouse_x(void); \[ 1.5+ \] |
|----|
| ` Return the horizontal delta of the mouse since last vsync.` |

## mouse_y

| int mouse_y(void); \[ 1.5+ \] |
|----|
| ` Return the vertical delta for the mouse since last vsync.` |
