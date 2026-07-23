![Nissan](https://user-images.githubusercontent.com/37757984/82703105-2913a680-9c28-11ea-8130-ce67221dd568.png)

[◄ Home](//github.com/commaai/openpilot/wiki)

# Install Locations

The Nissan harness needs to be plugged into the ADAS module (NOT the lane keep assist camera). This module can be in a wide range of locations, which is why the Nissan harness ships with a 3 meter USB-C cable.

Below are locations the community has found for their cars. Please note, if your car isn't below you will need to locate the ADAS module. Join others on [discord.comma.ai](//discord.comma.ai) in the #nissan channel to get tips and tricks. [Techinfo](//www.nissan-techinfo.com/) can help.


## Altima 2019-2026
A known location of the ADAS module is behind the glovebox on the right side, otherwise see Nissan Leaf Instrument Cluster.

<img src="https://cdn.discordapp.com/attachments/1424084061051158568/1529509123794669758/IMG_8809.jpg?ex=6a62daa0&is=6a618920&hm=a17194e28039ed5ef703e7bce94e2cb01110d499b06a8330834ea211028e775a" width="500">
<img width="588" height="592" alt="NissanAltimaADAS" src="https://github.com/user-attachments/assets/4f976f5f-a13d-44ca-abc7-b2eb2e316918" />

Altima 2024 (US version)

## Leaf 2018-20

There are two known locations. Check your glovebox first as this is really easy to access compared to the instrument cluster. Below are confirmed locations. Please keep it up to date.

**Glovebox**
* Everything else

**Instrument Cluster**
* 2nd Zero Edition (01/18 - 02/18)
* Tekna (02/18 - 01/19)
* G (00/18 - 00/21)

### Glovebox
![image](https://user-images.githubusercontent.com/37757984/94322928-da18ad80-ff48-11ea-9aaa-b4fde9783a7f.png)

It is just above the glove box location once removed. The picture is taken with the camera pointed up into the cavity - not directly head on. To access the glovebox remove the screws, directly above and below the glovebox. You can then gently pull the glovebox out and access everything needed behind it.

### Instrument Cluster (including Leaf G cars built in Japan)
To access the instrument cluster you can follow this video [youtu.be/gkA1WDu8cq0](//youtu.be/gkA1WDu8cq0). You do NOT need to disconnect the instrument cluster itself as shown in the video. Just put it to the side. The cable is long enough.

The ADAS module is on the right side in the 40kWh Leaf as marked by the arrow. Pay extra attention as the adapters marked with the X also fit the Nissan leaf car harness provided by comma ai.

![image](https://razem.io/blog/20/12/19/openpilotNissanLeafICPart1/assets/leaf_ic_instruction.jpg)

The Leaf may have an extra module behind the instrument cluster. If so, the ADAS module will be in the middle as shown below. This photo, below, is a photo taken close up, with the instrument cluster removed.

![image](https://i.imgur.com/KTjMhBf.jpg)

With the instrument cluster out of your way, you can also remove the screw shown below. Which should then give easy access to the adapter.

![image](https://razem.io/blog/20/12/19/openpilotNissanLeafICPart1/assets/leaf_ic_ads.jpg)

For the Leaf, you may have to remove the screw holding the left module to be able to access the ADAS module.

![image](https://i.imgur.com/rYx9qiT.jpg)

## Rogue 2018-19
[Here is a great guide on how to wire up a 2019 Rouge. From @NM007ACE on discord.](//imgur.com/gallery/dDjJpuf)![image](https://user-images.githubusercontent.com/37757984/94323035-2368fd00-ff49-11ea-8b42-3fc9c40cf2cb.png)

There is no need to disassemble anything. Remove the luggage floor cover, and expose the spare tire. The ADAS can be reach by hand, and the harness wire disconnects with minimal effort. This may require a [USB-C 3.1 Gen 2 extender](//www.amazon.com/gp/product/B07KK9QXPM/) to reach the comma device.

![image](https://user-images.githubusercontent.com/37757984/94323063-3bd91780-ff49-11ea-8637-7a4ca4745b0c.png)

# Make-Specific Terms

For general terms, [go here](//github.com/commaai/openpilot/wiki/General-Terms).

Term | Abbreviation | Definition
--- | --- | ---
ProPILOT | | Nissan's driver assistance system

# openpilot Capabilities

## Lateral Control

Control over the steering wheel.

### Torque

Nissans have great torque, and can take most turns in normal driving situations.

### Minimum Speeds

Nissans control the wheel down to 0mph.

## Longitudinal Control

Control over the gas and brakes.

Longitudinal control is provided by the stock system that came with the car.