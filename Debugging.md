The Data Display Debugger (ddd) is a useful tool for developing and testing code in ESP-r. This can be set up in Linux or the Docker container relatively easily. For the Docker container the X11 server will have to be running and the container will have to be configured per the instructions in the [**Running the Graphical Interface**](https://github.com/ESP-rCommunity/ESP-rSource/wiki/Docker-Set-up#running-the-graphical-interface) section.

The steps for installing and running the debugger with ESP-r are as follows (for Ubuntu or the Docker container):
1. Within the container or in a bash terminal type the command `apt-get update`
2. Then type the command `apt-get install -y gdb ddd`
3. Compile ESP-r with debugging symbols: `./Install -d /usr/esru/devel/ --no_training --extra-debug --gcc4 --silent`
4. Create a model that will call the part of the code you want to test. Make sure to create simulation presets. Navigate into the `cfg` folder.
5. Use the following command to start the debugger: `ddd /usr/esru/devel/bin/bps`
6. The debugging symbols will hopefully load. At the top on the menu click "File" then "Open Source". A new window will open listing the ESP-r source code file. Select the file(s) you wish to inspect.
7. Place breakpoints at the critical spots in the code.
8. Once all the breakpoints are in place run ESP-r. From the top menu click "Program" then "Run". An arguments window will pop up. In the "Run with Arguments" field type `-file <MODEL>.cfg -p <PRESET> silent`, where `<MODEL>` is the name of the model and `<PRESET>` is the name of the simulation preset. When ready click "Run".
9. Usage of DDD is beyond the scope of this Wiki and the interested reader is directed to the [DDD website](https://www.gnu.org/software/ddd/) for further details