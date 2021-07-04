![Subaru](https://user-images.githubusercontent.com/37757984/82103719-fbc77580-96c8-11ea-99d7-6697f1a3ef6f.jpg)

[◄ Home](https://github.com/commaai/openpilot/wiki)

# Make-Specific terms

For general terms, [go here](https://github.com/commaai/openpilot/wiki/General-Terms).

Term | Abbreviation | Definition
--- | --- | ---
EyeSight | ES | Subaru's vision based adaptive cruise / emergency braking / lane keeping system
Global Platform | Global | Subaru's current unified platform, allowing a consistent core between different models. Lowering cost, and improving ease of development. Models using Global Platform include 2017+ Impreza, 2018+ Crosstrek, 2020+ Legacy and 2020+ Outback
Pre-Global Platform | Pre-Global | Refers to models with ES predating Global Platform, for example 2015-2019 Outback, 2015-2019 Legacy, 2017-2019 Forester

# Supported Models
**Subaru is community supported. Enable it with the toggle in Settings->Developer->Enable Community Features.**
## Global
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------|
| Subaru    | Ascent 2019                   | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Crosstrek 2018-19             | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Forester 2019-21              | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Impreza 2017-19               | EyeSight          | Stock            | 0mph               | 0mph         |

# Community Supported Models
## Pre-global
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------|
| Subaru    | Forester 2017-18              | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Legacy 2015-18                | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Levorg 2016                   | EyeSight          | Stock            | 0mph               | 0mph         | 
| Subaru    | Outback 2015-19               | EyeSight          | Stock            | 0mph               | 0mph         |

## Global
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------|
| Subaru    | Ascent 2020                   | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Crosstrek 2020                | EyeSight          | Stock            | 0mph               | 0mph         |
| Subaru    | Impreza 2020-21               | EyeSight          | Stock            | 0mph               | 0mph         |

Community supported models are available in custom fork at https://github.com/martinl/openpilot

# openpilot capabilities

## Lateral control

Control over the steering wheel.

### Torque

Subarus have very good torque, and works well on local and highway roads.

### Minimum speeds

0 mph minimum speed for lateral control

## Longitudinal control

Control over the gas and brakes.

Longitudinal control is provided by the stock system that came with the car.

### Stop and go support

Eyesight ACC stops the car, and on supported models<sup>1</sup> will engage brake hold for up to 2 minutes, after which, the park brake will be engaged. *Resuming ACC is a manual operation at this time. Automatic resume is implemented in community supported [subaru-community](https://github.com/martinl/openpilot/tree/subaru-community) branch.*

<sup>1 - Supported models include those with an electic park brake. If your vehicle has a traditional handbrake, your hold will only last for a couple seconds before the vehicle will begin to coast.</sup>

# Community videos
Subaru harness install
- [2018 Subaru Crosstrek (global)](https://www.youtube.com/watch?v=LD7qiOcPFtU)
- [2018 Subaru Legacy (pre-global, using old hardware/giraffe)](https://www.youtube.com/watch?v=-1Snpp3cQEg)
- [Install image for cars without enough space overhead](https://cdn.discordapp.com/attachments/525718620517564446/827604083841171476/20210402_125047.jpg)

Drives
- [2018 Subaru Crosstrek City Drive Timelapse](https://www.youtube.com/watch?v=1iNOc3cq8cs)
- [2018 Subaru Impreza City Drive Timelapse](https://www.youtube.com/watch?v=LMCTiQE_Ado)

# Work in progress
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below | Comments |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------| ---------|
| Subaru    | Crosstrek 2020 Hybrid         | EyeSight          | Stock            | 0mph               | 0mph         | [car harness pin swap](#harness-pin-swap), ACC disengage on gas press does not work |
| Subaru    | Outback 2020                  | EyeSight          | Stock            | 0mph               | 0mph         | [car harness pin swap](#harness-pin-swap), ACC disengage on gas press does not work |
| Subaru    | WRX 2018                      | EyeSight          | Stock            | 0mph               | 0mph         | Different Steering_Angle scaling factor |

WIP models support is incomplete and untested
- current state https://github.com/martinl/openpilot/tree/subaru-community
- open issues https://github.com/martinl/openpilot/issues

## Harness pin swap

Following models need a pin swap on 26-pin Comma Car Harness connector
 - 2020+ Outback
 - 2020+ Legacy
 - Crosstrek Hybrid

### Pin swap guide

<img width="408" alt="subaru-outback-2020-pin-swap" src="https://user-images.githubusercontent.com/148686/115105836-19046400-9f6a-11eb-9bbd-3d14309861d2.png">

- 4 <> 8, Can0 High with Can1 High
- 6 <> 10, Can0 Low with Can1 Low
- 18 <> 22, Can1 High with Can2 High
- 20 <> 24, Can1 Low with Can2 Low
