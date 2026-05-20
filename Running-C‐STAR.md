To begin, view _Connecting to C-STAR_ to ensure you can access C-STAR wirelessly. You would otherwise have to trail the bot as it maps the garage to maintain the wired connection. Typically, the PC is connected over Wi-Fi to C-STAR using Command Prompt.

# Before Activating C-STAR

Before activating C-STAR, a few steps need to be taken: Set up the Host Program and decide what method of movement is desired for C-STAR.

## Setting Up the Host Program

C-STAR's RPi handles all the local processes of the bot. This includes movement, positioning, collecting audio, and creating data packets. These data packets are sent over Wi-Fi connection to offload processing of this data to the PC. The PC collects and analyzes the data from C-STAR to create the delamination map in real time. All of the PC's code for receiving data and creating a map is in a single Python script called the Host Program. The Host Program is included in this repository but is not used by the RPi, rather it should be downloaded to the PC.

Before the Host Program can be used, it needs to be slightly modified. 

In line 181 is the following: `value = audio_manager("C:/Users/cathe/Desktop/received.wav") # UPDATE TO PROPER PATH`

Replace `C:/Users/cathe/Desktop/received.wav` to the directory where the Host Program is located on the PC, then `/received.wav`. Or, `[Filepath for host_program.py]/received.wav`. 

In line 188 is the following: `server = await websockets.serve(save_audio, "0.0.0.0", 8764)  # Replace with your server address and port`

Replace `0.0.0.0` with the RPi IPv4 address you are attempting to connect to. Keep the quotation marks.

Make sure you are able to run the Host Program on your PC. When in the Command Prompt, inside the directory where the program is located, the command is `python host_program.py`.

## Deciding How C-STAR Will Move

As C-STAR's full autonomous movement has not been finalized, it is recommended to use manual drive, either through keyboard or joystick input, the latter of which will require a Bluetooth connection. 

### Keyboard Movement

This method of movement uses the WASD and Enter Key on your PC. It requires you to run the Python program /control/motor_test_wasd.py on C-STAR.

To control the bot, hit `W then Enter` to move straight, `S then Enter` to move backwards, `D then Enter` to rotate clockwise, and `A then Enter` to rotate counterclockwise. You can make C-STAR stop moving by killing the motor_test_wasd.py program with `Ctrl+C`. You can always rerun the program to resume movement.

### Joystick Movement

This method of control has been tested with a PlayStation Sony DualSense Wireless Controller and utilizes a joystick. It requires you to establish a Bluetooth connection between the controller and C-STAR, then run /control/motor_test_controller.py on C-STAR.

To establish a Bluetooth connection, you will need to ensure the PC has Bluetooth turned on and put the controller into pairing mode. Use `bluetoothctl` and `scan on` to scan for available devices and find the MAC address of the controller. Then, run `pair [MAC address]`, `connect [MAC address]`, `trust [MAC address]`, and `exit`.

The joystick program works similarly to the keyboard program, in that forward and backward on the joystick reflects on C-STAR, while right and left dictate which way C-STAR rotates. However, unlike with keyboard inputs, the bot will respond continually to joystick input, meaning it will stop automatically when the joystick is not being used.

# Activating C-STAR

When ready to start C-STAR, mind the position and orientation of the bot's starting place. It is best to start in an area where obstacles are close by so the LiDAR will have an easier time understanding its surrounding and relative position.

C-STAR requires many processes (ROS2 nodes) to run asynchronously in order to run properly. These nodes must be activated in the proper order. Normally, each node requires its own terminal to run in, meaning the user needs to open several terminals on their PC, all remotely connected to the RPi, to run the bot. Alternatively, there is a separate command that can be used to handle many nodes at once. The former process is better tested and can make debugging easier, however the latter remains an option for ease.

To start, enter the `/ros2_ws/src` directory for each node/terminal. 

### Running C-STAR with Manual Drive

1. ros2 launch cstar_bot_description display.launch.py
2. ros2 launch rplidar_ros rplidar_a1_launch.py
3. ros2 launch rf2o_laser_odometry rf2o_laser_odometry.launch.py
4. ros2 launch slam_toolbox online_async_launch.py
5. ros2 run pose_listener pose_listener_exe (check these are the right names)
6. Activate the Host Program on the PC
7. ros2 run audio_sender audio_sender_exe
(movement)

### Running C-STAR Autonomously (In-Progress)

1. ros2 launch cstar_bot_description display.launch.py
2. ros2 launch rplidar_ros rplidar_a1_launch.py
3. ros2 launch rf2o_laser_odometry rf2o_laser_odometry.launch.py
3.5 ros2 encoder thing (but make sure it's not just set to circle, or maybe don't use at all right now)
4. ros2 launch slam_toolbox online_async_launch.py
5. ros2 run pose_listener pose_listener_exe 
6. ros2 run audio_sender audio_sender_exe
6. ros2 launch nav2_bringup navigation_launch.py
7. (Optional for debugging with RViz2) ros2 run nav2_costmap_2d_markers voxel_grid:=/local_costmap/voxel_grid visualization_marker:=/my_marker
8. motor controller, waypoints, follow waypoints


# Known Issues