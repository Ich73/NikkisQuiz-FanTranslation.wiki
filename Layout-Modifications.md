This page lists and explains all modifications to the (uncompressed) `.bjae` layout files. The original layout files are LZ11 compressed.

Navigation:
  1. [Quiz_Up](#quiz_up)

### Quiz_Up
The following modifications change the destination coordinates of the small digits in `Quiz_Up_Word.jtex` to match the translated text.
<table><thead>
<tr><th rowspan=2>Address</th><th colspan=2>Original</th><th colspan=2>Modified</th></tr>
<tr><th>Bytes</th><th>Meaning</th><th>Bytes</th><th>Meaning</th></tr>
</thead><tbody>
<tr>
  <td><code>0x5D94</code></td>
  <td><code>CA FF FF FF 13 00 00 00</code></td><td>dx=-54, dy=19</td>
  <td><code>00 00 00 00 1B 00 00 00</code></td><td>dx=0, dy=27</td>
</tr>
<tr>
  <td><code>0x5DB4</code></td>
  <td><code>F8 FF FF FF 13 00 00 00</code></td><td>dx=-8, dy=19</td>
  <td><code>0A 00 00 00 07 00 00 00</code></td><td>dx=10, dy=7</td>
</tr>
</tbody></table>

The next modification changes the destination coordinates of the big digits in `Quiz_Up_Word.jtex` to match the translated text.
<table><thead>
<tr><th rowspan=2>Address</th><th colspan=2>Original</th><th colspan=2>Modified</th></tr>
<tr><th>Bytes</th><th>Meaning</th><th>Bytes</th><th>Meaning</th></tr>
</thead><tbody>
<tr>
  <td><code>0x5DD4</code></td>
  <td><code>F1 FF FF FF 03 00 00 00</code></td><td>dx=-15, dy=3</td>
  <td><code>3E 00 00 00 06 00 00 00</code></td><td>dx=62, dy=6</td>
</tr>
<tr>
  <td><code>0x5DE4</code></td>
  <td><code>09 00 00 00 03 00 00 00</code></td><td>dx=9, dy=3</td>
  <td><code>4B 00 00 00 06 00 00 00</code></td><td>dx=75, dy=6</td>
</tr>
<tr>
  <td><code>0x5E04</code></td>
  <td><code>00 00 00 00 03 00 00 00</code></td><td>dx=0, dy=3</td>
  <td><code>3E 00 00 00 06 00 00 00</code></td><td>dx=62, dy=6</td>
</tr>
</tbody></table>
