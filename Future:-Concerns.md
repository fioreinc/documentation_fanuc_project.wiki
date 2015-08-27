## Intro

Projects will always have future concerns that can't be addressed right now for one reason or another. It is a good practice to list them out. This wiki page is meant just for that. 

### Github account

Fioreinc is currently setup as a user account however it should be setup as an organization account. Instructions on how to do that can be found [here.](https://help.github.com/articles/converting-a-user-into-an-organization/) The reason this has not been done is because a separate user account has to be an owner of the organization account. So this should be done when there will always be a Fiore developer that can be an owner of the fioreinc organization account. 

### MOSFET 

By following [this tutorial](http://bildr.org/2012/03/rfp30n06le-arduino/) I was able to get the MOSFET to behave as a switch. [Our MOSFET](http://cdn.sparkfun.com/datasheets/Components/General/FQP30N06L.pdf) is supposed to have fast switching. With that the PWM signal from the Arduino should be creating the same PWM on the output of the circuit. Thus capable of states other than on or off. We made need a MOSFET driver.  