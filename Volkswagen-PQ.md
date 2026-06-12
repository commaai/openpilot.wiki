[◄ Home](//github.com/commaai/openpilot/wiki) / [◄ Volkswagen](//github.com/commaai/openpilot/wiki/Volkswagen) / Volkswagen PQ

This wiki is about the Volkswagen PQ platform (excluding PQ12). For MQB vehicles see: [Volkswagen page](//github.com/commaai/openpilot/wiki/Volkswagen)

Openpilot works great on most Volkswagen PQ vehicles. The following models have been successfully tested:
* VW Golf Mk6 
* VW Golf Estate MK6 | Jetta Sportwagen MK6
* VW Passat B6/B7
* VW CC B6/B7 
* Sharan Mk2 7N2 
* Caddy 1.6 TDI 
* NMS Passat 
* Audi A3 8P

## Requirements:

J533 Harness from [Comma Ai](https://comma.ai/shop/car-harness), [Mr. One](https://oneclone.net/product/harness/), or [Konik](https://konik.ai/shop/j533-harness-for-mqb/)

CANBus Gateway (must support e-can):
* 7N0907530AN
* 7N0907530BL

ABS:
* MK60EC1 | H31 for ACC with Follow-to-Stop support (1K0907379|BJ|BL) (Important: **H31 ** MK60EC1 **cannot ** hold at a stop, only Follow to stop.)
* MK60EC1 | H46 for ACC with Follow-to-Stop support, ECD/EPB, RTA, and PLA 3.0 support (1K0907379|CC|BS)
* TRW450 for ACC with Follow-to-Stop support 

Steering Rack (Gen3):
* 1K0909144E (HCA steering down to 50 km/h, no steering 50-0) - SW2501
* 1K0909144M (HCA steering down to 20 km/h, no steering 20-0) - SW3201
* 1K0909144R (HCA steering down to 20 km/h, no steering 20-0) - SW3501
(All can be patched to steer down to 0 km/h)

ACC Radar (for Longitudinal control):
* 7N0907561
* 7E0907561


## Lateral Control:

Heading Control Assist (HCA) which is used by the stock LKAS system is currently used for steering. HCA won't work down to 0 km/h without a patch flashed to the rack. 1K0 Gen 3 steering rack works and is possible to retrofit on vehicles with older Gen1/2 steering racks.

When steering via HCA then after 6 minutes (360 sec) the steering will fail for 3 seconds, this is called a "timebomb." After the 3 second lockout HCA can be resumed again for another 300 seconds. This timeout can be prevented by using [PQ Flasher](https://github.com/tealtwo/pq-flasher).

PQ has access to HCA mode 2 commonly called "HCA7" because it uses status 7 instead of status 5. HCA7 does not have a re-centering force and delivers significantly better torque than HCA5 because of that.

Park Lane Assist (PLA) uses Angle Based Steering instead of torque and provides extremely good rotational force and can do full lock-to-lock steering, but it requires a custom module to be installed. It's the best available lateral control for Volkswagen PQ (and MQB!).

SW2xxx steers down to 50 km/h stock, and SW3xxx steers down to 20 km/h stock, but both can be patched to steer to 0 km/h

If your car is not fitted with factory LKAS, you will need to enable the HCA messaging receiving feature in your steering rack by editing its coding using VCDS or a similar tool like OBDeleven (this may be in adaptation on some cars such as 1K0909144M). If your rack (address 44 in VCDS) supports coding it is at byte 0, bit 4 (set it to 1). In case you need to do it via Adaptation, Select "Lane Assist" in Channel 06 from the dropdown in VCDS and set it to "1" to set it to enabled.

EEPROM of the racks can be accessed over OBD. All 1K0 steering racks can be flashed to different ROM (partial FW updates only though). Any SW2XXX can be flashed to R SW3501. 
Recent Vehicles that use the PQ platform like the B7 Passat and Tiguan come with a 5N1 steering rack manufactured by APA-BS. For openpilot purposes, stay away from those cars/racks! These steering racks throw an error if no J759 LKAS camera is present and HCA is received, and there is no known way to disable the time bomb.

## Longitudinal Control:

### Gas

Acceleration is generally handled by radar on cars with ACC (or ACC retrofitted) and is the best way to control acceleration, although significant progress has been made on VoACC.

### Brakes
Deceleration (braking) is done through the ABS pump which has to support ACC braking capability.
The ABS can support deceleration via ACC if it can be coded for ACC.

A car with stock Follow-to-Stop and Stop-and-Go ACC will be able to brake down till 0 with through the ACC system.

#### Golf/A3 

ACC was not factory fitted, can be retrofitted. [back in my day's retrofit](https://forums.tdiclub.com/index.php?threads/oem-acc-retrofit.529619/page-3#post-5896398)


#### Passat B6/B7
All B6+B7 had EPB by default. On B6 there was ACC but without F2S (follow-to-stop = braking till 0) and B7 had ACC with FtS. It is possible to retrofit B7 ACC to B6) [Kamold's Passat B6 retrofit](https://www.vwwatercooled.com.au/forums/f234/adaptive-cruise-retrofit-118949.html)) - you should not need to touch the brakes (discs+calipers).


## OP Support

There are various openpilot forks tuned for particular PQ platforms, the best currently is [IQ.Pilot](https://github.com/IQLvbs/openpilot)


## Note

When you are driving a PQ vehicle, you cannot use the factory provided software on your comma or other device. Instead of the "stock" branch you need to use a fork.