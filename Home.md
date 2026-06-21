
# Our Hexapod
<img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/danny_bot_4.jpg" width="33%">
<img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/dillon_bot_2.jpg" width="33%">
<img src="https://github.com/ManufacturedMotion/Hexapod/blob/main/resources/images/Hex2/dillon_bot_3.jpg" width="33%">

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