vivoe-stream.conf will be use to restrict the format you want openvivoe to use. In "default" mode it uses the following encoding and resolutions:
* resolutions: 576i, 720p, 1080i, 1080p
* encoding: RAW (RGB, YCbCr, Monochrome), MPEG-4, JPEG2000

OpenVivoe uses the Glib to parse it configurations, to have more information about this kind of configuration, go [here](https://developer.gnome.org/glib/stable/glib-Key-value-file-parser.html)!

You should see somethink like [this](https://github.com/Openwide-Ingenierie/openvivoe/blob/master/conf/vivoe-stream.conf). Group names are [RAW], [MPEG-4], [JPEG2000], you can specify to openvivoe to only use RAW and JPEG2000 by commenting (deleting) the group [MPEG-4] and so on. You can also specify for each encoding format the resolution(s) to use. To do so, just set the key **encoding** to:
* all:         if you want openvivoe to use all supported resolutions.
* 720p,1080i:  if you want openvivoe to use only 720x1280 progressive or 1080x1920 interlace video formats.