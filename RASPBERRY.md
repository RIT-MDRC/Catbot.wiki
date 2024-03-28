# Directories
> src/raspi

This folder contains the Python code necessary to run the Raspberry PI. 

The folder is divided up by functions. Here are the subfolders:
* Component
* State management
* Samples


## Component

The Component folder contains the component code used by Catbot.
Contains the following Components:
- Compressor
- Latch
- Motor
- Muscle

EE and ME should look at this code to understand the functions available for each electrical component.


## State management

The state management folder contains the code for the centralized store, parsing behaviors, and the utility file used in the Component.
Contains the following:
- generic_devices (output device, input device, etc.)
- utils
- device.py 

EE could look at what these codes do but should only look at what is exported from these files. Most of which will be explained in the components folder.
ME should not be looking at this code. (Trust me, do not waste your time. If you really want to then you are in the wrong field)

## Samples

The samples folder contains sample code that EE or ME can run and test out the hardware. 
Each file should explain what its purpose is and which components it tests. If not, ask the original creator. Ask SE if you don't know how.


# Catbot Fundamentals

## 1. Componentized Modules

One of the biggest issues we face as Catbot developers in Software is that things change often in Hardware. That could be replacement of components, swapping connection of components, or eliminating an entire components, but one thing that doesn't change in all of this is the actual component itself. Meaning component logic or component property do not change that often. This means that if we organize/group things by components there are minimal amount of changes in software necessary when hardware changes. This is the biggest concept we want to preserve as much as possible as a software engineer. This increases reusability of components and shorten development time before the deadline. You will see that as we dig deeper into the Catbot python architecture this is the biggest goal of catbot. To maintain code reusability at the component level and customizability of relations outside of components.

Organizing code by component is the first example of such idea. By separating things by components, we can feed sub components into components that was never written for it to be used as a subcomponent, but if done correctly, everything should behave the way we structured it to be.
However, there is one caveat. You have to make sure the component is actually a component or else we will loose the flexibility of such an idea. There are few tricks and tips I (Hiroto) will give you further down this document that will make sure this is done correctly and any issue is caught early on and prevented. 

One of the biggest pitfalls is when we use a communication device. Imagine this scenario where a regular brushless motor is hooked up to an ESC, and the ESC takes in a PWM signal and a binary direction signal. The direction signal is fed in by an addressable latch. A latch is a component that can output 8 digital output and the latch takes in 5 inputs: 3 for digital(binary) address pins, 1 for enable, and 1 more for data. We are going to ignore the actual use and logic of these electrical devices here, but my question to you for this scenario is how many components did you have in total? Hint: one of the component is the PWM output device where it can send PWM signal to the motor. 

The answer is four with one extra fake component. 
1. PWM output device: this was given by the hint. Even though this device does not physically exist as an electrical component, in the code we create this device for several reasons. I will explain one of the reason in the next bullet, but think of this as each GPIO pin on the Raspberry Pi. 
2. Digital output device: if we have a PWM output device we have to have a Digital or binary version of it. Even though this is also the same pin on the Raspberry Pi we still consider as another component because when we initialize the GPIO pin we have to specify that one will be used for PWM and another is used for Digital output. One of the biggest benefit we get when we componentize GPIO Pin is that we can swap these for output signals from other devices like the latch.
3. Addressable Latch: the latch in the actual implementation does something odd where it creates a digital output device or the extra fake component, which follows a factory pattern from object oriented design patterns, and the created digital output device follows a proxy pattern. Do not worry if you don't know what any of those patterns are, but the important thing that these patterns allow us to do is now we can treat all of the output pins on the addressable pin as a regular digital output pins on the Raspberry Pi. Now all we have to worry about is inject this new output device into other components and treat it as if it is directly connected to the Raspberry Pi. This further simplify the components connected on top. 
4. Motor: The last component that is the most obvious here is the Motor component. The way I listed these components prevented us from falling into the pitfall of this scenario, but the mistake many people would make in this scenario is embedding the latch logic directly into the motor component. The issue with doing so is that now the two completely isolated electrical components are heavily coupled together which means if an EE decide that we need to hook up the latch to a valve then we have to take the latch logic out of motor and inject it into the valve logic. Even though the valve is a single digital output device and the motor is just a PWM and digital output signal we had to change two completely different things from the changes. However, if we break up the latch logic we can now just feed the fake digital output device into the valve and not have to worry about the logic of the motor. 

Now that we went through an example of the concept of componentization, I hope this cleared up some of the ways I create these components. Similar structure is used for things like I2C, ADC, and IO Expanders, where they act as a middle communication layer that handles the communication between the RPI and the actual components that we want to work with. If you ever find yourself working with more than 1 hardware documentation then it is a good signal to stop yourself and think is there really just one component? or can you break it down further.

## 2. Pin Config File

Now that we broke down our code into components wouldn't it be nice if you can just intertwine the inputs and outputs of each of these components in a single file? Well, I have a good news; you absolutely can. The pinconfig.json file exists for this exact reason. When these components are coupled just by output and input device components, you can just inject the hell out of these codes and not have any issues. How is that possible? Well let me show you an example:

![image](https://github.com/RIT-MDRC/Catbot/assets/61609289/44a0676c-bd37-48b2-8ae0-772fb42d9892)

Let's say you have the above in the pinconfig file. The top layer of dictionary object represents list of components, so we use the components `input_device`, `output_device`, and `pwm_output_device`. Inside we declare the identifier of the components we want to declare (e.g. `left_pressure` `lat_enb` `motor_1_speed`); we use these identifiers to point directly at the devices we want to use in the code. The value for each key is the values that will be used to declare those devices (e.g. `left_pressure` is made with pin number 27, `motor_1_speed` has a pin number of 4 and frequency of 1000Hz). Alright that is just the simple syntax, but what about if you want components within the higher components? 

![image](https://github.com/RIT-MDRC/Catbot/assets/61609289/3193d40d-8be8-43bf-b129-f2c6f8acdf55)

Here we utilizes a higher level component where we throw in a component `left_pressure` within an attribute of `left_muscle`. That makes total sense; hopefully. We can reference the names of the components we have declared as the parameter utilizing their identifiers. However, there is a bigger issue and that is the valve parameter. If you have done the exercise above that should immediately trigger a red flag, the valve parameter should take in a digital output device, but it directly takes in a pin number of the output device and creates an output device in the constructor. Well, that is true, but this is something the configurator does when it reads the config file. It finds these parameters that requires other components and automatically creates an instance of them on the spot, if necessary. In the state management section we will talk more about how we achieve this, but for the time being I want you to understand that I gave you the freedom to declare the configuration in two ways. 

1. Directly use the name of the components by their identifiers.
2. Directly pass in the sub-component's parameter as the value of the parent component's parameter.

The reason why I gave two ways of declaring the config file is because sometimes it is easier to read if we declare it as 2., but could be hard to track of all of the lower components which is why I give you 1. where all of the lower components are declared together. 
There are more complex examples that could be important to know, but everything above covers majority of the basic concept of the config file. 
If you want to see a full example of this config file you can go to [the config file](https://github.com/RIT-MDRC/Catbot/blob/c631ff0b9b8fbb41fc42c6b61d46a41927d53a0e/src/raspi/pinconfig.json).

## 3. State Management

The last fundamental concept I am going to cover in this page is the state management. The issue we still face, even with all of the work we do above, is that the script file would just couple all of the component back together when we try to control the lower level component in the main script. Although we rarely would do such thing in most of the sample file, it would still be nice if we can prevent such actions from ruining all of the work we did above. This is where the state management comes into play. If we can somehow point directly at the lower components without going through the higher components, we can eliminate ourselves from coupling the entire structure. In order to do that we utilized the identifier of the device names more. Conceptually our code goes to the state management and get the component we want to use just when we need it. If you have already tried running our sample code with higher level components, something you might notice is that the instance of the higher level components does not actually contain the instance of the lower level components. Instead it holds the identifiers of the lower components. That is the effect of the state management where we can achieve "zero" coupling by only holding the identifier of the components we don't actually have to care where our components are and just start calling methods and just point at the device we want to use. Here is an example of the sample code:

![image](https://github.com/RIT-MDRC/Catbot/assets/61609289/bcb5ad8d-cd1d-460d-922f-4315f49cad15)

Here is a simple sample file using one component and allow us to manually control the latch inputs and learn the latch behavior. Something you may have realized in this script is that there is only one variable, which is the variable i or user input. Everything else is just the constant variable set to the identifiers. Using the identifiers we can achieve something similar to pointers in C where we can point at the location that the device is stored in and not have to worry about scopes and control of the variables. This still doesn't prevent us from just throwing in a pointer that doesn't exist, but now we do not have to worry about where the components live and make the scripts stupidly simple and, more importantly, readable. 

But what if you want to just work without the state management? 
Well, if you really don't like the state management you still can work with these samples. You can just throw in the instance of the devices where the identifiers are and manipulate the devices regularly. Just because the state management is used does not prevent you from just creating the component structure manually and work with that. This is heavily used for us to test each of these methods where we would just directly call these methods with the device instance thrown in as the parameter. 

# Syntax

Now that we have learned a little bit about how these components work fundamentally and used. Let's get down deeper and talk about how these components are actually implemented. The most important thing to understand in the internals system of the architecture is that even though it seems like we have a central location that all of the devices are stored, it in fact does not. We have multiple dictionaries to simulate storage. There are several benefit to breaking it up. 
1. Security: This is one of the most important things to have in mind as 

