Here you can find the instructions to set up your machine to be able to follow the Scipion tutorial session.

There will be two options to follow up the tutorial session:

1. To set up your own Scipion machine using VirtualBox:
A VirtualBox virtual appliance, that you could easily launch from your own computer using [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) application, is ready to be downloaded from [here](http://scipion.cnb.csic.es/downloads/vm/Scipion_ICS_ubuntu16.vdi). Then follow the next steps:

1.1. Create a new Virtual Machine (Type Linux and Version Ubuntu).

1.2. Assign at least 4 GB memory.

1.3. Choose as existing hard disk the virtual appliance downloaded (vdi).

1.4. Create.

1.5. Start it and login with user scipion and password scipionICS.
By default the virtual machine screen is quite small, to resize it open a terminal and type
xrandr -q and choose the resolution that fits better your laptop screen and then set it up with xrandr -s wxh (e.g. 1280x1024).

You can open Scipion by clicking on the desktop shortcut. There are two demo projects to follow the session. Processing might be slow though since number of cores and RAM are virtualized and not very high.

2. To use a virtual machine on Amazon cloud (AWS):
A number of AWS instances will be ready during the session to be used by the students. Connections details will be given at that time, and the only required software will be a web browser and a reasonable internet connection.


## Launching an acquisition simulation
Go to a terminal and run
```
scipion python em-facilities/complex_workflow_demo.py
```
This will open a form to set up the preprocessing workflow. Firstly, you must introduce a 'User Name' and 'Sample Name' .

All the parameters in the 'pre-processing' section are optional and the default values are fine for the demo data set. However you can play setting the parameters in some way. For instance:
 * We know that the sample belongs to the 'd2' symmetry group.
 * The movies have 16 frames, thus you cat skip some of them by indicating a certain 'Frames range'.
 * The manual picking can be skipped if we choose the Eman2 Sparx protocol and setting an 'estimated particle size' of 250A.  **Eman2 must to be installed!**
 * We can add optional protocols with the corresponding check boxes. The 'Optical flow' protocol performs a refined local alignment. On the other hand, 'Xmipp Ransac' and 'Eman Initial Volume' estimate a set of initial volumes, then if selected the workflow will include the 'Xmipp swarm' protocol that find a consensus initial volume.

For the 'GPU usage' section, if you are running AWS machine, we strongly recommend to set the GPU id for MotionCor2 at '0' (leaving the rest at '-1').
Alternatively, if you are running Scipion in a VirtualBox machine you are not able to use GPU acceleration, therefore remain all the GPU ids at '-1'.

Now, we are able to start the simulation acquisition by clicking on 'Create New Session'.

A Scipion windows should be opened showing a project according to the parameters introduced in the form. A Scipion project is made of a tree of individual boxes that we call 'protocols'. Every protocol performs a single operation such as align movies, estimate the CTFs, pick particles...

This project is fully scheduled, so after a while, the 'import movies' protocol will start to take movies and the data will flow down to the child protocols as it's ready to be processed.


