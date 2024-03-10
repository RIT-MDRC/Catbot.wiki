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
ME should not be looking at this code. (Trust me, do not waste your time. If you want to then you are in the wrong field)

## Samples

The samples folder contains sample code that EE or ME can run and test out the hardware. 
Each file should explain what its purpose is and which components it tests. If not, ask the original creator. Ask SE if you don't know how.
