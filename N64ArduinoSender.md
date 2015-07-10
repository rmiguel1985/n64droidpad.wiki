# Introduction #
Software will catch commands from N64BluetoothServer and wait for last pressed buttons events requests from Nintendo64.

# Schema #
[[images/arduino.png]]

## References ##
  1. N64 Signal port  -  Ref 1.2
  1. N64 Ground  -  Ref 1.1
  1. Arduino Ground  -  Ref 1.1
  1. Arduino Digital Pin  -  Ref 1.2

<br>
<h1>Features Reference</h1>
<ul><li><b>Ref 1.1</b><br>
</li></ul><blockquote>The Nintendo64 GND port must be connected from GND port on Arduino to Nintendo64. Please, for more information, refer to Scketch Document.</blockquote>
<ul><li><b>Ref 1.2</b><br>
</li></ul><blockquote>The Nintendo64 data port must be connected to arduino digital pin numbre 13. Please, for more infomation, refer to Sckecth Document.</blockquote>

<br>
## Nintendo 64 Protocol
The console can send 4 types of different commands to GamePad. These are:

* Identification
<blockquote> When we turn the console on, this one sends the command of identification to which the connected commands (in our case the arduino) and these must answer. If not, the console will show us "NOT CONTROLLER"</blockquote>
* State
<blockquote> Console needs to know wich buttons are pressed and just asks for that. When the console asks us for the state we answer. Contrary to what many people can think, it is not the GamePad who sends information to the console, is the console who asks to GamePad for pressed buttons. So, we should deliver information through the arduino  when the console asks for it.</blockquote>
* Reading
<blockquote> As a close protocol is not very clear for what is this used. The firs impression is to manage the Ramble Pack (Vibration accesori)</blockquote>
* Writing 
<blockquote>As a close protocol is not very clear for what is this used. The firs impression is to manage the Ramble Pack (Vibration accesori</blockquote>

## Arduino Protocol
Arduino should send a 4 bytes packet with all information about pressed buttons. The two first express the state of the buttons and the two last ones the joystick position. For the case of the buttons, bit to 1 represents a pressed button and bit to 0  not pressed. With 2 Bytes we can represent 16 buttons and as the console has 14, so there are 2 excess bits. 
The exact contents are:
* Byte 1 contains: A, B, Z, Start, PadUp, PadDown, PadLeft, PadRight
<blockquote>Then if we have the button A pressed, the first byte will be: 1 0 0 0 0 0 0 0, if we press A and Z will be: 1 0 1 0 0 0 0 0. </blockquote>
* Byte 2 contains: 0, 0, L, R, C-Up, C-Down, C-Left, C-Right
<blockquote> As I said before we exceed in two bits, which are those two first bits that always cost 0.</blockquote>
* Byte 3 contains: position X 
<blockquote> In order to represent it value is a unsigned byte from -80 to 80 is used. </blockquote>
* Byte 4 contains: position Y. 
<blockquote>  In order to represent it value is a unsigned byte from -80 to 80 is used.</blockquote>  

<h1>Credits</h1>
<ul><li><a href='http://fritzing.org/'>Fritzing (Schematich mockup builder) </a>