# Introduction
This project is a fork from [Jenswilly](https://github.com/jenswilly/sbus_serial). It implements a ROS node for parsing SBUS serial data for remote control with little modification from the original one, so it would work for SBUS2 also.
Please refer to JensWilly's [WIKI](https://github.com/jenswilly/sbus_serial/wiki) for complete documentation.


# Tests setup
This project is tested in the following setup:
* Raspberry Pi 4
* Linux Ubuntu 20.04
* ROS Noetic
* Futaba R3006SB receiver
* Futaba T6K controller

# Eletric Schematic


![sbus_futaba_receiver_schematics_Esquemático](https://github.com/lfelipem/sbus_serial/assets/6330360/7f5c0313-c2f4-46bc-9e75-f43d2bc93093)
![sbus_futaba_receiver_schematics_bb](https://github.com/lfelipem/sbus_serial/assets/6330360/e8bfc7d7-cb4e-4d38-9b30-bc3ad7a59b3c)



# Instructions

Run package:
`roslaunch sbus_serial sbus_serial.launch`

Echo **/sbus** topic
`rostopic echo /sbus`


# Input / Output 

Input: RC commands

Output: **/sbus** topic contains messages of type Sbus with the following structure:
`Header header`

`int16[16] rawChannels`

`int16[16] mappedChannels`

`bool failsafe`

`bool frame_lost`
