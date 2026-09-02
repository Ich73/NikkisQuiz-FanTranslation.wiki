This page lists and explains all modifications to the (uncompressed) `code.bin` file. The original code is RevLZ77 compressed.

Navigation:
  1. [Question Answer Buffer](#question-answer-buffer)
  2. [Hardcoded Texts](#hardcoded-texts)

### Question Answer Buffer
The original code only allows to render up to 14 characters of text for each answer to a quiz question. To fix this, the following modification changes the buffer size from 14 (0x0E) to 64 (0x40).
<table><thead>
<tr><th rowspan=2>Address</th><th colspan=2>Original</th><th colspan=2>Modified</th></tr>
<tr><th>Bytes</th><th>Disassembly</th><th>Bytes</th><th>Disassembly</th></tr>
</thead><tbody>
<tr>
  <td><code>0xAB124</code></td>
  <td><code>0E 30 A0 E3</code></td><td><code>mov r3, #0x0E</code></td>
  <td><code>40 30 A0 E3</code></td><td><code>mov r3, #0x40</code></td>
</tr>
</tbody></table>

### Hardcoded Texts
Some texts displayed in game are not stored in romfs files but are directly stored inside the code. The following modifications change the texts.

<table><thead>
<tr><th rowspan=2>Address</th><th>Original</th><th colspan=2><code>EN</code> English</th></tr>
<tr><th>Bytes</th><th>Bytes</th><th>Text</th></tr>
</thead><tbody>
<tr>
  <td><code>0x4436C</code></td>
  <td><code>BB 30 FC 30 ...</code></td>
  <td><code>44 00 65 00 ...</code></td>
  <td>Delete all saved data!</td>
</tr>
<tr>
  <td><code>0xBDB0C</code></td>
  <td><code>42 00 47 00 ...</code></td>
  <td><code>54 00 75 00 ...</code></td>
  <td>Turn background music on / off.</td>
</tr>
<tr>
  <td><code>0xBDB64</code></td>
  <td><code>53 00 45 00 ...</code></td>
  <td><code>54 00 75 00 ...</code></td>
  <td>Turn sound effects on / off.</td>
</tr>
<tr>
  <td><code>0xBDBB8</code></td>
  <td><code>AF 30 A4 30 ...</code></td>
  <td><code>43 00 68 00 ...</code></td>
  <td>Change the time limit for the quiz.</td>
</tr>
<tr>
  <td><code>0xBDC18</code></td>
  <td><code>1A 9E 6B 00 ...</code></td>
  <td><code>59 00 6F 00 ...</code></td>
  <td>Your progess will be lost.<br>Think carefully before you continue.</td>
</tr>
</tbody></table>
