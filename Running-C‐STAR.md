To begin, view _Connecting to C-STAR_ to ensure you can access C-STAR wirelessly. You would otherwise have to trail the bot as it maps the garage to maintain the wired connection. Typically, the PC is connected over Wi-Fi to C-STAR using Command Prompt.

## Before Activating C-STAR

Before activating C-STAR, a few steps need to be taken: Set up the Host Program and decide what method of movement is desired for C-STAR.

### Setting Up the Host Program

C-STAR's RPi handles all the local processes of the bot. This includes movement, positioning, collecting audio, and creating data packets. These data packets are sent over Wi-Fi connection to offload processing of this data to the PC. The PC collects and analyzes the data from C-STAR and create the delamination map in real time. All of the PC's code for receiving data and creating a map is in a single Python script called the Host Program. The Host Program is included in this repository but is not used by the RPi, rather it should be downloaded to the PC.

Before the Host Program can be used, it needs to be slightly modified. 

### Deciding How C-STAR Will Move

As C-STAR's full autonomous movement has not been finalized, it is recommended to use manual drive, either through keyboard or joystick input, the latter of which will require a Bluetooth connection. 

## Activating C-STAR