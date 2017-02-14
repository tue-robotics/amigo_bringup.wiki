#Amigo configuration and startup#
Bringing up the robot involves making the hardware and software work closely together. Synchronization is of the utmost importance, because if the state of the hardware is different from the state that the software thinks the hardware is in, accidents will happen!

Directories: launch, machines, parameters

###Launch###
This directory contains the ROS launch files (hence the .launch extension) to start nodes, a master, and/or setup initialization requirements, such as parameters.

###Machines###
Because Amigo is controlled by three separate (but networked) computers (amigo1, amigo2 and amigo3), it must be known before the actual initialization which piece of I/O hardware (e.g. laser, microphone, speaker, kinect) is connected to which computer. This is NOT actually decided here, but is MUST be known here. (At the moment all I/O devices are connected to amigo1.)

###Parameters###
The parameters directory contains a number of sub directories that hold .yaml files ("YAML Ain't Markup Language"). YAML is a human-readable data serialization language. It is commonly used for configuration files to set all kinds of parameters, start values, etc. In this case YAML files are used both on Orocos and ROS level to avoid having hard coded values in the software. 
