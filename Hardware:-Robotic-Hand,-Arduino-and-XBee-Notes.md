## Hardware
On July 9th the following hardware was received at Fiore:
* [Arduino Mega 2560 R3](https://www.sparkfun.com/products/11061)
* [SparkFun MegaShield Kit](https://www.sparkfun.com/products/9346)
* [XBee 1mW Trace Antenna - Series 1](https://www.sparkfun.com/products/11215) x 2
* [Arduino Stackable Header Kit - R3](https://www.sparkfun.com/products/11417)
* [SparkFun XBee Shield](https://www.sparkfun.com/products/12847)
* [SparkFun XBee Explorer USB] (https://www.sparkfun.com/products/11812)
* [SparkFun USB Mini-B Cable - 6 Foot](https://www.sparkfun.com/products/11301)

Check the [docs folder](https://github.com/fioreinc/documentation_fanuc_project/tree/master/docs) for an email "email_arduino_and_wireless_serial_communication.pdf" which is between SparkFun and I specking out the parts.  

## Arduino

An Arduino is an open-source microcontroller development board. In plain English, you can use the Arduino to read sensors and control things like motors and lights. This allows you to upload programs to this board which can then interact with things in the real world. With this, you can make devices which respond and react to the world at large.

### Robotic Hand

To begin control of the robotic hand, you should first know that we have already created programs for certain uses. Please locate and view the test video here:fiore_intern/Home/Videos/Short_Video_Test

Open `motor_code.ino` within Arduino IDE, and upload to Arduino MEGA microcontroller. Ensure that under the "Tools" toolbar you have selected the correct Board and Port for your microcontroller. Once uploaded, open the Serial Monitor and turn on the power to the motors. The Serial Monitor accepts user input and allows you to send several commands to control the robotic hand. Once a command has been entered the hand will act accordingly, and time and sensor data will be outputted to the serial monitor.

[[https://github.com/fioreinc/documentation_fanuc_project/images/Robotic_Hand_Wiring_Diagram.png|alt_Robotic_Hand_Wiring_Diagram]]

#### Tutorial Videos

The robotic hand wiring set up video can be found here: fiore_intern/Home/Videos/Robotic Hand Wiring SetUp
The robotic hand run tutorial can be found here: fiore_intern/Home/Videos/Robotic Hand Run
Code located here: fiore_intern/Home/arduino-sketches/motor_code

After properly wiring the Arduino to the hand and locating the code, run motor_code in an arduino sketch and open the serial monitor. As of July 20,2017 the coded grip commands are as follows:
* openclose - Close all digits of the hand 80%, then open again.
* reset - Reset the position of all motors to 0. This command can be used to halt the execution of other commands.
* gripCoke - Grip 12oz Coke can with predetermined threshold for sensors.
* gripFullTea - Grip 23oz tea can " "
* gripEmptyTea - Grip empty tea can " "
* gripWater - Grip empty plastic water bottle " "
* gripEraser - Grip whiteboard eraser " "
* gripThermos - Grip Fiore Industries coffee thermos " "
* gripFullWater- Grip full 16oz water bottle " "
* downPinky - Close pinky.
* downRing - Close ring finger.
* downMiddle - Close middle finger.
* downIndex - Close index finger.
* downThumb - Close thumb.
* lobo - Make lobo hand sign.

#### Data Acquisition and Analysis - Python Plot

`python_plot.py` is a Python script to analyze data acquired from an array of pressure sensors on the robotic hand.

The Arduino Sketch `motor_code.ino` outputs the time elapsed (in milliseconds) and the voltage readings from each pressure sensor to the serial monitor. This data can then be exported to a text file for plotting with Python.

The data in the output text file is formatted line by line as follows: `<time>`, `<thumb sensor>`, `<index sensor>`, `<middle finger sensor>`, `<ring finger sensor>`, `<pinky sensor>` This python program opens a specified text file, parses the values in an organized manner, and plots them with Matplotlib's Pyplot.



## XBee 

### Communication Between XBees
1. Use the XBee Explorer to connect each XBee to a computer with XCTU installed.
2. Open up XCTU and click the button in the top left "Add a radio module"
3. Select the port that the Explorer is connected to and press "Finish"
4. Once the XBee is found, click on the "Settings" icon to set the settings as follows:

#### For the First XBee

Pan ID: 6612 (This can be whatever, as long as each XBee has the same value) Baud Rate: 9600 DH: 0 DL: 1 MY 16 Bit Source Addr: 0

#### For the Second XBee

Pan ID: 6612 Baud Rate:9600 DH: 0 DL: 0 My 16 Bit Source Addr: 1

Once each XBee is configured, leave one connected to the computer and attach the other to the XBee shield that is stacked on the Arduino MEGA.

When writing Arduino Sketches, communication with the XBee works over the hardware serial port (i.e. Serial.write() and Serial.read()). The SoftwareSerial library that a lot of XBee tutorials have you use does NOT work with the shield and the Arduino MEGA.

On the shield, there is a switch that can be in either "DLINE" or "UART" mode. DLINE mode means that the XBee's RX and TX pins are set to free pins on the Arduino, namely 2 and 3. This is where you would use the SoftwareSerial library if the MEGA supported it for pins 2 and 3. Since it doesn't, the switch will need to be in UART mode (RX and TX connected to pins 0 and 1, the Hardware Serial I/O pins) for the XBee to receive data.

##### CAUTION: Be sure the switch is in DLINE mode when uploading sketches to the Arduino. Otherwise the (potentially harmful) data will be sent to the XBee as well as the Arduino.

#### Sending data from computer-connected XBee to Arduino-connected XBee

1. Open Console Mode in XCTU (top right)
2. Click the "Open" button in the top left of the console area. This opens up the communication channel between XBees
3. In the "Send Frames" area, click the plus sign and then click "Create Frame using 'Frames Generator' Tool"
4. Under Frame Type, select "0x01 Tx (Transmit) Request: 16-Bit Address"
5. Under 16-bit Dest Address, enter the address of the XBee connected to the Arduino as a four digit hexadecimal number (i.e. 00 01)
6. For RF data, enter either the ASCII text or HEX bytes you want to transmit and press "OK"
7. A new frame will be created. To send it, select the frame and press the "Send Selected Frame Button"

This data can be read on the Arduino using the standard Serial.available() and Serial.read() function calls. Remember to place the switch in UART mode after the sketch has been uploaded and you want to read data from the XBee.

### XBee, XCTU, Ubuntu, and You

The XBee's are wireless communicators that can be heavily configured. They are used often in wireless network research because of this fact. See [Configuring Networks](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all#configuring-networks) to see some of the main variables that can be changed on the XBee. 

In order to inspect and change the XBee's configuration. There is a Window's program named XCTU. As of Jan. 21, 2015, there is also a Linux version of XCTU.

You can open XCTU by navigating to /home/fiore_intern/utils/digi/XCTU-NG/ and double-clicking on "app"


### XBee Hardware and Configuration

I found many resources covering XBee, Sparkfun made most of them. Here I will list them and say what I gained from each one.

*Setting this up was a challenge. I mostly followed [this write up](https://github.com/TauLabs/TauLabs/wiki/Xbee-Programming-on-Linux).

* [SparkFun's XBee Shield Hookup](https://learn.sparkfun.com/tutorials/xbee-shield-hookup-guide)
  * Good hardware overview of the shield. Including pictures with labels. 
  * Description of the DLINE UART switch that is on the shield.
  * Description of the LED indicators that are on the shield.
  * Talking back and forth between an XBee on a USB dongle and an XBee on an Arduino shield.
* [SparkFun's Exploring XBees and XCTU](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all)
  * [Starting with X-CTU](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all#starting-with-x-ctu) Information on how to add a radio (XBee) to XCTU. You will have to "Provide a port name manually" in this step. This is because XCTU is running on Wine. What name you provide is based on the symbolic links that were created. I created them using [this](https://github.com/TauLabs/TauLabs/wiki/Xbee-Programming-on-Linux).
  * [Troubleshooting](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all#troubleshooting)
  * [Configuring Networks](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all#configuring-networks) Describes how the XBee's network can be configured and what some of the major parameters mean.

## Helpful links
* [Assembling the SparkFun MegaShield](http://www.atomicsalad.com/archive/2010/02/07/tutorial_assembling_the_sparkfun_megashield.php)
* [Sparkfun Arduino Shield](https://learn.sparkfun.com/tutorials/arduino-shields/installing-headers-assembly) -- Gives pictures and description of how to solder 
* [NASA Soldering Videos](http://radiojove.gsfc.nasa.gov/telescope/soldering.htm) -- Watch these videos if you don't have experience soldering. 

## Misc Notes
* Recommended power for the Arduino is 7 to 12 volts. [ref](https://www.arduino.cc/en/Main/arduinoBoardMega2560)