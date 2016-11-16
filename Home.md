Memory is a ROS package allowing one user to play a memory game (link github application) the interaction with 2 NAO robots.

To install it, you also need these dependencies:
-## animations ##: https://github.com/asselbor/animations
-## (optional) features_face ##: https://github.com/asselbor/features_face -> extract position
-## (optional) record_audio_video ##: https://github.com/asselbor/record_audio_video
note: comment the lines assigned to these optional packages in the launch/memory_launch.launch if you don't want to use them.

to Launch it:
roslaunch memory memory_launch.launch identity:="name of the user"