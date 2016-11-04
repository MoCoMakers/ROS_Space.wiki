This seems like it is for sure the challenge it ran slow as heck on the VM machine. It only turn on one light. I guess it is waiting for the message back with the color and location of the lit light.

I am going to reinstall on my computer to see if it will run faster.

Go for it !

https://bitbucket.org/osrf/srcsim/wiki/tutorials?</p>

***note*** in the setup tutorial near the end this line appears in error
roslaunch ihmc_valkyrie_ros valkyrie_warmup_graddle_cache.launch

There s only one 'd' in gradle.
try: "roslaunch ihmc_valkyrie_ros valkyrie_warmup_gradle_cache.launch" instead it work for me.
osrun command not found error 
Also I running the test script got a Controller Spawner error and later got a "rosrun command not found" when the launch file trying to run walk_test.py

try "sudo apt-get install ros-indigo-rosbash" to fix the rosrun problem.

Still lots of errors when trying to run task2
Got ros_video.py working with quail1.launch task1. You need to change multisense_sl to multisense in the topic name.
run "rostopic list" to find all available topics. run "rostopic find <topic_name>" (ie. rostopic find multisense/camera/left/image_raw) to find info on message.