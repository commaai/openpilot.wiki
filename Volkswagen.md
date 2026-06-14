![VW](https://user-images.githubusercontent.com/37757984/82105487-5ca67c00-96d0-11ea-80ef-ba6bbff61d2a.jpg)

[◄ Home](//github.com/commaai/openpilot/wiki)

# Frequently Asked Questions

### Is my vehicle (or this vehicle I'm planning to purchase) supported by openpilot?

See the [Volkswagen supported Cars](//github.com/commaai/openpilot/wiki/Volkswagen-Supported-Cars) page for more info on currently supported Volkswagen family vehicles, vehicles we hope and plan to support in the future, and vehicles we have reason to believe can't be supported.

### What if my vehicle doesn't have Lane Assist?
On many vehicles, you can still use openpilot with a [gateway J533 harness](https://comma.ai/shop/car-harness) after making a config change with a diagnostic tool. See the [Volkswagen supported Cars](//github.com/commaai/openpilot/wiki/Volkswagen-Supported-Cars) page for more info on which cars this applies to.

### What if my vehicle doesn't have Adaptive Cruise Control?

At this time, cars without radar-based Adaptive Cruise Control aren't officially supported. Please note you might have a radar for FCW/AEB only that doesn't have Adaptive Cruise Control activated.

# Integration into VAG MQB vehicles
Most VAG cars use the [J533 Harness](https://github.com/commaai/openpilot/wiki/VW-J533-(Gateway)-Cable) which connects at the gateway in the drivers footwell. This is mandatory for cars without LKAS.
There are a few MQB-A0 cars which don't have a gateway and have to use the [camera harness](https://comma.ai/shop/car-harness). This will take up your OBD2 port as well.

For installation of the J533 harness, follow the instructions on the [J533](https://github.com/commaai/openpilot/wiki/VW-J533-(Gateway)-Cable) page.



### If your car only has Adaptive Cruise Control (ACC)
You must recode the steering rack and instrument cluster to make the car believe it has LKAS using either a built in OP script or VCDS/Carista/OBDEleven/VCP/VCTool (this allows lateral control via CAN messages to the steering rack). Modify control module 17 (instruments) and module 44 (steering assist). See this [video](//www.youtube.com/watch?v=XSzJU31zXuE) for instructions (VCDS). Module 17 coding is optional.

[step by step guide for installing openpilot in a MK7 Golf](//github.com/commaai/openpilot/wiki/Installing-openpilot-in-a-2016-golf-%5Bno-LKAS,-with-ACC%5D)

### If your car has neither ACC nor LKAS

You could retrofit ACC ([example guide](//mqb.pl/en/adaptive-cruise-control-retrofit-acc-on-mqb/)) and then continue as if your car only has ACC.

# openpilot Capabilities

## Lateral Control
Control over the steering wheel is provided by openpilot. All VAG MQB vehicles tested to-date support steering down to 0mph.

### Torque
Available steering torque is adequate for most highway driving conditions. All MQB models support the exact same amount of commanded torque, but the different steering rack and suspension geometry between models can result in different effective performance.

[Torque Demonstration video](//www.youtube.com/watch?v=8TZAY3am8E4)
### Minimum Speeds
The minimum Adaptive Cruise Control setpoint is 20mph/30kph, cars with automatic gearboxes will steer down to 0mph & cars with manual gearboxes will steer down to ~10mph.

## Longitudinal Control
Longitudinal control remains with stock Adaptive Cruise Control, although OP takes control of the engagement process for additional safety and feature needs. The exact behavior depends on whether the vehicle has "ACC High" or "ACC Low" from the factory.

[Stop & Go Demonstration video](//www.youtube.com/watch?v=Il5zqZj2-58)

### Stock ACC High:
These vehicles support follow-to-stop and automatic resume if the stop is less than three seconds, from the factory. OP can improve on that by resuming on behalf of the driver after longer delays by emulating repeated RES presses at standstill. "ACC high" requires an electronic parking brake, and does make use of it under certain conditions. If the vehicle in question has an EPB, chances are good it supports "ACC high".

### Stock ACC Low:
These vehicles generally support follow-to-stop (XXX review this: maybe near-stop only) but will require the driver to take over and hold the brake after a very short delay. Resume from stop is moot as "ACC low" vehicles will not hold themselves at a stop. Any vehicles with a manual parking brake, either foot or hand-operated, will fall into this category.

*THERE ARE VARIATIONS TO BOTH VARIATIONS, This is only a basic overview.

# PQ platform (2005-2014)

See [Volkswagen PQ](//github.com/commaai/openpilot/wiki/Volkswagen-PQ) page.

# Make-Specific Terms

For general terms, [go here](//github.com/commaai/openpilot/wiki/General-Terms).

Term | Abbreviation | Definition
--- | --- | ---
Modularer Querbaukasten / Modular Transverse Matrix | MQB | 2014-2021 Strategy for shared modular design between VAG group makes and models. MQB cars with ACC work with openpilot.
Electronic Parking Brake | EPB |  A handbrake system powered by electric motors. [Wiki](//en.wikipedia.org/wiki/Electronic_parking_brake)
Component Protection | CP | Component Protection is required on some newer parts to unlock them in working in that vehicle.
Adaptive cruise control | ACC| Control of the speed of the car; usually through use of radar in factory systems
Longitudinal| long | basically ACC but usually in the OP context
Lateral | lat| Control of the steering wheel
Lane keep assist| LKAS | Same as lat but usually in the context of the factory system
jyoung8607 | jyoung | First to make OP work in VW
Edgy | Edgy | First to make OP long work in VW PQ (2005-2014)

# Useful links

* [Adaptive Cruise Control retrofit – ACC on MQB](//mqb.pl/en/adaptive-cruise-control-retrofit-acc-on-mqb/)
* [Tutorial – Retrofiting Lane Assist | Sign Assist | Light Assist – 5Q0980653](//mqb.pl/en/tutorial-retrofiting-lane-assist-sign-assist-light-assist-5q0980653/)
* Vehicles on the PQ platform (2005-2014) should check out the [Volkswagen PQ](//github.com/commaai/openpilot/wiki/Volkswagen-PQ) page.

