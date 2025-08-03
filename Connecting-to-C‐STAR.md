In order to connect to C-STAR, the robot must be turned on. Click the power button on C-STAR’s chassis to turn on the bot. The button’s LED will turn green, and the 24-V battery will power the hardware inside the chassis and activate the fans. If this doesn’t occur, the battery may need charging. Use the power cord to charge the battery. In general, as C-STAR is an autonomously moving bot, it will not be physically connected to anything while active, but charging the battery will require plugging the bot into a wall outlet or portable power source. To ensure the bot does not activate any processes that might lead to its damage while plugged into something, do not have any ROS2 nodes activated while charging the battery.

When working with C-STAR, 2 computers are involved: The **Raspberry Pi** (RPi) inside the chassis, which acts as the brain of C-STAR itself, and a separate **Personal Computer** (PC, Windows preferred). The RPi contains all the software that handles C-STAR’s local processes – essentially all the code in this repository – and the code can be accessed and modified through connecting to the RPi.

### Before Heading Into the Field

Generally, when using C-STAR, the RPi will not need to be accessed physically, as the PC can be used to access and modify the RPi’s files remotely, as well as activate the bot's processes. However, there will likely be situations where the RPi does need to be physically accessed, as certain information about the RPi will need to be known for the PC to have remote access. For example, you may need to adjust the network that the RPi is connected to or find the IPv4 address the RPi is using on that network, which can be difficult to do remotely. This is easily solved by connecting the RPi to a monitor, which opens the Ubuntu Desktop UI, and checking the network settings as you would any other computer. 

To access the RPi directly, it must be turned on and, using a Micro HDMI port on the RPi board, plugged into a monitor. The RPi can be accessed by lifting the loose panel on the chassis. A keyboard and mouse need to also be connected. There are free USB ports on the RPi board for this. Now you will see the monitor display the RPi’s UI and need to input a password (this was provided to C-STAR’s original client). Make sure the RPi is connected to the network that you want it to be on while it maps delaminations. When C-STAR is turned off and on again, it will generally connect to the network it was last connected to (there are way to do this more certainly, such as by modifying scripts for network connection in the RPi system). Find the IPv4 address attached to that network and document it. 

Note that the C-STAR team has adjusted settings for the RPi that allow it to be accessed remotely. These settings should not be changed as they are required for mapping delaminations using the method employed by the C-STAR team. If they have been changed, they'll have to be adjusted while directly connected to the RPi. They're typically accessed in the normal Settings and related to Remote Sharing.

As the IPv4 address attached to a network can occasionally change without prompting, sometimes it is inconvenient to confirm C-STAR’s IPv4 address while in the field. Therefore, there is a backup plan for confirming the IPv4 address that does not require a separate monitor, keyboard, and mouse, however its setup requires direct connection to the RPi. Connect an Ethernet cable between the RPi (the board has an Ethernet port) and the PC that will be used in the field. The Ethernet cable should also be the one you would use in the field. Confirm the IPv4 address that the RPi uses for the Ethernet connection and document it. This way, even if you do not have a monitor, keyboard, and mouse, you should always be able to remotely access the RPi through Ethernet connection between the RPi and PC, which can help with connecting to the proper wireless network for running C-STAR.

To see all IPv4 addresses being used by the RPi on available networks (such as if it can access a Wi-Fi network and is plugged into Ethernet), you can use the command `ifconfig` in the RPi Command Terminal. If you can access the RPi's Desktop UI, you can also look at the Network Settings.

### Connecting Remotely Through Ethernet and Command Prompt

To connect to the RPi using Ethernet, ensure an Ethernet cable is connected between the RPi and the PC. On the PC, open the Command Prompt and type the following command:

`ssh cstar-capstone@[CSTAR's Ethernet IPv4 address]`

For example, `ssh cstar-capstone@192.168.1.111`. You will then be prompted to enter the password to C-STAR. You will not see the characters as you type for security reasons.

Once connected, the Command Prompt interface will be turned into the Linux Command Terminal on the RPi. You will be able to activate, access, and modify C-STAR internally just as if you were using the Command Terminal on the RPi. Here, you can use `ifconfig` to determine the RPi IPv4 address connected to the Wi-Fi network. You can also leave remote access by entering `exit`. You can open several terminals simultaneously as well by connecting remotely for each prompt window you open.

### Connecting Remotely Through Wi-Fi and Command Prompt

Ensure that the RPi and PC are connected to the same Wi-Fi network. Just as with Ethernet, use the following command:

`ssh cstar-capstone@[CSTAR's Wi-Fi IPv4 address]`

You will then be prompted to enter the password. The Command Prompt interface will be turned into the Linux Command Terminal on the RPi. As this is completely wireless, this is the most common setup for activating C-STAR's processes.

### Connecting Remotely Through Remote Desktop Connection

If there is need to access the RPI's Desktop UI remotely, this is also possible but tends to be slow. Open the Remote Desktop Connection app on your PC. For Windows users, this is already installed and just needs to be searched for and opened. Mac users will need to install the [Microsoft Remote Desktop App](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-mac).

Because the RPi has been set up with XRDP server, you will be able to access C-STAR's Desktop UI remotely, allowing you to check Network Settings without being confined to the Linux Command Terminal. Connecting this way will only work if the RPi is turned on but logged out. Turning off the RPi does not guarantee it won't be logged on when you boot it up again, so you should always ensure you are logged out when finished with directly accessing the RPi. 

Enter the IPv4 address you want to use (Ethernet or Wi-Fi) under "Computer" and hit Connect. Then click Yes. Enter the username and password (username is `cstar-capstone`). You will be taken to a new window and be prompted to authenticate up to three times.

Sometimes if you exit this connection, a reboot is required for the RPi to be accessed with its own monitor and keyboard again. Thus, it is recommended to type `sudo reboot` in the terminal to close Remote Desktop Connection. `sudo reboot` is a useful command for rebooting the RPi from the Command Terminal.

### Troubleshooting

To test whether your PC can see the RPi, you can type the following into the command-line:

`ping [accessible IPv4 address of C-STAR]` 

For example, `ping 192.168.1.111`.

If you get responses, then you should be able to remotely access the RPi. Otherwise, the RPi is not powered on, the devices are not on the same network, or the incorrect IPv4 address is being used.

You can stop pinging with `Ctrl+C` on Windows.
