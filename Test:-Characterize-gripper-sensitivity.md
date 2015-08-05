## Goal

The only information we have on the gripper is from the label. It reads "Robotics and Automation Corp SN 102225" Doing a google search doesn't give any results on the maker or any sort of specification sheet. In order to characterize the sensitivity of the gripper we created some a simple test and took some data. 

## Introduction

The gripper is made up of a piston that moves within a cylinder based on the pressure differential on either side of the piston. The movement of the piston opens and closes the gripper. 

The way our gripper is set up we set a pressure that opens the gripper called Po. Po is static and does not change. We then set a pressure to close the gripper called Pc. Pc is controlled by the pressure transducer and varies from 0 to the value of Pc. Po is always less than Pc.

**Terminology**
* Po - Opening pressure
* Pc - Closing pressure

We will first look at how well voltage is related to pressure via the pressure transducer. Then we will look at experiments we did using a food scale and different pressures.

### Voltage to Pressure 

The gripping system is made up a several parts. We first needed to understand how the pressure output by the pressure transducer and and the voltage given to the pressure transducer are related. If their relationship was not very linear this would be very important to know when trying to control the system.

![](https://docs.google.com/spreadsheets/d/1TiJ1PdCGXhpo0xTtd59zXQDYEzAt_w317POeZmH7d50/pubchart?oid=1164339844&format=image)

We found the relationship was very linear. Also, it takes 2 volts before any pressure is output and at no more pressure is output past 7.5 volts. 

### Gripper Test Setup 

Our setup consisted of a food scale and a table top DC power supply. Please see the image below.

![](https://docs.google.com/drawings/d/18XGOv6OqLEANvc_Yt5ezi1DplIDRw-A_6GtsKDCUnzY/pub?w=419&h=315)

We varied the voltage from 0 until it clamped on the food scale. We then start to record values from the food scale while increasing the voltage in increments of 0.5. When we reached 7.5, we increased to voltage to 10 then decreased it to 7.5. Took another value. Then continued decreasing by 0.5 volts and taking values until the gripper released the scale.

## Experiments and Results

First experiment was with Pc=80. This is the max the air compressor in the lab is set to output. We got gripping pressures of over 5,000 grams. 5,000 grams ~= 11 lbs. We performed tests with Po values of 15, 25, and 40. 

![](https://docs.google.com/spreadsheets/d/1TiJ1PdCGXhpo0xTtd59zXQDYEzAt_w317POeZmH7d50/pubchart?oid=333249927&format=image)

Second experiment was with Pc=60 to see the affect of lowering the closing pressure with idea that perhaps lowering he pressure differential on the piston may result in better behavior. We performed tests with Po values of 25 and 35.

![](https://docs.google.com/spreadsheets/d/1TiJ1PdCGXhpo0xTtd59zXQDYEzAt_w317POeZmH7d50/pubchart?oid=499836910&format=image)

**Note:** When reading these graphs the plots look like a tilted and backwards C. (if you squint really hard) The lower part of the C correspond to the increasing voltage values and the upper part corresponds to the decreasing voltage values.

Looking at the graph we can see a few things:
* The voltage at which the gripper grasps and when it releases are always different. The closing voltage is always greater than the opening voltage.
* The system has very poor repeatability. Meaning the force seen at the gripper is very much related to the state that the system came from. Another way to say it, is that the system has a [hysteresis.](https://en.wikipedia.org/wiki/Hysteresis)
* With Pc=80 The system is much more controllable. By that I mean, changes in the voltage created consistent and predictable changes of force. 
* It was thought Po=40 would lower the hysteresis effects, however we found it simply limits the range that the system is capable of. 
* Lowering Pc makes for a smaller pressure differential at the piston but made a system that was drastically less controllable.  

## Conclusions

* The system has the most controllability when Pc is large and Po is small. 
* We can't expect the gripper to open and close at the same voltage. 
* We need to design a controller that can overcome the affects of hysteresis. 
* Given how long the force stays at a high value while decreasing the voltage. A controller alone may not be enough. 
* We may need a second air transducer to control Po.
* A different gripper may also be something to look into. 



