Note: All files and paths referenced are relative to C:\Users\Optitrack\Documents\ROS_Robot_Tracking\

Prep:
Mark desired robots with pre defined marker layouts
Turn on Optitrack system

On motive computer:
Start up Motive
Open project Streaming.ttp
Drag + drop desired rigid bodies .tra files from Rigid Bodies\ into Motive
Open data streaming panel.
(Verify settings are correct: local interface, up axis, multicast interface, vrpn broadcast port).
Verify that "Broadcast Frame Data" is checked under the VRPN Streaming Engine section.
Ideally no settings will have to be changed since they should be set when Streaming.ttp was opened.


On your computer:
Connect to motive wifi network
Run "roscore" (with local rosmaster ip)
Run in seperate terminal "roslaunch vrpn_client_ros server:=motive computer ip, probably 192.168.0.79"
Wait for vrpn_client_ros to inform you that it has found a new sender

You are now ready to use your robot position with ROS!
vrpn_client_ros publishes a geometry_msgs/Pose msg to /vrpn_client_node/[RigidBodyName]/pose

When shutting down:
Please try not to save the project if prompted. It will save the rigid bodies with it.