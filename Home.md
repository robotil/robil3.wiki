Welcome to the robil3 wiki!

all changes are done in src/Framework folder, mostly in these folders: robil2conf, robil2tf and loc. 

These changes are related to the transition to Unity system and usage of SLAM (HECTOR)
changes made on robil 2 as part of first steps in the new Robil project (Robil3):

robil2tf/launch:
* robilTFpublisher.launch: this is the original file used with Gazebo.
this file generates the robil2TF_node which publishes the static transformations to the TF tree as described in the launch file itself.

* robilTFpublisher_Unity.launch: same role as robilTFpublisher but modified to adapt the UNITY and SLAM requirements. this file is moved on to robil3 repository.




