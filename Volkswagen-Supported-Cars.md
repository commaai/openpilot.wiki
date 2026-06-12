[◄ Home](//github.com/commaai/openpilot/wiki) / [◄ Volkswagen](//github.com/commaai/openpilot/wiki/Volkswagen) / Volkswagen Supported Cars

# Officially Supported

The complete list of officially supported Volkswagen, Audi, SEAT, and Škoda vehicles is frequently updated, and not repeated here. Consult these pages for a current list:

https://comma.ai/vehicles

https://github.com/commaai/openpilot/blob/master/docs/CARS.md

These vehicles should have a good "out of the box" experience for novice users. Both automatic and manual transmissions are supported. The vehicle must have ACC (radar-based adaptive cruise control) and Lane Assist (camera-based Lane Keeping Assist). openpilot provides full lateral control, and when using a gateway (J533) harness, may optionally provide [experimental longitudinal control](https://blog.comma.ai/090release/).

# Unofficially Supported

For technically proficient users, these vehicles can be made compatible with openpilot. They may not appear in the official supported list because they simply haven't been tested yet, or they may need minor configuration changes to the car, or may have known caveats or limitations that may make them unsuitable for novice users or otherwise not provide a quality openpilot experience.

## MQB

If you have a MQB vehicle that doesn't yet appear on the officially supported list, it's easy to add! Follow [this example](https://github.com/commaai/openpilot/pull/22967), or reach out in #volkswagen-audi-skoda for assistance. Radar-based Adaptive Cruise Control is required; basic (non-adaptive) cruise control is not sufficient.

For vehicles without factory Lane Assist, on most MQBs it can be enabled in the EPS using a diagnostic tool like [Ross-Tech's VCDS](https://www.ross-tech.com/), [OBDeleven](https://obdeleven.com/en/), or with a [script included with openpilot](https://github.com/commaai/openpilot/blob/master/selfdrive/debug/car/vw_mqb_config.py). A writeup with detailed instructions for using the script can be found on [this wiki page](https://github.com/commaai/openpilot/wiki/Installing-openpilot-in-a-MK7-7.5-Golf-%5Bno-LKAS,-with-ACC%5D). A known exception are early [MQB-A0](https://en.wikipedia.org/wiki/Volkswagen_Group_MQB_platform#MQB_A0) vehicles, before about MY2018, that seem to ignore HCA commands even if enabled.

## PQ35/PQ46/NMS

Certain vehicles based on [PQ35/PQ46](https://en.wikipedia.org/wiki/Volkswagen_Group_A_platform#PQ35_(A5)/PQ46_(A6)) or [NMS](https://en.wikipedia.org/wiki/Volkswagen_Passat_(North_America_and_China)) have support code in openpilot, but are disabled by default and don't appear in the list of supported cars, because the factory EPS will force a disengagement after six uninterrupted minutes of steering control.

Various workarounds are available in the community, most notably a [flash update](https://github.com/pd0wm/pq-flasher) for certain PQ EPS which effectively removes the time limit and reduces the minimum steering speed to zero. The flash update is not supported by comma and should be done by advanced users only, at their own risk.

Radar-based adaptive cruise control is required; basic (non-adaptive) cruise control is not sufficient. For vehicles without factory Lane Assist, on third-generation EPS it can be enabled using a diagnostic tool like [Ross-Tech's VCDS](https://www.ross-tech.com/) in Adaptation Blocks.

# Future Support

## MEB
OP has been confirmed working great(more steering torque than OP can use) on many MEB cars. There are third party Harnesses available from [MrOne](https://oneclone.net/product/volkswagen-meb-harness-id-car/) or [Lukas](http://xnor.shop). The gateway harness is recommended for full OP long support without compromising AEB etc. Currently [this fork](https://github.com/infiniteCable2/openpilot/) is recommended until MEB support is upstreamed.

* Audi Q4 e-tron, 2021–present
* Audi Q4 Sportback e-tron
* Audi Q5 e-tron, 2021–present
* Cupra Born, 2021–present
* Škoda Enyaq iV, 2020–present
* Škoda Enyaq Coupé iV, 2021–present
* Volkswagen ID.3, 2019–present
* Volkswagen ID.4, 2020–present
* Volkswagen ID.5, 2021–present
* Volkswagen ID.6, 2021–present
* Volkswagen ID. Buzz, 2022–present
* Volkswagen ID. Buzz Cargo, 2022–present

## MQBevo
Confirmed working great(more steering torque than OP can use) for many, but not all cars. [This](https://xnor.shop/products/vw-mfk3-0-development-harness) or [this](https://xnor.shop/products/vw-c-harness) harness from Lukas is needed. If you are unsure, remove the camera cover and look for the red latch of the C harness on the connector. If you are still not sure, take a picture of the connector going from the camera to the headliner(not to the mirror) and share it in the VW channel on Discord.
Currently [this fork](https://github.com/infiniteCable2/openpilot/) is recommended until MQBevo support is upstreamed.

* Audi A3 Mk4, 2020–present
* SEAT León Mk4, 2020–present
* Škoda Octavia Mk4, 2020–present
* Volkswagen Caddy Mk4, 2020–present
* Volkswagen Golf Mk8, 2019–present
* Volkswagen Talagon, 2021–present
* Volkswagen Tavendor, 2022–present
* Volkswagen Transporter T7, 2022—present
* Cupra Formentor, 2021–present
* Ford Tourneo Connect/Transit Connect Mk3, 2022–present
* Volkswagen Lamando L, 2022–present

## MLB

Some (not all) vehicles based on the [MLB platform](https://en.wikipedia.org/wiki/Volkswagen_Group_MLB_platform) are supportable! However, the car port code isn't upstream yet. The work-in-progress may be tracked in [openpilot PR #27586](https://github.com/commaai/openpilot/pull/27586). We are currently looking for a volunteer who wants to work with us to support MLB on current comma hardware! Contact jyoung8607 on Discord if you have one of these vehicles, with Adaptive Cruise Control:

Supported (If EPS installed) (MLB B):
* Audi A4/S4 (B8) (Typ 8K), 2007–2016 (verified)
* Audi A5/S5 (Typ 8T/8F), 2007–2016 (verified)
* Audi Q5 (Typ 8R), 2008–2017 (verified)
* Porsche Macan (Type 95B), 2013–2024 (verified)

**Note:** All facelift models from the list above should be compatible. Pre-facelift models might not be, as they require an electric power steering rack (EPS) to function. However, EPS can be retrofitted.

Some late pre-facelift models were already equipped with EPS. If your car has Active Lane Assist (the system that actively steers you back into your lane), you can be certain it has EPS and is therefore compatible. If you're unsure, compatibility can be confirmed using diagnostic tools like [VCDS](https://www.ross-tech.com/)

Currently not supported (Flexray) (MLB C/D):
* Audi A6 (C7) (Typ 4G), 2011–2018
* Audi A7 (Typ 4G), 2010–2017
* Audi A8 (D4) (Typ 4H), 2010–2017
* Volkswagen Phideon (Typ 3E), 2016–present

## NSF

The [New Small Family (NSF)](https://en.wikipedia.org/wiki/Volkswagen_Group_New_Small_Family_platform) vehicles use the same fundamental network topology and language as PQ35/PQ46/NMS, and at least some of their EPS seem to support the necessary commands for steering. However, none of them seem to be equipped with ACC from the factory, so there is no known means for true longitudinal control.

Some community members are successfully driving them with lateral-only openpilot control, but due to the poor overall driving experience with basic non-adaptive cruise, they are not eligible for support in upstream mainline openpilot. This could change if reasonable means are found for braking control; acceleration could be handled by comma pedal.

* Volkswagen up!
* SEAT Mii
* Škoda Citigo

# Not Supportable

## MLBevo
All [MLBevo](https://en.wikipedia.org/wiki/Volkswagen_Group_MLB_platform#Modularer_L%C3%A4ngsbaukasten_Evo) vehicles appear to use [FlexRay](https://en.wikipedia.org/wiki/FlexRay) for communication from both the Lane Assist camera and Adaptive Cruise Control radar. FlexRay is a different kind of in-vehicle network technology which is much more technically challenging to intercept and modify than traditional CAN. A [proof-of-concept intercept device](https://blog.comma.ai/hacking-an-audi-performing-a-man-in-the-middle-attack-on-flexray/) has been built, but not brought to market. At this time, there are no known plans for comma to market such a device, or known successful community efforts to do so.

Please note the prior generation MLB (non-evo) vehicles may be supportable (see the MLB section above).

* Audi Q7 (Typ 4M), 2015–present
* Bentley Bentayga (Typ 4V), 2015–present
* Audi A4 (Typ 8W), 2016–present
* Audi A5 (Typ 8W6), 2016–present
* Audi Q5 (Typ 80A), 2017–present
* Audi A7 (Typ 4K8), 2017–present
* Audi A8 (Typ 4N), 2017–present
* Audi A6 (Typ 4K), 2018–present
* Audi Q8 (Typ 4MN), 2018–present
* Volkswagen Touareg (Typ CR), 2018–present
* Audi e-tron (Typ GE), 2018–present
* Lamborghini Urus, 2018–present
* Porsche Cayenne (third generation) (Type 9YA), 2018–present

## Miscellaneous

These vehicles either don't have electric power steering, or we don't have a known control channel, or there is no factory option or ability to retrofit the necessary ACC and steering components. Support could be reexamined if new information comes to light, but at this time there are no plans to investigate further.

* Volkswagen Touareg prior to 2018 (hydraulic power steering, lane departure warning only via steering wheel haptic)
* Volkswagen Phaeton (hydraulic power steering, lane departure warning only via steering wheel haptic)
* Volkswagen Crafter Mk1 prior to 2018 uses hydraulic power steering
* Transporter T6 and older use hydraulic power steering