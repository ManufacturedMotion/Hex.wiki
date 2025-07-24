![](https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/generic/banner_full_logo.png)

1. [What is Manufactured Motion?](https://github.com/ManufacturedMotion/Hexapod/wiki/#what-is-manufactured-motion)
2. [What is a Hexapod?](https://github.com/ManufacturedMotion/Hexapod/wiki/#what-is-a-hexapod)
3. [Our Hexapod](https://github.com/ManufacturedMotion/Hexapod/wiki/#our-hexapod)
4. [Project History](https://github.com/ManufacturedMotion/Hexapod/wiki/#project-history)
5. [Our goals](https://github.com/ManufacturedMotion/Hexapod/wiki/#our-goals)

# What is Manufactured Motion?
Manufactured Motion is the combined efforts of three recent college graduates with a passion for robotics! You can find out more about our members in our [About Us wiki page](https://github.com/ManufacturedMotion/Hexapod/wiki/About-Us). Our Hexapod project is our first group project post graduation, and we plan to start many more projects too! These projects, all of which are open source, will be hosted on our [ManufacturedMotion github page](https://github.com/ManufacturedMotion)! 

# What is a Hexapod?
Typically, in robotics, a hexapod refers to a motion control system that has six legs and 3 degrees of freedom both linearly and axially.

# Our Hexapod
<img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/danny_bot_4.jpg" width="33%">
<img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/dillon_bot_2.jpg" width="33%">
<img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/dillon_bot_3.jpg" width="33%">





In May of 2023 we set out to design a Hexapod which would primarily be 3D printed and maintain a relatively low cost to build. This OpenSource Hexapod has been designed to serve as a moving platform for you to tinker with and build on top of! We planned for this hexapod to be controlled with a wireless controller, have multiple options for maneuverability, and [stretch goal] utilize machine learning to track and follow objects. 

So far this project has seen two major design iterations; Hex1 and Hex2. We had an amazing time sharing our Hex2 design at OpenSauce 2025 and we have many new ideas and goals for the next iteration, Hex3, which we are already working on! More details about our Hexapod's previous design iterations can be found below. 

# Project History
## Hex2
<p align="center">
  <img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/cad.PNG" width="700">
</p>
Our second iteration upon the Hexapod design utilizes a Raspberry Pi 5 & Teensy 4.1 for our command and control interface. Hex2 also includes a new PCB which includes some major improvements, such as separate voltage lines for direct servo power, for example. The Hex2 design had a full CAD model overhaul which included optimizations to reduce the number of different parts. This CAD overhaul also focused on creating some modular pieces which can be unscrewed and swapped at a later date, removing the need to re-print large components. This design will be particularly useful for when we eventually mount a lidar camera to our robot -- we are not quite at this point yet and are still looking around for the proper part to incorporate. <br/><br/>

Another great feature of the Hex2 build is that we have swapped to using Ros2 on Ubuntu. By using Ros2 we are able to leverage other open source resources, such as the joy and cmd_vel nodes, while also developing our own! More details on how to launch our nodes from within our repo can be found in the Ros2 Packages and Nodes section of our [Useful Commands wiki](https://github.com/ManufacturedMotion/Hexapod/wiki/Useful-Commands). An example of one of these custom nodes is our teensy gait node, which we use to parse and send movement instructions from the controller to the teensy 4.1!
<table>
  <tr>
    <td style="width: 50%; text-align: center;">
      <img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/pcb_top.PNG" alt="Hex2 PCB Top" style="width: 100%; height: auto;"/>
    </td>
    <td style="width: 50%; text-align: center;">
      <img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/pcb_bottom.PNG" alt="Hex2 PCB Bottom" style="width: 100%; height: auto;"/>
    </td>
  </tr>
</table>

### Hex2 Project Glossary

- [3D Models](https://github.com/ManufacturedMotion/Hexapod/tree/main/Hex2_resources/CAD)
- [Bill of Materials](https://github.com/ManufacturedMotion/Hexapod/tree/main/Hex2_resources/BOM)
- [Teensy Code](https://github.com/ManufacturedMotion/Hex2/tree/main/real_time)
- [Raspberry Pi Zero Code](https://github.com/ManufacturedMotion/Hex2/tree/main/non_real_time)
- [Electronics](https://github.com/ManufacturedMotion/Hexapod/tree/main/Hex2_resources/electronics)


## Hex1
<p align="center">
  <img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex1/cad.PNG" width="700">
</p>

This version of the Hexapod was completed in the summer of 2024. This iteration's final cost came in under the $500 budget, utilizing a Raspberry Pi Zero W & Teensy 4.1 for the main command and control interface. While this hexapod was a great proof of concept (it is controllable via a generic bluetooth controller, has one default gait, etc.) we quickly realized that this version would be a bottleneck for our ambitions -- both in hardware and software limitations. That's why we decided to end the Mark 1 journey once it is fully walking, and pivot into creating a much feature-full Hex2.

The files for the Hex1 are available, but may be incomplete due to the project pivot. We would encourage anyone wanting to build their own hexapod to use our Hex2 resources, as we are tracking quite a few limitations in the Hex1 design. All aspects of the Hexapod are being improved for Hex2, including every 3D printed part and the electronics to be more feature rich.

<table>
  <tr>
    <td style="width: 50%; text-align: center;">
      <img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex1/pcb_top.PNG" alt="Hex1 PCB Top" style="width: 100%; height: auto;"/>
    </td>
    <td style="width: 50%; text-align: center;">
      <img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex1/pcb_bottom.PNG" alt="Hex1 PCB Bottom" style="width: 100%; height: auto;"/>
    </td>
  </tr>
</table>

### Hex1 Project Glossary

- [3D Models](https://github.com/ManufacturedMotion/Hexapod/tree/main/Hex1_resources/CAD)
- [Bill of Materials](https://github.com/ManufacturedMotion/Hexapod/tree/main/Hex1_resources/BOM)
- [Teensy Code](https://github.com/ManufacturedMotion/Hex1/tree/main/real_time)
- [Raspberry Pi Zero Code](https://github.com/ManufacturedMotion/Hex1/tree/main/non_real_time)
- [Electronics](https://github.com/ManufacturedMotion/Hexapod/tree/main/Hex1_resources/electronics)

### License

[License](./LICENSE)

***
