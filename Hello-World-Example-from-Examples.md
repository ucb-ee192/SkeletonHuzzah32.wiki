Examples are located in:
~/home/.platformio/packages/framework-espidf/examples

File-> Open Folder -> examples/espidf-hello-world
(also can be downloaded from github:
https://github.com/platformio/platform-espressif32/blob/master/examples/espidf-hello-world/src/hello_world_main.c
6.1 build (takes about 6 minutes)
6.2 check baud rate in platformio.ini: (monitor_speed = 115200)
6.3 upload
6.4 works in putty terminal
update the default monitor speed to 115200 in platformio.ini file:
[env:featheresp32]
platform = espressif32
framework = espidf
board = featheresp32
monitor_speed = 115200
