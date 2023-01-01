This is a detailed overview of all the commands listed in the JVS-I/O specification.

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
This command sets the communication mode used on the bus. This isn't useful for the basic protocol, but is part of a mechanism to support different protocols along with command 0x13 ('get communications version').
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

## I/O commands
### 0x20 -- read switch inputs
This commands reads the player input switch state. 
#### Arguments
The first argument is the number of players to read data for, the second argument is the number of bytes to read
#### Reply
The reply consists of status and report codes, a general switch status byte, then the requested switch data. For p players and n bytes per player requested, this implies n*p+1 bytes of switch data. The lay-out of the switch data is given in the table below.

<table>
  <tr><td> </td> <td>7</td> <td>6</td> <td>5</td> <td>4</td> <td>3</td> <td>2</td> <td>1</td> <td>0</td> </tr>
  <tr><td>byte 1</td> <td>TEST</td> <td>TILT1</td> <td>TILT2</td> <td>TILT3</td> <td colspan="4">unused</td></tr>
  <tr><td>byte 2</td> <td>P1 start</td> <td>P1 service</td> <td>P1 up</td> <td>P1 down</td> <td>P1 left</td> <td>P1 right</td> <td>P1 push 1</td> <td>P1 push 2</td></tr>
  <tr><td>byte 3</td> <td>P1 push 3</td> <td>P1 push 4</td> <td>P1 push 5</td> <td>P1 push 6</td> <td>P1 push 7</td> <td>P1 push 8</td> <td>-</td> <td>-</td></tr>

  <tr><td colspan="9">...</td></tr>
  <tr><td>byte n</td> <td>P2 start</td> <td>P2 service</td> <td>P2 up</td> <td>P2 down</td> <td>P2 left</td> <td>P2 right</td> <td>P2 push 1</td> <td>P2 push 2</td></tr>
  <tr><td>byte n+1</td> <td>P2 push 3</td> <td>P2 push 4</td> <td>P2 push 5</td> <td>P2 push 6</td> <td>P2 push 7</td> <td>P2 push 8</td> <td>-</td> <td>-</td></tr>
</table>

### 0x21 -- read coin inputs
This reads information from coin processors.
#### Arguments
One argument: the number of slots to read
#### Reply
For each slot, two bytes are returned. The highest two bits of the first byte contain a status code for the device. The status codes are given in the table below. The rest of the bits contain the number of counted coins for the device.

<table>
  <tr><th colspan="2">Interpretation of coin slot status codes</th></tr>
  <tr><th>Code</th> <th>Meaning</th></tr>
  <tr><td>0</td>    <td>Normal operation</td></tr>
  <tr><td>1</td>    <td>Coin jam</td></tr>
  <tr><td>2</td>    <td>System disconnected</td></tr>
  <tr><td>3</td>    <td>System busy</td></tr>
</table>

### 0x22 -- read analog inputs
This reads analog imputs information.
#### Arguments
One argument: the number of inputs to read
#### Reply
For each input, two bytes are returned. The highest two bits of the first byte contain a status code for the input. The next byte contain the analog value (8 bits value).

### 0x23 -- read rotary inputs
#### Arguments
#### Reply

### 0x24 -- read keypad input
#### Arguments
#### Reply

### 0x25 -- read screen position input
#### Arguments
#### Reply

### 0x26 -- read general-purpose input
#### Arguments
#### Reply


### 0x2e -- ??? (related to payouts)
#### Arguments
#### Reply

### 0x2f -- retransmit data in case of checksum failure
#### Arguments
#### Reply


### 0x30 -- decrease number of coins
#### Arguments
#### Reply

### 0x31 -- ??? (related to payouts)
#### Arguments
#### Reply

### 0x32 -- general-purpose output
#### Arguments
#### Reply

### 0x33 -- analog output
#### Arguments
#### Reply

### 0x34 -- output character data
#### Arguments
#### Reply

### 0x35 -- ??? (related to coins)
#### Arguments
#### Reply

### 0x36 -- ??? (related to payouts)
#### Arguments
#### Reply

### 0x37 -- general-purpose output 2
#### Arguments
#### Reply

### 0x38 -- general-purpose output 3
#### Arguments
#### Reply

### 0x60-0x7F -- manufacturer-specific commands
#### Arguments
#### Reply