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

![](https://drive.google.com/file/d/0B5vzZjs3rD8VcXN3cFBIcXMyeW8/view?usp=sharing)

The robotic hand wiring set up video can be found here: fiore_intern/Home/Videos/Robotic Hand Wiring SetUp
The robotic hand run tutorial can be found here: fiore_intern/Home/Videos/Robotic Hand Run
Code located here: fiore_intern/Home/arduino-sketches/motor_code

After properly wiring the Arduino to the hand and locating the code, run motor_code in an arduino sketch and open the serial monitor. As of July 20,2017 the coded grip commands are as follows: openclose, reset, downThumb, downIndex, downMiddle, downRing, downPinky.



## XBee 

### XBee, XCTU, Ubuntu, and You

The XBee's are wireless communicators that can be heavily configured. They are used often in wireless network research because of this fact. See [Configuring Networks](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all#configuring-networks) to see some of the main variables that can be changed on the XBee. 

In order to inspect and change the XBee's configuration. There is a Window's program named XCTU. ~~XCTU can be run on Linux using Wine. Setting this up was a challenge. I mostly followed [this write up](https://github.com/TauLabs/TauLabs/wiki/Xbee-Programming-on-Linux).~~ As of Jan. 21, 2015, there is also a Linux version of XCTU. This comes as a .run file, which is basically a Linux installer. The installer has been run with the install location: /home/fiore_intern/utils/digi/

You can open XCTU by navigating to /home/fiore_intern/utils/digi/XCTU-NG/ and double-clicking on "app"

### XBee Hardware and Configuration

I found many resources covering XBee, Sparkfun made most of them. Here I will list them and say what I gained from each one.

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