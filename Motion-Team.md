Having trouble getting the new Valkyrie code for task 2 to function properly. Please someone jump in to get it to work. I think we are only a few days from finishing task 1.

It appears that the Atlas and hopefully the our version of the Valkrie.
Moves the joints independently through a PID controller.

Here the definition of PID https://en.wikipedia.org/wiki/PID_controller

PID stands for proportional, integral and differential errors.
PID are constants feed to a controller that the controller uses to the joint
to a position that eliminates the error.
P is current error, I is previous error, and d is expected future error
based on the trend of error.

Reading demo.py that I showed the group that makes the Atlas robot walk and
move it arms. The joints current (P) errors are set to some value and the I
(past) and D (future) errors as set to zero.

The competition robot, Valkryie, may use a similar PID controller or some
other controller algorithm. I'm hoping it is similar as the IHMC group did
both Valkryie and the Atlas controllers.

I am assuming the kp_position array which has 29 values corresponds to the
29 joints in the Atlas robot. When I set all the values to zero the robot
collapses in a heap.

I am now setting one value, at a time, to zero and seeing what effect I hope
to know which array indexes control which joints.

Tuning PID controllers by hand is an art form and timecomsumimg. It is
better for all but simple systems to write an automated PID tuner.

Ideas:

Please feel free to explore each joint actuator works.

Notice the spring actuators will dampen the acceleration of the joint while storing the motor energy for release over a longer time period for smoother motion.

This means a simple shaft encode won't describe the motion. If we know the loading and unload of the spring dynamics then we could fairly accurately predict that joints motion over time.

The various force sensors  should be the variable component that will determine the dynamics of the joint. A foot in the air will make the ankle joint move quickly with less power to the motor then a foot with some or all the the weight of the robot on it.

This force however will differ slight depending whether the foot is accelerating forward, stopping or traveling back to the floor.

Click the different page at the bottom of this webpage to discovery much about the dynamics of the Valkyrie robot.

www.researchgate.net/figure/270911389_fig19_Figure-1-NASA-JSC's-Valkyrie-Humanoid-Robot-Valkyrie-has-44-actuated-degrees-of-freedom

What's joint impedance/

It is how stiff the joint is. The Valkyrie's elastic joint prover less jerky motion. This should make it abetter jumper.

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3649129/

A Genetic Walker: http://rednuht.org/genetic_walkers/


**To run the IHMC Valkyrie simulator**

install java 8 http://ubuntuhandbook.org/index.php/2015/01/install-openjdk-8-ubuntu-14-04-12-04-lts/

Install Mar eclipse. I install Mars 2

Then - https://ihmcrobotics.github.io/documentation/00-quickstart/00-quickstart/

This may not be what NASA delivers in the package but you can get familar with the IHMC

Valkyrie behaviors which will be accessible from a ros/gazebo interface

**This is the the api between the ihmc SCS and ROS/gazebo.**

It also explains the catkin work space build process.

https://github.com/ihmcrobotics/ihmc-ros-control

Peter got an error though from a missing effort controller configuration file.

Can we build off of this? https://www.youtube.com/watch?v=yci5FuI1ovk&feature=youtu.be

http://www.instructables.com/id/Hooking-up-a-Kinect-to-your-Computer-Using-Ubuntu/?ALLSTEPS
