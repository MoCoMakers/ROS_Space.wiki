Got ros-video.py running with srcsim competion code. see these changes needed.
Got ros_video.py working with quail1.launch task1. You need to change multisense_sl to multisense in the topic name.
run "rostopic list" to find all available topics. run "rostopic find <topic_name>" (ie. rostopic find multisense/camera/left/image_raw) to find info on message.

Here are the install instruction for the ROS/Gazebo interface for the Oculus Rift 3D viewer.
http://gazebosim.org/tutorials?tut=oculus

I am working on a full body skeleton machine vision motion capture. Will bring what I have tomorrow.

If we can't afford $600 for the Oculus Rift here is a VR version that works with any android smart phone or tablet.
https://developers.google.com/vr/

Python wrapper - https://github.com/wwwtyro/python-ovrsdk

Tutorial for python opencv use of robot vision camera. http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython
I modified this code with ros_video.py

This is a sample of calculating distance to a know object. We shouldn't have use it, because the mutlisense_sl camera is suppose to have a pixel depth video topic

http://www.pyimagesearch.com/2015/01/19/cind-distance-camera-objectmarker-using-python-opencv/

