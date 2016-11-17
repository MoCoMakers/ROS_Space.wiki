Please focus on the first two tasks in the qualification phase.

Task 1
The first task will require teams to find a series of lights on a panel. R5 will start standing in front of a textured panel that contains a number of colored lights. One at a time, the lights will turn on in a random pattern. Each light will remain on for fixed period of time, between 5 and 20 seconds. The light pattern starts once simulation is run, and will continue until simulation is complete.
Successful completion of Qualification Task 1 will entail:
1. Correctly identify ten lights in a row.
2. Light identification consists of an RGB value and position in R5's head frame.
a. Both the RGB and position values are allowed an error tolerance that is TBD.

Task 2
The second task requires teams to press a button that opens a door, and then walk through the doorway.
The button will be located on a wall and will be brightly colored and textured. R5 will start in front of the wall. The doorway will be located next to the button, and will open when the button is pushed.
Successful completion of the Qualification Task 2
will entail:
1. Pushing the button.
2. Walking through the doorway, where R5 must walk one (1) meter beyond the door without falling.

What to do first?
Here is a good diagram of the ROS Gazebo system - http://gazebosim.org/tutorials/?tut=ros_control
GO here to setup competion system and red tutorials on the first two tasks.

https://bitbucket.org/osrf/srcsim/wiki/tutorials?   *** note word is this only runs on 4+ core machines

The stuff below is old load the code will mess up the current SRCsim system.

**************************************************************************************
Follow the setup and tutorials here. https://bitbucket.org/osrf/srcsim/wiki/tutorials

Call me to talk about what task you want to work on. Since it is a competition. I'm not putting any more code up here until we get a secure wiki. I send you task 1 sample code to help you get used to publishing and subscribing to ros topics, opencv machine vision, etc. The latest file is call depth.py which correctly detects the color and pixel position of the center of the lit leds. 

Gowtham, the new guy from Umd will be taking the disparity data for the frame an returning a pixel depth value. He will then write the transform algorithm to convert that value and the x,y pixel location into a 3D cartesian coordinate with the robot head being the origin.

Every below is old. Kept for reference for later enhancements.
 
1) Install Ubuntu 14.04
Here what I did: http://www.everydaylinuxuser.com/2014/05/install-ubuntu-1404-alongside-windows.html

I backed up my Windows8.1 system first. In case the partitioning failed or I choose the wrong option on the Ubuntu install page (you can choose to install over windows - DON'T)

You could install on a bootable drive but you are on your own there.

You can get Ubuntu running in Virtual Box using the Live CD to install the OS. But we are limited to 128MB of video memory, which means the 3D environment will run, but it will be very laggy. You want the 64-bit version:
http://releases.ubuntu.com/14.04/

2) Install ROS (indigo version) and Gazebo.
http://gazebosim.org/tutorials/?tut=ros_wrapper_versions

Also see the second chapter of: [A Gentle Introduction to ROS](https://cse.sc.edu/~jokane/agitr/agitr-letter.pdf)

3) If you can find a version of the the Valkyrie R5 simulation by all means install it and please share the instruction link with the group, if it works.

Otherwise install the DRCsim version of the Boston Dynamics/Google simulator.
The reason I recommend this is that we can start now writing software for the Multisense SL camera/scanner. The first task only requires machine vision. This is a good opportunity to learn MIT's OpenCV software the most popular machine vision software. OpenCv and Python will be loaded in steps 1 & 2 above.

http://gazebosim.org/tutorials?tut=drcsim_install&cat=drcsim
 

4) Learn python. http://www.learnpython.org/ I'd like to use python version 2.7 and/or C++ for the unless there is a needed feature supported by a later version. You may use any language you can get to run under ROS indigo and Gazebo, but must take responsibility of its support for the rest of the team. Python calls C++ libraries for many task that require speed/heavy processing.

I would like to see us complete task 1 at Sunday night's meeting using openCV and Python.
I have already used openCV's cv2.minMaxLoc to successfully track a laser pointer dot.

This may do the trick. We won't know till we get the simulated led grid. I'd like to try it for Sunday night and then get each of you to try different vision filters.

http://www.pyimagesearch.com/2014/09/29/finding-brightest-spot-image-using-python-opencv/
We may get better results by running the software for both the left and right camera and comparing the results.

Here is the code that got the Atlas robot to move its head, walk and raise its arm you say tonight.
http://gazebosim.org/tutorials?tut=drcsim_switch_modes&cat=

While there is no guarantee that the NASA R5 robot simulator will behave similarly, I am guess and hoping that it will be.

Everyone is encouraged to add a large block to the simulation model start writing code to move an arm, hand and figure to a top corner of the block.

Here are other tasks we need done now. Please step up and choose one.

1) Decipher the format of the multisense_sl/camera/left/image_raw message stream so we can subscribe to it and feed it into out opencv code that find LED color and position.

2) Learn how to build models for the simuator. We need a LED grid model, a door open button model and door model.
Here is a good tutorial on the ros gazebo sturucture http://gazebosim.org/tutorials/?tut=ros_control

3) Start exploring and reading up on Gazebo  world psychics and atlas model properties.

4) Start developing formulas that combine all moving body parts to find the present center of gravity, inertia, etc.
5) simplest methods of balancing, stopping, etc. without tipping over. ie. as one arm goes forward to push the button the other arm can go backwards an equal amount and opposite direction.

Feel free to call or email me, build smaller teams to tackle specific tasks. Please start throwing out various approaches that come to mind to push the button and walk/run/jump through the door.

It appears we can try task 1 & 2 an unlimited amount of times and submit our best results. Why not package a virtual machine and automatic generation of trials and distribute it to thousand of computers. Like "Seti @ Home" - http://setiathome.ssl.berkeley.edu/. Then we can try a trillion different attempts at the two tasks and pick the best result.

Our machine learning expert, Jeff, could then apply some algorithms to allow us to generate ever improving software versions over countless interactions.

Better yet, lets add a human controlled player that our R5 can chase through a series of doors, in order to get millions of people to load our simulator on their machines !

After we make it to the final round we can develop cheap stick accelerometers to sell on Kick starter that would  allow home users to control virtual R5s to do the three final competition task nd train our virtual R5 to run the course in optimal time.

I'd like the team/person to install and run the two below tutorials. Which is what I have demoed so far.

http://gazebosim.org/tutorials?tut=drcsim_switch_modes&cat=

http://gazebosim.org/tutorials?tut=drcsim_switch_modes&cat=

Then I'd like you to create the above stacks programmatically from data stored in a database. I tried to modify the demo.py program and run it. I couldn't because its components where not being put into the right folders or possible the some script or configuration script did run.

I'd like a system that allows a team to edit a file name it something different and hit run.

You can open separate shells and roslaunch a simulation or rosrun a node. We can even build a shell script to launch multiple terminals to execute at once.

I want to have a python driver that queries a database and could run many simulations at once, store the result logs and computed scores. Then we could have a recurse algorithm runs thousands/millions of combinations and permutation of solutions automatically.

The basic database and schema are attached.

see:

http://stackoverflow.com/questions/4256107/running-bash-commands-in-python

http://stackoverflow.com/questions/7152340/using-python-subprocess-call-to-invoke-python-script

Running commands from python is rospy

http://wiki.ros.org/Nodes

Conceptual overview of Catkin - a build system for packages that set up worlds, and robots

wiki.ros.org/catkin/conceptual_overview#Overview

Team composition requirements:

https://ninesights.ninesigma.com/documents/portlet_file_entry/15108047/Challenge+Eligibility+Checklist+FNL.pdf/0ee9e330-0d3a-4865-997c-e5d3acaab304

The competitor Packet:
https://ninesights.ninesigma.com/documents/15108047/0/Competitor+Packet/d057db6e-ebd9-4b51-a3ea-1cbf71b932d3?utm_source=SilverpopMailing&utm_medium=email&utm_campaign=NASA%20SRC%20-%20Competitor%20Packets%20(1)&utm_content=&spMailingID=26924605&spUserID=MzgwNjkyMjA1MzEwS0&spJobID=905217206&spReportId=OTA1MjE3MjA2S0

tutorial to use for installing ROS Indigo on Ubuntu 14.04

http://wiki.ros.org/indigo/Installation/Ubuntu

Lets blow NASA away !