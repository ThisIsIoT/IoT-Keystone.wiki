# Welcome to the IoT.Keystone Innovator Board Wiki

The IoT.Keystone platform is a powerful IoT sensor acquisition and communication system designed for ease of use and security.  It has everything you need out of the box - literally: attach the battery, shake to activate and use our app on your mobile device to point it to your target cloud platform.  IoT has never been easier.

For the developer-minded innovators out there, you can build and load the firmware from this repository to create applications that aren't included in the examples provided under `examples/platform-specific/keystone`.

Please be patient while we build up our user guides, tutorials and add other important documentation about the new IoT.Keystone technology.

If you don't have or want to use your mobile device, you can use the board's USB to communicate via shell commands over a serial port and your favorite terminal program.  Tune your terminal program to 115,200 baud N,8,1.  Ensure that CR+LF (or at least LF - line feed) is sent by your terminal program to have your typed commands received by the IoT.Keystone shell.

## Applications

We include several demo apps to cover the major use cases like mesh and LoRaWAN networking, BLE beaconing, data logging and sensor demonstrations.

You'll find our open source firmware applications under the [examples/platform-specific/keystone](https://github.com/ThisIsIoT/IoT-Keystone/tree/develop/examples/platform-specific/keystone) directory.

### LoRa

This board includes the SX1262 LoRa radio from Semtech. LoRa radio technology is perfect for IoT because it is simultaneously low power, low cost and long range. 

We offer access to the LoRa technology in 4 ways:
1. Raw radio access. Our lora-radio example application offers the ability to configure the radio and send and receive arbitrary packets.
2. Bound into Contiki-NG at the physical layer as a radio driver.  Use the LoRa radio as a physical layer in a 6LoWPAN mesh network.
3. Bound into Contiki-NG at the MAC layer with LoRaWAN. Send UDP packets over LoRaWAN!
4. Independent control of the LoRaWAN stack to interact with the cloud.  Build applications just for LoRaWAN networking.  It is also possible to switch between using LoRaWAN and 6LoWPAN in the same application.

#### LoRa-Ping-Pong

Load this application onto two IoT.Keystone boards and they automatically sync up and send messages back and forth using the SX1262 in LoRa protocol mode.  

#### LoRa-Radio

Console-based command and control of the SX1262 LoRa radio.  Sniff the radio environment, setup test transmissions and play with LoRa technology.  Plug the IoT.Keystone Innovator Board into a USB port and tune your terminal program to 115,200 baud.  Ensure that CR+LF (at least LF) is sent by your terminal program to have your typed commands received by the IoT.Keystone shell.


