---
# Tesla
If you want more information, join the #tesla channel on [discord!](https://discord.comma.ai)
---
## Officially Supported — Tesla Model 3 / Model Y (HW3 & HW4)
Tesla Model 3 (2019–2025) and Model Y (2020–2025) with HW3 or HW4 are officially supported in **openpilot 0.9.9+**. Stock upstream openpilot works out of the box no fork needed.
### Setup Guide
Setup guide (c/o Loetkolben!): [click here](https://github.com/user-attachments/files/19727487/Tesla_Model_3-Y_Installation_Guide.pdf)
### HW3
Harnesses are available from [comma](https://comma.ai/shop/car-harness) (Tesla A connector) or [Loetkolben's store](https://loetkolben.org).
### HW4
Harnesses are available from [comma](https://comma.ai/shop/car-harness) (Tesla B connector) or [Loetkolben's store](https://loetkolben.org/).
### Which HW do I have?
Some 2023 model years have HW4. To check, look for **Autopilot computer** under **Software → Additional Vehicle Information** on your Tesla's touchscreen.

### Vehicle CAN Bus Addon (HW3/HW4)
The standard comma harness only connects to the Party CAN bus. An optional [Vehicle CAN Addon Cable](https://xnor.shop/products/model-3-y-hw3-hw4-vehicle-can-addon-cable) taps into the Vehicle CAN bus via the A-pillar diagnostic connector (X179). This enables:
- **Full MADS support** (Sunnypilot) — keep steering active when pressing the brake
- **Custom feature development** — access to infotainment/body bus
LHD only. See the [xnor wiki](https://wiki.xnor.shop/docs/tesla/hw3-hw4/vehicle-can-bus-addon/) for full installation details.
---
## Community-Maintained — Tesla Model S / X (All Generations)
Tesla Model S/X support is **community-maintained** and is **not part of upstream openpilot**. These models are supported by the [xnor fork](https://github.com/xnor-tech/openpilot/tree/xnor) maintained by [Loetkolben](https://loetkolben.org/).
The older Tinkla/Unity support (previously at [BogGyver/openpilot](https://github.com/BogGyver/openpilot), [Tinkla Discord](https://discord.gg/2TSaaFjjuN)) is considered **unmaintained since 2023**.
### Which fork and device do I need?
| Model | HW | Harness/Fork | Device | Notes |
|---|---|---|---|---|
| Model S (preAP, no AP) | — | [tesla-unity fork](https://github.com/xnor-tech/openpilot/tree/tesla-unity) | comma 3X (NOT comma four) | [OBD-C Adapter](https://xnor.shop/products/model-s-preap-kit), requires one-time EPAS patch, vision-based ACC 18+ MPH |
| Model S (AP1/HW1) | HW1 | [xnor fork](https://github.com/xnor-tech/openpilot/tree/xnor) | comma four or comma 3X | [AP1 harness](https://xnor.shop/products/model-s-ap1-development-harness-harnessbox) — installs at rearview mirror camera housing |
| Model X (AP1/HW1) | HW1 | [xnor fork](https://github.com/xnor-tech/openpilot/tree/xnor) | comma four or comma 3X | [HW1 kit](https://xnor.shop/products/model-x-hw1-kit) — installs behind glovebox, requires glovebox removal |
| Model S/X (AP2/HW2) | HW2 | [xnor fork](https://github.com/xnor-tech/openpilot/tree/xnor) | comma four or comma 3X | [Dual CAN interceptor box](https://xnor.shop/products/model-s-hw2-kit) — both ports must connect to comma device |
| Model S Raven | HW3 | [xnor fork](https://github.com/xnor-tech/openpilot/tree/xnor) | comma four or comma 3X | [Dual CAN interceptor box](https://xnor.shop) — Chassis CAN + Powertrain CAN needed (differs from Model 3/Y) |

### Other Community Forks
The following forks are based on the Tesla community work above (in no particular order):
- [SunnyPilot with AP1/HW1 support](https://github.com/P6g9YHK6/SunnyPilot-TeslaHW1/)
---
## Resources
- [xnor wiki](https://wiki.xnor.shop/) — full hardware, software, and technical documentation
- [xnor-tech/openpilot](https://github.com/xnor-tech/openpilot/tree/xnor) — community fork source
- [xnor community Discord](https://discord.xnor.shop/)
- [Loetkolben store](https://loetkolben.org/)