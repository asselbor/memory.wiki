Memory is a ROS package allowing to play a memory game (link github application) against 2 NAO humanoid robots.

## Dependencies:
To install it, you also need these dependencies:
### -animations:
 https://github.com/asselbor/animations
library containing animations launched by robot during the game
### -(optional) features_face:
 https://github.com/asselbor/features_face -> extract position
library allowing to extract features of the user face and in particular the position in space where he is looking at.
### -(optional) record_audio_video:
 https://github.com/asselbor/record_audio_video
Library allowing to record the game (audio & sound)

note: comment the lines assigned to these optional packages in the launch/memory_launch.launch if you don't want to use them.

## Parameters:
parkinson_scale: [0, 3], 0 robot not moving at all, 3 insensitivity or idle movements very high
game_number: [0, 3], for each number different cards can be returned

## Launch:
to Launch it:
roslaunch memory memory_launch.launch identity:="name of the user"