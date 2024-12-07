# FALL 2024

## CAN Motor Control
Dev: Daniel Maher

### Research Result

The cantools package contains a lot of tools to make the can communication with the motor easy, so the can bus and ODrive motor components will mostly just need to be wrappers for the various functions. The motor routinely sends messages on the bus that report its state, so the pi should automatically check these messages to make sure it stays up to date with the motor's current position (this is done with a listener object provided by the CAN package).

The ODrive has 2 modes that could be useful for our purposes: position control and velocity control. Since the motors are driving legs and not wheels, position control would likely be the most useful for us. The hardware team has set the motor to use position control by default, with a "trajectory" mode that controls the velocity and acceleration. This means that the motor has a set target velocity and acceleration that it always tries to use when moving to a particular position. The velocity and acceleration are set in the motor config by the hardware team, however the CAN protocol includes commands to change these if we want finer control over the movement.

### Implementation Challenges

One challenge that I ran into was the way the cantools package handles enum-style values. When reading a parameter that uses an enum value, there are 2 different data types it could return depending on the value that is read: an int and a custom object. The integer value of the enum is most useful for me, and the only way to get the integer value from the object is to access a field of it (the object can not be cast to int, and the field that needs to be accessed is not present in regular int objects, so it would crash). This behavior was not documented and so it caused problems with reading the motor status, which uses these enum values.

Another notable challenge with building the ODrive component was the lack of documentation for the CAN messages. The ODrive docs contains a list of the commands available and the parameters they include, however it only has the names of the commands/parameters, and doesn't give any explanation for any of them. This was particularly challenging when figuring out how to control the motor velocity while in position control, as many of the velocity-related commands/parameters either do something different from what we thought, or don't work in position control.

## Testing
Dev: Isabelle Arthur, Ben Barish

### Pre ROS 2 Implentation Testing
Tested Components:
* Muscle
* ADC
* Compressor
* Direction Pin
* Interrupt Pin
* IO Expander
* Latch Pin 
* Latch
* Limit Switch
* Motor
* Potentiometer
* Valve
* Speed Pin
* Raw Motor

### Testing Philosophy

The core philosophy of our unit testing was using an object-oriented solution of injecting mock dependencies into the component being tested, allowing the focus of each unit test module to be on the individual component rather than the entire system. Sometihng to note is that we did not test every single component in our code base, as we skipped testing components that are essentially external library code that is wrapped to fit within our architecture. 

### Implementation Challenges

During unit testing, we found errors within library code, causing bizzare errors such as the library requiring an identifier when constructing a component, but also throwing an error when an identifier was given. Other difficulties included learning how to create objects within the library, as those who worked on the unit testing were new to catbot's architecture while writing unit tests, so understanding how it worked was a challenge by itself. Finally, we also had difficulties with importing libraries on non linux machines, as some libraries used in our codebase are linux only.

## ROS Implementation
Dev: Hiroto Takeuchi

### Research Result

> [!NOTE]
> Detailed note of the research can be found [here](https://docs.google.com/document/d/1V5NX_IK05KTY3oaS8Vvb-Uy9RG5IXSQ7VYDZkt2Scso/edit?usp=sharing)

Key Concepts Learned:

* Topics: Simple one direction communication path where data can be sent and trigger events and callback on another process.
* Services: Double communication path where a node can make a request to another and get a response back.
* Actions: More complex communication where a strict communication order can be programmed at the ROS layer.
* DDS: Data distribution service is a single node that manages request to another node and act as a central node in a star network.

### Design Idea

Issue being resolved:
During the implementation of the UI in Spring 2024, we faced many challenges with managing callbacks. Specifically having a polling process for UI due to textual UI and a few blocking functions needed by the low level control. This brought up the concern of adding more CPU bound computation and real time control which was not very scalable with the current architecture. 

#### Requirements

* functional
     * There should be a way to program blocking computation with our causing issues
     * The low level control code and UI code should not block each other
     * The code should be able to perform actions with no issue including performance
* Non-functional
     * Least destruction of our current code
     * Least complexity in implementation
     * Make the code more readable or approachable
     * Least destructive on the performance of our current code

#### Solution

ROS was a very appealing technology to our code base as we needed multiprocessing or distributing our program into multiple CPU cores reliably. ROS allows us to break up our code base into multiple executions and letting the OS manage tasks and event calls which solves our problem. It also was very appealing as ROS application is often times focused on Real-time applications and that is definitely something we can utilize in the future. 

We came up with two best implementation solution with ROS:

#### 1. Multi node approach

This implementation places the ROS implementation at the architectural level and separate our current code into many nodes and even executions. This idea was brought up by our team lead, Ryland, which had a background in implementing lower level electrical component software which usually has the tendency to break down nodes down to each hardware component. Thus, we had the idea to make each Context class in the architecture a node in ROS. 

Con:

* Complexity in ros implementation syntax
* Complexity in ros network structure
* Increased latency due to every inter-component function call being lifted up to the operating system and ros network layer
* Less predictability in code execution the further we go down from the parent to the child component(increase variance in execution duration)

Pro:

* Since each component is in its own node we can very easily manage multiprocessing and reduce resource conflicts
* Reconfigure executors to different set of nodes to very easily to get performance boosts
* Allow us to skip implementation of event loops and avoid needing to wait for other operations to complete
* We can still call operation on the lower modules as there is definitely a ros topic path on the lower components too. 

#### 2. Single master node approach

This implementation was a pretty simple idea where we just have a single API like layer and bring all of the component functions to a node's subscriber topic. This allows us to not have to couple ROS down to each function call and preserves our current architecture very well. 

Con:

* No code in the current source code should be blocking
     * If it needs a blocking code we will need to convert to recursive or omit the function
* No multiprocessing
     * This is just a single processing multithreaded node and will respect the GIL
     * However, if multiple legs need to change direction at once, we will have to respect its order.
* Many topics will be subscribed
     * We can configure how much topics can be configured or have all device actions have their own topics and return topics to subscribe and publish to
* Self made event loop structure
     * We may need to create our own utility functions but not difficult because of python

Pro:

* Reduced resource consumption for other nodes with heavier cpu usage
     * Reduced node meaning more nodes are possible to run locally
     * Single processing core responsible for just this node which preserves other cores to be prioritized for other operations
* Inter Calling functions
     * When a parent component calls a sub component, it will not go through the ros network layer which significantly reduces the latency and network complexity
* Simplicity
     * Because we have a one giant program it is very easy to read and follow its logic
     * We also have the logic for the event loop so it is also easy to visualize the functionality and debug
     * The ROS layer will also be simple due to reduced overhead, but there will be many paths subscribed and published, so that will need to be managed well.
* Testing/debugging
     * We can run the main node on our computer with some stubbed out dependencies that can not be installed
* Less destruction of our current code
     * Most of our current code should not change as we are just wrapping it with the ROS layer and a single event loop in between.

#### Conclusion

I believe that option 2 is very convincing as it respects both kinds of requirements, but option 1 could be interesting to implement as it would force us to implement more advanced ros system syntax. In terms of pros and cons, they are both pretty balanced as option 1 requires us to put more code logic into the ROS implementation which could get ugly, option 2 requires us to implement our own event loop which could be more complex depending on how much performance we want to squeeze out of it, but I feel that the outcome of both options are pretty much equal in terms of functional requirements. However, where it differs is the non-functional requirements. The first option forces us to abstract a lot of advanced ROS implementation logic to our decorators or else it will destroy more of our code. Maintained performance is subpar and decreased predictability in execution time. The code should be still very readable but configuring the ros network may cause a headache. Option 2 on the other hand may prove setting up our own event loop to be difficult, but there is no requirement for how complex the event loop needs to be, thus we can choose to keep our code very simple. It is so simple that we can even have the example code above. It is also very resource saving and more predictable in terms of execution duration. There is also the fact that it does not change our programming approach of event driven programming thus it respects a lot of our current programming ideology.

Thus Option 2 seems very ideal for our project.

### Implementation Note

We decided on implementing option 2 based on our conclusion. There was also another discovery that was made as we implemented ROS. We have realized that there is a Mutex Callback group that allows us to separate our event calls to not collide. This reduced our need to implement our own event loop and made our implementation much simpler. 
Biggest challenge we had with ROS, however, is the setup. The documentation is very lacking and requires many hours of experimenting and debugging. This brought me to believe we would need to simplify ros library implementation or create our own documentation of ROS. The main issue with the ROS documentation is the fact that the documentation page only has tutorial and never links directly to APIs. It also added extra difficulty as there was no project template or a up to date project structure guide which proved to be difficult as it recommended several different project structure libraries like colcon and setuptools.