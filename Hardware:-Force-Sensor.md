## Overview

We have the FlexiForce force sensor. The [Sparkfun page](https://www.sparkfun.com/products/8685) for the sensor has a list of great references. 
[Quick Start Guide](https://www.sparkfun.com/products/8685)  

## Circuit Choice

I am using [this tutorial](http://bildr.org/2012/11/flexiforce-arduino/) heavily for how to set up my circuits and connect to the arduino. It's very simple. If the link is broke use the [WayBack Machine](https://archive.org/web/). 

### Op amp vs Voltage Divider

The FlexiForce sensor can be set up to use an op amp circuit or a voltage divider, in order to be read by an ADC such as the Arduino. Based of this [forum post](http://forums.trossenrobotics.com/showthread.php?1453-FlexiForce-with-voltage-divider), we are using a voltage divider for generating the voltage signal from the sensor. 

### Design constraints

The force sensor goes from a resistance above 20 Mega Ohms when not being pressed to a resistance of around 700 ohms when being crushed in a vice grip. **Note** Crushing in a vice grip did permanent damage to the sensor.

We are constructing a voltage divider for each force sensor which is illustrated by the diagram below:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/Resistive_divider2.svg/137px-Resistive_divider2.svg.png)

R1 is choosen to be 1 Mega Ohm and R2 is the resistance across the force sensor. This choice of R1 makes Vout correspond nicely to the force being applied to the sensor. 

