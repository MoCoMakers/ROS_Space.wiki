Started on lidar code. Have some laserscan data but it all infinite ranges and intensity of 1.0. Once it is working here are a bunch of filters for it.
http://wiki.ros.org/laser_filters

Just uploaded new ros_video.py 11/4/16 2:29pm
This works with srcsim. Launch it after running "roslaunch srcsim qual1.launch extra_gazebo_args:="-r" init:="true"" in separate terminal.

Right now it just sends a start command to the simunator. You can see the big screen turn white
 and then each led come on and off. The simplest way to detect the led is to save the last video frame and compare the current one. The difference will be the led area. Then we need to get a depth. Someone start working on the laser scan/point cloud.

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

Interesting OpenCV concepts to explore:

simple blob to make a mask<br>
goodFeaturesToTrack to initialize a point-based tracker of an object.

HoughLinesP - find line segments - as in perspective lines

http://docs.opencv.org/2.4/modules/features2d/doc/common_interfaces_of_feature_detectors.html?highlight=featuredetector#FeatureDetector%20:%20public%20Algorithm

FREAK - http://docs.opencv.org/2.4/modules/features2d/doc/common_interfaces_of_feature_detectors.html?highlight=featuredetector#FeatureDetector%20:%20public%20Algorithm

