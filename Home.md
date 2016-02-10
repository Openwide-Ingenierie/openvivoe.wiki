Welcome to the openvivoe wiki!

This is the Open Source implementation of the Video In Vehicles Over Ethernet (VIVOE) norm. 

To compile the project for your system, we do not provide an intall.sh script yet. You may check by yourself that all dependencies are installed on your system (net-snmp, glib-2.0, gstreamer-1.0). Then you can run:
cmake -G "Unix Makefiles"
make
make install
