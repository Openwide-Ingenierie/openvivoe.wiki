#Behaviour
This configuration file follows the rules of the [GLib's key files](https://developer.gnome.org/glib/stable/glib-Key-value-file-parser.html). It uses groups and keys to define a set of parameters the will be used by openvivoe.
Groups are defined using brackets, key are defined by their name, first word of a line, which precede a '='. As a example we have:

    `[Group_name]`

    `key_1=foo`

    `key_2=bar`

    `key3=foo,bar`
This is a group named "Group_name", containing 3 keys: "key_1", "key_2", "key_3" whith the corresponding value foo, bar and the list {foo,bar}. 

#Utility for OpenVivoe
This file has to major functions: it is used to initiate the content of the device's MIB, and to configuration the device's sources and receivers.

## Configure device's MIB
As you should know now, openvivoe uses [SNMPv2 prtocol](https://fr.wikipedia.org/wiki/Simple_Network_Management_Protocol) to control the streams. This protocol questions a data base named Management Information Base (MIB). In our case it will be filled by this configuration file. 
