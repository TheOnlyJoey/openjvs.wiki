## Commands to all nodes
These commands can only be broadcast, i.e. sent to address 0xFF. They apply to all nodes, or in the case of command 0xF1 to a node determined by the sense line.

### 0xF0 -- bus reset
This command resets the bus to the power-on state. This means that the [address setting procedure](Address setting procedure) must be executed again.
#### Arguments
None.
#### Reply
None.

### 0xF1 -- set address
This command issues an address to the node determined by the sense line. See [Address setting procedure](Address setting procedure) for more details.
#### Arguments
The single-byte bus address to assign
#### Reply
Two bytes: One status byte and one report byte.

### 0xF2 -- set communication mode
This command sets the communication mode used on the bus. This isn't useful for the basic protocol, but is part of a mechanism to support different protocols along with command 0x13 ('get supported communications versions').
#### Arguments
A single-byte communication method ID.
#### Reply
None.


## Initialization commands
### 0x10 -- read ID data
#### Arguments
None.
#### Reply
The reply is a status and report code, followed by a zero-terminated string identifying the addressed I/O board. This string consists of the manufacturer name, the product name, the product version and a comment field separated by semicolons.

### 0x11 -- get command format version
This command requests the command format version implemented by the addressed device.
#### Arguments
None.
#### Reply
A status and report code, followed by a single byte containing the version number as BCD. For example, 1.3 is encoded as 0x13.

### 0x12 -- get JVS version
This command requests the version of the Jamma Video Standard implemented by the addressed device.
#### Arguments
None.
#### Reply
A status and report code, followed by a single byte containing the version number as BCD. For example, 3.0 is encoded as 0x30.

### 0x13 -- get communication version
This command requests the version of the communications protocol implemented by the addressed device.
#### Arguments
None.
#### Reply
A status and report code, followed by a single byte containing the version number as BCD. For example, 1.0 is encoded as 0x10.

### 0x14 -- get slave features
This command requests a list of features supported by the addressed device.
#### Arguments
None.
#### Reply
The reply for this command is fairly complex. It consists of a list of single-byte feature codes. The feature code '0' indicates the end of the sequence, any other feature code describes support for a specific feature in the JVS I/O standard and has three single-byte arguments. The feature codes and their arguments are listed in the table below.

<table>
  <tr><th>feature code</th> <th>description</th> <th>argument 1</th> <th>argument 2</th> <th>argument 3</th> <th>comments</th></tr>

  <tr><td>0x00</td> <td>exit code</td> <td colspan="3">N/A</td> <td>Has no arguments.</td></tr>

  <tr><th colspan="6">Inputs</th></tr>
  <tr><td>0x01</td> <td>number of players and switches</td> <td>number of players</td> <td>number of switches per player</td> <td>0</td> <td></td></tr>
  <tr><td>0x02</td> <td>coin slots</td> <td>no. of slots</td> <td>0</td> <td>0</td> <td></td></tr>
  <tr><td>0x03</td> <td>analog inputs</td> <td>no. of channels</td> <td>effective no. of bits per channel</td> <td>0</td> <td>0 bits/ch = unknown</td></tr>
  <tr><td>0x04</td> <td>rotary encoders</td> <td>no. of channels</td> <td>0</td> <td>0</td> <td></td></tr>
  <tr><td>0x05</td> <td>keypad input</td> <td>0</td> <td>0</td> <td>0</td> <td></td></tr>
  <tr><td>0x06</td> <td>light gun</td> <td>effective X bits</td> <td>effective Y bits</td> <td>no. of channels</td> <td></td></tr>
  <tr><td>0x07</td> <td>general-purpose switches</td> <td>high byte</td> <td>low byte</td> <td></td> <td>arg is 16-bit no. of switches</td></tr>

  <tr><th colspan="6">Outputs</th></tr>
  <tr><td>0x10</td> <td>card system</td> <td>no. of slots</td> <td>0</td> <td>0</td> <td></td></tr>
  <tr><td>0x11</td> <td>token hopper?</td> <td>no. of channels</td> <td>0</td> <td>0</td> <td>machine translation says 'medal hopper'</td></tr>
  <tr><td>0x12</td> <td>General-purpose output</td> <td>No. of banks</td> <td>0</td> <td>0</td> <td>Each bank consists of 8 bits</td></tr>
  <tr><td>0x13</td> <td>Analog outputs</td> <td>no. of channels</td> <td>0</td> <td>0</td> <td></td></tr>
  <tr><td>0x14</td> <td>Character displays</td> <td>characters/line</td> <td>no. of lines</td> <td>encoding</td> <td>encodings: 0=unknown, 1=ascii numeric, 2=ascii alphanumeric, 3=alphanumeric/katakana, 4=alphanumberic/SHIFT-JIS</td></tr>
  <tr><td>0x15</td> <td>Backup</td> <td>0</td> <td>0</td> <td>0</td> <td>Likely some sort of non-volatile memory</td></tr>
</table>

### 0x15 -- convey ID of main board
This informs an I/O board of the identity of the bus master.
#### Arguments
A zero-terminated string that gives the identify of the bus master, formatted like the reply to command 0x10.
#### Reply
Status byte and report byte.