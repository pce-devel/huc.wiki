NOTE: This section is incomplete and derived from the magic kit
pages: [Magic Kit
Documentation](http://www.magicengine.com/mkit/doc.html)

# Documentation Overview

The names of macros in the documentation are in all uppercase letters.
When using them, they should start with a period and be all lower case.

Example :

         .if DEBUG
           ldx   #0
           ldy   #4
           print "entering main loop..."
          .endif
     loop:
          ...

# Conditional

## IF

<table>
<thead>
<tr>
<th><p>IF</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>Conditional assembly directive.</code><br />
<code>This directive will evaluate the supplied expression and then turn conditional assembly</code><br />
<code> on or off depending on the result. If the result is null, conditional assembly is turned off,</code><br />
<code> and on if the result is non null.</code></p></td>
</tr>
<tr>
<td><p><code> Example :</code><br />
<br />
<code>         .if DEBUG</code><br />
<code>           ldx   #0</code><br />
<code>           ldy   #4</code><br />
<code>           print "entering main loop..."</code><br />
<code>          .endif</code><br />
<code>  loop:</code><br />
<code>          ...</code></p></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><p>IF</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><code>Conditional assembly directive.</code><br />
<code>This directive will evaluate the supplied expression and then turn conditional assembly on or off depending on the result. If the result is null, conditional assembly is turned off, and on if the result is non null.</code></p></td>
</tr>
<tr>
<td><p><code> Example :</code><br />
<br />
<code>         .if DEBUG</code><br />
<code>           ldx   #0</code><br />
<code>           ldy   #4</code><br />
<code>           print "entering main loop..."</code><br />
<code>          .endif</code><br />
<code>  loop:</code><br />
<code>          ...</code></p></td>
</tr>
</tbody>
</table>
