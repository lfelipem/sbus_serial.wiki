# Tests setup
This project is tested in the following setup:
* Raspberry Pi 4
* Linux Ubuntu 20.04
* ROS Noetic
* Futaba receiver model ???
* Futaba controller model ???

# Eletric Schematic

image


# Instructions

Run package:
`roslaunch sbus_serial sbus_serial.launch`

Echo **/sbus** topic
`rostopic echo /sbus`


# Input / Output 

Input: RC commands

Output: **/sbus**
`#!msg
Header header`
`int16[16] rawChannels`
`int16[16] mappedChannels`
`bool failsafe`
`bool frame_lost`
