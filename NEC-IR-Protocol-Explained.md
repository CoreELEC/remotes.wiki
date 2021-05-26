## NEC Infrared Transmission Protocol

The NEC IR transmission protocol uses pulse distance encoding of the message bits. Each pulse burst (mark – RC transmitter ON) is 562.5µs in length, at a carrier frequency of 38kHz (26.3µs). Logical bits are transmitted as follows:

* Logical '0' – a 562.5µs pulse burst followed by a 562.5µs space, with a total transmit time of 1.125ms
* Logical '1' – a 562.5µs pulse burst followed by a 1.6875ms space, with a total transmit time of 2.25ms

![image](https://user-images.githubusercontent.com/49594656/119725509-a5d9f180-be35-11eb-8ff1-63f1c5b71b0d.png)

When a key is pressed on the remote controller, the message transmitted consists of the following (in order):

* a 9ms leading pulse burst (16 times the pulse burst length used for a logical data bit)
* a 4.5ms space
* the 8-bit address for the receiving device
* the 8-bit logical inverse of the address
* the 8-bit command
* the 8-bit logical inverse of the command
* a final 562.5µs pulse burst to signify the end of message transmission.

The four bytes of data bits are each sent least significant bit first. 

The following figure illustrates the format of an NEC IR transmission frame, for an address of 00h (00000000b) and a command of ADh (10101101b).

![image](https://user-images.githubusercontent.com/49594656/119724073-d882ea80-be33-11eb-9803-fbda94c58ffa.png)

Notice that it takes:

* 27ms to transmit both the 16 bits for the address (address + inverse) and the 16 bits for the command (command + inverse). This comes from each of the 16 bit blocks ultimately containing eight '0's and eight '1's - giving (8 * 1.125ms) + (8 * 2.25ms).
* 67.5ms to fully transmit the message frame (discounting the final 562.5µs pulse burst that signifies the end of message).

## Repeat Codes

If the key on the remote controller is kept depressed, a repeat code will be issued, typically around 40ms after the pulse burst that signified the end of the message. A repeat code will continue to be sent out at 108ms intervals, until the key is finally released. The repeat code consists of the following, in order:

* a 9ms leading pulse burst
* a 2.25ms space
* a 562.5µs pulse burst to mark the end of the space (and hence end of the transmitted repeat code).

![image](https://user-images.githubusercontent.com/49594656/119725687-da4dad80-be35-11eb-9743-05d37c968997.png)

The following figure illustrates the transmission of two repeat codes after an initial message frame is sent:

![image](https://user-images.githubusercontent.com/49594656/119724561-78407880-be34-11eb-868d-7aafbf6cf145.png)

