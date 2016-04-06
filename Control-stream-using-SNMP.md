# Simple Network Management Protocol
OpenVivoe uses [SNMPv2](https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol) to control it streams. SNMP is based on the idea that a network will contain an manager and managed devices. Each managed device will keep updated a data base: the Management Information Base (or MIB), that contains relevant information. The manager can then query each managed device using SNMP requests such as : 
* GET request: to get information from the MIB
* SET request: to set information in the MIB

An managed device should run a SNMP Agent to be able to respond to the manager's requests. It can also send **Trap notification messages** to the manager, if a unexpected error occurs. 

This is the protocol used in OpenVivoe to control the streams. In addition, in OpenVivoe there are 4 different kinds of devices:

1. Service Providers ( devices that have cameras connected)
2. Service Users (devices that have screens connected)
3. Both (devices that have both camera(s) and screen(s) connected)
4. The manager (the device that will control others trough SNMP)

Service Providers are used to send stream through multicast, Service User are used to receive streams from multicast groups, and device labelled as "Both" can both stream and receive streams. The manager is the device that will command managed devices to start/stop streaming, that will specify to Service User the multicast group they should listen to.

Let's image this scenario: you have three devices:

* One with a webcam, with IP: 192.168.1.1
* One with a screen, with IP: 192.168.1.2
* A manager

You have configured `vivoe-mibs.conf` to have device in normal Mode:

