# Latch

Latch is a pin expansion device where we can use 5 GPIO pins to make up 12 output GPIO pins. 

## Pins layout
  The latch takes 3 pins for pointing to a specific address on the latch. One for enable pin, and another one for the data pin.

## The address pins
  used to point to a specific GPIO on the latch that we want to work on. The three pins at mapped on a 3 bit number from 0 to 11 where 0 is 000 and 11 is 111. Every address pin that is 1 will be turned on and vice versa.

## Enable pin
  Enable pin acts as a on and off switch to make the device actively change the pins or not. This allows us to change address pins between two numbers without changing the pins in between. The pin is turned up to make the device turned off and turned on to allow the device to change states.

  Currently, there is no delay when the enable pin is high. This might not be an issue for us due to the speed of python, but could be problematic when we optimize speed. Further caution/exploration may need to be put on this part.

## Data pin
  This pin tells the latch which state to turned the gpio pins to. If the data pin is active when the enable pin is off then the gpio pin pointed by the address pins would be set active. The opposite is true for when the data pin is inactive.

## Implementation Issues
  Currently, this module is not concurrency proof because it is configured with a binary lock. This is due to rushed development and also unknown compatibility with other library for concurrency like Threads or Asyncio.

DATE: 1/21/2025
MEMBER: Hiroto Takeuchi