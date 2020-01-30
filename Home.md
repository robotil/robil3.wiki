Welcome to the robil3 wiki!

# Changes done from Robil2

all changes are done in src/Framework folder, mostly in these folders: robil2conf, robil2tf and loc. 

These changes are related to the transition to Unity system and usage of SLAM (HECTOR)
changes made on robil 2 as part of first steps in the new Robil project (Robil3):

robil2tf/launch:
* robilTFpublisher.launch: the original file used with Gazebo (robil2).
this file generates the robil2TF_node which publishes the static transformations to the TF tree as described in the launch file itself.

* robilTFpublisher_Unity.launch: same role as robilTFpublisher but modified to adapt the UNITY and SLAM requirements. this file is moved on to robil3 repository.

robil2conf/launch
* frameworkInit.launch: the original file used with Gazebo (robil2).
This file generates all the essential **nodes** and **launch files** required to operate the robot itself. 
E.g.:robilTFpublisher/launch, Lidar node, Localization node and more

* frameworkUnity.launch: : same role as robilTFpublisher but modified to adapt the UNITY and SLAM requirements. this file is moved on to robil3 repository.






