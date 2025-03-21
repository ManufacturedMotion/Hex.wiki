The following are useful commands to have handy when experimenting with or debugging your hexapod

# Docker Containers
The following are commands used to setup or run a docker container for our environment. They would be run from inside the `mk2/code/non_real_time/container/` directory on your pi

* `./init_dev.sh`
  * initialize the docker container environment
* `./new_dev_shell.sh`
  *  opens a new shell in the container

# Ros2 Packages & Nodes
These commands are expected to be run inside of a development container (see above)

* `ros2 launch control xbox.yml`
  * launches the joy and cmd_vel nodes used for communicating with the pi via xbox controller. This launch requires the xbox controller to be on and connected to the pi via bluetooth before being run.
* `ros2 run teensy_node teensy_node`
  * launches a node responsible for pi <-> teensy serial communication.
* `ros2 run gait teensy_gait`
  * launches a node that allows the hexapod to be remote controlled with the xbox controller. Operation requires that you have also launched xbox.yml.
* `ros2 run hexapod_manager led_controller`
  * launches a node responsible for controlling the led ring on the bottom of the hexapod. Can be used alongside xbox.yml to give color and mode toggling capabilities. 
* `ros2 topic echo <topic>` 
  * listens in to the specified topic. available options are `/from_teensy`, `/to_teensy`
* `ros2 launch hexapod_manager user_controlled.yml`
  * launches the controller, leds, and teensy nodes needed for wireless walking control



