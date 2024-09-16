![Subaru](https://user-images.githubusercontent.com/37757984/82103719-fbc77580-96c8-11ea-99d7-6697f1a3ef6f.jpg)

[◄ Home](//github.com/commaai/openpilot/wiki)

# Make-Specific terms

For general terms, [go here](//github.com/commaai/openpilot/wiki/General-Terms).

Term | Abbreviation | Definition
--- | --- | ---
EyeSight | ES | Subaru's vision based adaptive cruise / emergency braking / lane keeping system
Global Platform | Global / gen1 | Subaru's current unified platform, allowing a consistent core between different models. Lowering cost, and improving ease of development. Models using Global Platform include 2017+ Impreza, 2018+ Crosstrek
gen2 | Global gen2 | 2020+ Legacy and 2020+ Outback, Same as global gen1, except moved some messages to bus1, especially ones required for long control. Requires eyesight to be disabled to have long control (POC done).
Pre-Global Platform | Pre-Global | Refers to models with ES predating Global Platform, for example 2015-2019 Outback, 2015-2019 Legacy, 2017-2018 Forester

# Supported Models

## Global
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below | Harness |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------| --------|
| Subaru    | Ascent 2019-21                | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Crosstrek 2018-23             | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | XV 2018-23                    | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Forester 2019-21              | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Impreza 2017-22               | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Legacy 2020-22                | EyeSight          | Stock            | 0mph               | 0mph         |    B    |
| Subaru    | Outback 2020-22               | EyeSight          | Stock            | 0mph               | 0mph         |    B    |

Supported models are available in upstream openpilot https://github.com/commaai/openpilot

Openpilot supported vehicles list https://comma.ai/vehicles#subaru

## Pre-global
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below | Harness |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------| --------|
| Subaru    | Forester 2017-18              | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Legacy 2015-19                | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Levorg 2016-20                | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | Outback 2015-19               | EyeSight          | Stock            | 0mph               | 0mph         |    A    |
| Subaru    | WRX 2016-2018                 | EyeSight          | Stock            | 0mph               | 0mph         |    A    |

Additional community supported models are available in custom forks at https://github.com/martinl/openpilot and 

# Work in progress
| Make      | Model (US Market Reference)   | Supported Package | ACC              | No ACC accel below | No ALC below | Comments |
| ----------| ------------------------------| ------------------| -----------------| -------------------| -------------| ---------|
| Subaru    | Crosstrek 2020 Hybrid         | EyeSight          | Stock            | 0mph               | 0mph         | Subaru B harness, ACC disengage on gas press does not work |
| Subaru    | Forester 2020 Hybrid          | EyeSight          | Stock            | 0mph               | 0mph         | upstream PR open, needs better Cruise_Activated signal |
| Subaru    | Forester 2022                 | EyeSight          | Stock            | 0mph               | 0mph         | Subaru C harness, needs better Cruise_Activated signal |
| Subaru    | Outback 2023                  | EyeSight          | TBD              | TBD                | TBD          | Subaru D harness required |
| Subaru    | Crosstrek 2024                | EyeSight          | TBD              | TBD                | TBD          | Subaru D harness required |
| Subaru    | Solterra 2023                 | Toyota TSS 3.0    | TBD              | TBD                | TBD          | Toyota B harness, CAN FD |

Subaru Solterra / Toyota BZ4x notes

- Required hardware to start the car port: C3 + Red panda or C3X with built-in CAN-FD support and Toyota B harness
- LKAS is using Toyota Camera ECU with [AUTOSAR SecOC](https://www.autosar.org/fileadmin/standards/R20-11/FO/AUTOSAR_PRS_SecOcProtocol.pdf) digital signatures.
- [Buy a vote](https://comma.ai/shop#toyota-security) to indicate your interest for adding support.
- [openpilot discussion thread](https://github.com/commaai/openpilot/discussions/19932) There is some indication that the signing key can be dumped from the ECU on earlier model year Solterras.

WIP models support is incomplete and untested
- current state https://github.com/martinl/openpilot/tree/subaru-community
- open issues https://github.com/martinl/openpilot/issues

# Not supported models
- BRZ - does not have LKAS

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

Eyesight ACC stops the car behind lead car. On models with electric parking brake, ACC will engage hold mode for up to 2 minutes, after which, the parking brake will be engaged. Resuming ACC is a manual operation. For traditional handbrake models, ACC is disengaged after 3 seconds after stopping.

Automatic resume for stop and go is implemented in community supported [subaru-community](//github.com/martinl/openpilot/tree/subaru-community) branch.

# Community videos
Subaru harness install
- [2018 Subaru Crosstrek (global)](//www.youtube.com/watch?v=LD7qiOcPFtU)
- [2018 Subaru Legacy (pre-global, using old hardware/giraffe)](//www.youtube.com/watch?v=-1Snpp3cQEg)
- [Install image for cars without enough space overhead](//cdn.discordapp.com/attachments/525718620517564446/827604083841171476/20210402_125047.jpg)

Drives
- [2018 Subaru Crosstrek City Drive Timelapse](//www.youtube.com/watch?v=1iNOc3cq8cs)
- [2018 Subaru Impreza City Drive Timelapse](//www.youtube.com/watch?v=LMCTiQE_Ado)

## Harness pinouts
- [Subaru A](https://github.com/commaai/neo/blob/master/car_harness/v3/Subaru_A_Harness.sch.pdf)
- [Subaru B](https://github.com/commaai/neo/blob/master/car_harness/v3/Subaru_B_Harness.sch.pdf)
- [Subaru C](https://github.com/commaai/neo/blob/master/car_harness/v3/Subaru_C_Harness.sch.pdf)
- [Subaru D](https://github.com/commaai/neo/blob/master/car_harness/v3/Subaru_D_Harness.sch.pdf)
- [Toyota B](https://github.com/commaai/neo/blob/master/car_harness/v3/Toyota_B_Harness.pdf)

### Subaru A to Subaru B car harness conversion

<img width="408" alt="subaru-outback-2020-pin-swap" src="https://user-images.githubusercontent.com/148686/115105836-19046400-9f6a-11eb-9bbd-3d14309861d2.png">

- 4 <> 8, Can0 High with Can1 High
- 6 <> 10, Can0 Low with Can1 Low
- 18 <> 22, Can1 High with Can2 High
- 20 <> 24, Can1 Low with Can2 Low

# Techinfo details

| Model      | MY    | Market | Service manuals   | Parts catalogs   | EPS part no       | Eyesight part no   | Eyesight connector part no |
| -----------| ------| -------| ------------------| --------| -----------------| ------------------| ------------------ |
| Impreza    | 2011  | Euro5  | G1100GE           |                  |                   |                    |
| Impreza/XV | 2012  | Euro5  | G1120GE           |                  |                   |                           |
| Impreza/XV | 2013  | Euro5  | G1140GE           | P1140XGE P1140WGE P1140SGE |                   |                           |
| Impreza/XV | 2014  | Euro5  | G1175GE           | P1170XGE                 |                   |                           |
| Impreza/XV | 2015  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2016  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2017  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2018  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2019  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2020  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2021  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2022  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2023  | Euro5  |                   |                  |                   |                           |
| Impreza/XV | 2024  | Euro5  |                   |                  |                   |                           |


| Impreza | MY2012  | Euro5  |                            |              |                   |                           |
| Impreza | MY2012  | Euro5  |                            |              |                   |                           |
| Impreza | MY2012  | Euro5  |                            |              |                   |                           |
