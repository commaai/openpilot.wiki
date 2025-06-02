![honda acura](https://user-images.githubusercontent.com/37757984/81997732-7f1f9300-9605-11ea-96fc-54474d48889e.jpeg)

[◄ Home](//github.com/commaai/openpilot/wiki)

# Make-Specific Terms

For general terms, [go here](//github.com/commaai/openpilot/wiki/General-Terms).

| Term              | Abbreviation | Definition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|-------------------|--------------|------------|
| Honda Sensing     | Sensing      | What Honda calls their ADAS system which provides things such as adaptive cruise control, lane keeping assist, road departure mitigation, and lane departure warning.
| Acura Watch       | Acura Watch  | What Acura calls their ADAS system which provides things such as adaptive cruise control, lane keeping assist, road departure mitigation, and lane departure warning.|
| Honda Bosch       | Bosch        | Bosch is a company Honda uses to provide their ADAS systems. Experimental mode, when enabled on a branch such as [`devel`](https://github.com/commaai/openpilot/tree/devel) or [`master-ci`](https://github.com/commaai/openpilot/tree/master-ci), does support Bosch cars, but the experience is less-than-perfect (0.9.1). Release versions of openpilot do not support openpilot longitudinal, but can sometimes (depending on model) steer down to a lower mph than Honda Nidec vehicles. |
| Honda Nidec       | Nidec        | Nidec is a company Honda uses to provide their ADAS systems. Nidec cars support openpilot longitudinal and are considered a better option for openpilot. Nidec hardware is being phased out company-wide in favor of the Bosch system.                                                                                                                                                                                                                                                        |
| Rewrite Honda EPS | RWD          | Part of the Honda Diagnostic System (HDS) software is a tool to flash firmware updates (J2534 Rewrite application) and a set of firmware update files. See https://github.com/gregjhogan/rwd-xray/blob/master/README.md              

# openpilot Capabilities

## Lateral Control (Steering)


### Torque
Honda vehicles suffer from a low amount of steering torque that can be applied by openpilot. Hondas with openpilot are best suited to highways and generally straight roads. They can typically make gradual turns at high speeds but may require reduced speed to successfully navigate sharper turns.

### Minimum Speeds
Depending on the vehicle model, openpilot cannot steer the car at speeds below 3mph or 12mph. When traveling below the minimum steering speed, the driver must take control of the steering wheel.

## Longitudinal Control (Gas and Brakes)

### Honda Bosch
With alpha longitudinal mode enabled on a branch like [`devel`](https://github.com/commaai/openpilot/tree/devel) or [`nightly-dev`](https://github.com/commaai/openpilot/tree/nightly-dev), acceleration and braking can be controlled on Bosch ADAS-based vehicles (excluding Bosch C). Using 0.9.8, this experience is rather jerky, and [this fork](https://discord.com/channels/469524606043160576/469532500335656972/1045525064805777478) on the Discord resolves the jerkiness.

Release versions of openpilot don't yet control acceleration on Bosch ADAS-based vehicles. The radar accepts commands and visual information from the factory windshield-mounted camera assembly which then commands the vehicle's acceleration and braking accordingly. Openpilot controls steering.  The factory Bosch radar does not output object data like other makes/models (including Honda Nidec).

### Honda Nidec
Depending on the model, openpilot will not support stop and go (titled "Low-Speed Follow" by Honda). openpilot does not have direct control over forward acceleration like other models, so it instead uses the factory built-in control system by commanding the desired vehicle speed. If improved acceleration or acceleration control is desired, the community-only supported comma pedal interceptor is required (see below. Not sold or built by comma.ai). openpilot, however, does have full braking control on these cars.

# Community Features

## comma pedal

Allows Nidec Hondas without cruise control capable of Low-Speed Follow to gain stop-and-go functionality by using openpilot with a device plugged into the accelerator pedal.

# Community-Supported Models

The #honda-acura channel on [discord](//discord.com/channels/469524606043160576/469532500335656972) maintains a [google sheets](//docs.google.com/spreadsheets/d/1cdgefTGSt72TOC9aMBSMg_TTjz1tKYDLsvGZKj6CR74/htmlview#gid=0)  document with community supported cars.

Comma.ai maintains a [compatibility list](//comma.ai/vehicles) of officially supported cars.


## Honda Clarity

The Clarity has one extra CAN bus at the camera connector. Due to this, it needs custom hardware and a custom fork to run.

Join the #honda-acura channel on [discord](//discord.com/channels/469524606043160576/469532500335656972) with questions.

## Serial Steering

There are some Honda/Acura with Honda Sensing/AcuraWatch Plus that are not currently supported due to using dedicated serial data lines for its steering control messages. These cars can work with openpilot using additional hardware and minor software modifications. A Community Maintained upstream is planned.

The current list of 'serial steering' cars:

* 2016/2017 Accord
* 15-20 Acura MDX (2022+ MDX does not use serial steering and uses the same Bosch harness, but the wiring pinout is completely different)
* 15-20 Acura TLX (2021+ TLX uses the same Bosch harness with the same wiring pinout)

Join the #topic-serial-steering channel on [discord](//discord.com/channels/469524606043160576/788876060157673473) with questions.

## Bosch C

Honda has three Bosch ADAS cables (Bosch A, B, and C).   Bosch C is used on most of the newest Honda model years (see [google sheets](//docs.google.com/spreadsheets/d/1cdgefTGSt72TOC9aMBSMg_TTjz1tKYDLsvGZKj6CR74/htmlview#gid=0)).  Comma did not manufacture Bosch C harnesses until March 2025, so the community has been building harnesses prior to March, and supporting software for these cars through v0.9.9.   Now that Comma is manufacturing the harnesses, the community is looking to upstream Comma official support with a target of v0.10.0.