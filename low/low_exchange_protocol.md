Low level exchange protocol
===========================
Exchange is carried out using packets with a length of 9 bytes.\
Number of report is always equals to zero.

Unknown/unused fields filled with zeros.

# Get Status
<table>
 <thead>
  <tr>
   <th>Offset</th>
   <th>Meaning</th>
   <th colspan="2">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>Report's number.</td>
   <td colspan="2">0</td>
  </tr>
  <tr>
   <td>1</td>
   <td rowspan="6">Module's ID.<br/>5 characters with null delimeter.</td>
   <td>0x30</td>
   <td rowspan="6">01234\0</td>
  </tr>
  <tr>
   <td>2</td>
   <td>0x31</td>
  </tr>
  <tr>
   <td>3</td>
   <td>0x32</td>
  </tr>
  <tr>
   <td>4</td>
   <td>0x33</td>
  </tr>
  <tr>
   <td>5</td>
   <td>0x34</td>
  </tr>
  <tr>
   <td>6</td>
   <td>0x00</td>
  </tr>
  <tr>
   <td>7</td>
   <td colspan="3">Unknown/Unused</td>
  </tr>
  <tr>
   <td>8</td>
   <td>Bitmask of all channels state</td>
   <td>0x03</td>
   <td>Channels 1 & 2 are active</td>
  </tr>
 </tbody>
</table>

# Set Module's ID
<table>
 <thead>
  <tr>
   <th>Offset</th>
   <th>Meaning</th>
   <th colspan="2">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>Report's number.</td>
   <td colspan="2">0</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Command</td>
   <td>0xfa</td>
   <td>Set Id</td>
  </tr>
  <tr>
   <td>2</td>
   <td rowspan="6">Module's ID.<br/>5 characters with null delimeter.</td>
   <td>0x41</td>
   <td rowspan="6">ABCDE\0</td>
  </tr>
  <tr>
   <td>3</td>
   <td>0x42</td>
  </tr>
  <tr>
   <td>4</td>
   <td>0x43</td>
  </tr>
  <tr>
   <td>5</td>
   <td>0x44</td>
  </tr>
  <tr>
   <td>6</td>
   <td>0x45</td>
  </tr>
  <tr>
   <td>7</td>
   <td>0x00</td>
  </tr>
  <tr>
   <td>8</td>
   <td colspan="3">Unknown/Unused</td>
  </tr>
 </tbody>
</table>

# Set Channnel On
<table>
 <thead>
  <tr>
   <th>Offset</th>
   <th>Meaning</th>
   <th colspan="2">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>Report's number.</td>
   <td colspan="2">0</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Command</td>
   <td>0xff</td>
   <td>Channel On</td>
  </tr>
  <tr>
   <td>2</td>
   <td>Number of channel.<br/>Started from '1'.</td>
   <td>2</td>
   <td>Channel #2.</td>
  </tr>
  <tr>
   <td>3</td>
   <td rowspan="6" colspan="3">Unused/Unknown</td>
  </tr>
  <tr>
   <td>4</td>
  </tr>
  <tr>
   <td>5</td>
  </tr>
  <tr>
   <td>6</td>
  </tr>
  <tr>
   <td>7</td>
  </tr>
  <tr>
   <td>8</td>
  </tr>
 </tbody>
</table>

# Set Channnel Off
<table>
 <thead>
  <tr>
   <th>Offset</th>
   <th>Meaning</th>
   <th colspan="2">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>Report's number.</td>
   <td colspan="2">0</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Command</td>
   <td>0xfd</td>
   <td>Channel Off</td>
  </tr>
  <tr>
   <td>2</td>
   <td>Number of channel.<br/>Started from '1'.</td>
   <td>2</td>
   <td>Channel #2.</td>
  </tr>
  <tr>
   <td>3</td>
   <td rowspan="6" colspan="3">Unused/Unknown</td>
  </tr>
  <tr>
   <td>4</td>
  </tr>
  <tr>
   <td>5</td>
  </tr>
  <tr>
   <td>6</td>
  </tr>
  <tr>
   <td>7</td>
  </tr>
  <tr>
   <td>8</td>
  </tr>
 </tbody>
</table>

# Set All Channnels On
<table>
 <thead>
  <tr>
   <th>Offset</th>
   <th>Meaning</th>
   <th colspan="2">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>Report's number.</td>
   <td colspan="2">0</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Command</td>
   <td>0xfe</td>
   <td>Channels On</td>
  </tr>
  <tr>
   <td>2</td>
   <td rowspan="7" colspan="3">Unused/Unknown</td>
  </tr>
  <tr>
   <td>3</td>
  </tr>
  <tr>
   <td>4</td>
  </tr>
  <tr>
   <td>5</td>
  </tr>
  <tr>
   <td>6</td>
  </tr>
  <tr>
   <td>7</td>
  </tr>
  <tr>
   <td>8</td>
  </tr>
 </tbody>
</table>

# Set All Channnels Off
<table>
 <thead>
  <tr>
   <th>Offset</th>
   <th>Meaning</th>
   <th colspan="2">Example</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>Report's number.</td>
   <td colspan="2">0</td>
  </tr>
  <tr>
   <td>1</td>
   <td>Command</td>
   <td>0xfc</td>
   <td>Channels Off</td>
  </tr>
  <tr>
   <td>2</td>
   <td rowspan="7" colspan="3">Unused/Unknown</td>
  </tr>
  <tr>
   <td>3</td>
  </tr>
  <tr>
   <td>4</td>
  </tr>
  <tr>
   <td>5</td>
  </tr>
  <tr>
   <td>6</td>
  </tr>
  <tr>
   <td>7</td>
  </tr>
  <tr>
   <td>8</td>
  </tr>
 </tbody>
</table>
