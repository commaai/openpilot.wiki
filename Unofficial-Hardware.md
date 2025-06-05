![Unofficial Hardware](https://user-images.githubusercontent.com/37757984/83460050-63e0c000-a41a-11ea-8041-ffe0fe9a6077.png)

[◄ Home](//github.com/commaai/openpilot/wiki)

Community developed hardware based on EON style form factor. For webcam and pc based development click [here](../wiki/Webcam/).

Typically used for customizing an EON case or creating an EON device from scratch

# Cases

* Unibody LePro3 @CloudJ
  * https://www.thingiverse.com/thing:4069425
* FrEON @ch4se
  * https://github.com/ch4se/OpenFrEON

# Mounts
* variety of mounts from @Tunder
  * https://github.com/Tundergit/openpilot-mounts
* Magnectic Mount @CloudJ
  * https://www.thingiverse.com/thing:3497526
  * https://docs.google.com/spreadsheets/d/1UxvMszwfw6LFYjCilk6hNuoX6cheE6PvcsdKKO9ggU8/edit#gid=0
* comma2 style mount, magnet mount for EON case @Daehyuk
  * https://github.com/daehahn/comma1.5
  * https://github.com/daehahn/comma1.6

# Fan Replacement

* Noctua - Quiet
  * https://www.amazon.com/gp/product/B00NEMGCIA

# Large Format Fans

* CloudJ 60mm Fan Mount
  * https://www.thingiverse.com/thing:3570209

# Car AV Vent Redirectors

* Ramp @ch4se
  * https://www.thingiverse.com/thing:3014002

# IR Filter-less Front Camera

*LeEco LePro 3
  * https://www.alibaba.com/product-detail/micro-ai-8MP-HD-high-definition_1600459313232.html

# Replacement Batteries

OnePlus 3T
* https://www.ifixit.com/Store/Android/OnePlus-3-Replacement-Battery/IF330-017?o=2

LeEco LePro 3
* https://www.amazon.com/SOBOUR-Battery-Replacement-LeTV-Number/dp/B0C6GNMHLS/

# Batteryless
The Lithium batteries in Eons cannot handle the heat of being left in an un-cooled windshield. They can expand and even explode if left in the summer heat. They also, of course, wear out.
## Problems:
1. The EON needs to know it has a battery to even try to boot.\
  The internal software of the phone needs to see that a battery exists. In the case of a OnePlus3T, it just needs to see a voltage between 4.35 and 2.9V from the battery wire.
1. The Eon requires large spikes of power that most USB chargers (including the white/grey panda) can't provide.\
  Power is made up of Current (Amps) and Voltage. We measure power in watts usually. Watts are calculated by multiplying the current times the voltage.\
  In the case of USB, the voltage is 5 Volts. The default USB specification sets the default current to only 500ma (500 miliamps, or 1/2 of an amp.)That is not nearly enough to run an Eon. Measurements show that the eon requires a pretty constant power of over 3 Watts, and it occasionally spikes to over 10 watts. So basic usb chargers that only output 2.5W won't be able to power the Eon. Even more advanced chargers that can output more current (amps) require the device to send them a special signal to ensure it's okay to use so much.\
  On top of that constant 3 Watts, the Eon occasionally requires large spikes of power that can't be provided by most all chargers (including the white/grey panda.) The lithium batteries in cell phones solve this because they can provide a large amount of current for small periods of time. So any time there is a big spike that USB can't handle, it's easily provided by the battery.\
When the Eon doesn't get the amount of current it needs, it simply reboots.

## Solutions:
The community has come up with two ways to deal with these issues.
1. Use a DC-to-DC converter (a.k.a. a "buck converter") to take the 5V USB provides and convert it to 4.3V at the battery terminal to fool the phone into thinking it has a battery. This solves the booting issue, but can still have problems with the power spikes, since most dc-dc converters can't handle the additional current.
1. Supercapacitors. They can store and release huge amounts of current even quicker than a battery, but they have much smaller total storage. So you can connect supercapacitors to the battery leads, and as long as you get enough current from the USB to run the EON, the supercapacitors will have enough extra charge to handle the spikes. Conveniently, the OnePlus3T automatically charges the supercapacitors as if they were just batteries. They also provide a voltage that tells the Eon that it has a battery, so it allows it to boot.

Supercapacitors and DC-to-DC converters can also handle the extreme heat of a car dashboard.


## Replace battery with DC-to-DC converter

### Buck Converter Installation

_**Make sure to wrap the DC-to-DC converter in electric tape to prevent shorting**_

* Step one: Carefully remove the battery.
* Step two: Solder connections to the DC-to-DC converter.
* Step three: Solder 5V connection to the USB flex cable by stripping the middle section of the USB flex cable.
* Step four: Solder "battery" connection to battery PCB or logic board.
* Step five: Solder ground connection to the gold connector on USB flex cable or use logic board ground.

[OnePlus3TNoBatteryWiring](https://user-images.githubusercontent.com/3239886/86073059-45cda600-ba40-11ea-906b-593ece92bd39.jpg)

## Replace battery with Supercapacitors

### **This method is for the OnePlus 3T EON**
Note: Supercapacitors require charging. But unlike with batteries, they will try to pull as much current as possible from the charging source. The more charged they are, the less current they will try to draw. This means that completely uncharged supercapacitors will look like a short-circuit to any monitoring electronics. However, once they're partially full, they'll be kinder to the charger. The OnePlus 3T seems to handle this situation well without modification.

1. Purchase 2 supercapacitors at least 6 Farad and 2.7V. Here's a [link](//www.amazon.com/gp/product/B082B2NZLL/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1) I used.
    1. Part number: HV0830-2R7605-R
    1. You want a low ESR Value (Max initial of 0.040ohms in this setup). Thus, the small flat low farad (less than 1F) supercaps will not work!
1. Carefully remove the battery [(iFixit how-to link)](//www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi0_bfVsajqAhXSqp4KHRp_DRYQFjATegQIBBAB&url=https%3A%2F%2Fwww.ifixit.com%2FGuide%2FOnePlus%2B3%2BBattery%2BReplacement%2F119676&usg=AOvVaw0USUqLRFEuYnONLSLj3VzY)
1. Remove the tiny circuit board from the old battery (shown below). Cut the big metal from the batteries so the board comes out like below. *Take note of which direction the connector for the battery plugs into the phone's socket*, since its possible to insert upside-down. **DON'T PUT IT IN UPSIDE DOWN LATER!**
1. Cut that circuit board at the point shown in the picture.(Can just use wire-cutters)
1. Peel the blue stuff off of the [B- SDA SCL B+] section.
1. Connect 2 of the supercapacitors in series by twisting one's (+) lead and the other's (-) lead. Solder them together if you want to and **be sure to insulate them** (wrap electrical tape, captan tape or heat-shrink.)
1. Connect the free (+) in your capacitor array to the (+) on your battery board, and the (-) in your capacitor array to the (-) on your battery board. Depending on how you physically mount all of this, you may need to use wires to connect the capacitors to the board.
1. **INSULATE all bare wires and connections**. That includes the leads to the capacitors. They can't touch any other metal.
1. Test if it all works.
    1. Plug your battery board back into it's socket [**DON'T PLUG IN UPSIDE-DOWN!**]
    1. Then plug your USB in and see if it boots.
    1. It may take a few times to boot fully while it tries to charge the capacitors. It may also show the "batteries too low" screen.  But it should eventually (and from now on) boot just fine.
1. Mount capacitors and alter case as needed to close up the phone
1. Somehow arrange inside your case or alter your case so the capacitors fit and are mounted well.

[BatteryBoard](https://user-images.githubusercontent.com/3239886/86186825-4d9c5180-baf7-11ea-9f64-7b79b6039a53.jpg)


### **This method is for the LeEco LePro 3 EON**
Note: Supercapacitors require charging. But unlike with batteries, they will try to pull as much current as possible from the charging source. The more charged they are, the less current they will try to draw. This means that completely uncharged supercapacitors will look like a short-circuit to any monitoring electronics. However, once they're partially full, they'll be kinder to the charger.

Caps Needed - 2x Maxwell PC10 

1. Follow the [YouTube Video](https://www.youtube.com/watch?v=Au_gIYhe4k8) to heat up and separate the screen from the body. I highly recommend taking your time and following the steps to prevent LCD damage. Be extremely careful with the ribbon cable for the LCD as well.
2. Remove the screen LCD and the mid-frame, keeping all the screws together. The only screws that I found were different were two black screws in the charging port side of the phone.
3. Disconnect the LCD and then remove the mid frame after removing all the screws, to reveal the battery. Then disconnect the battery ribbon cable from the main board.
4. If your battery is not swollen too much, you may be able to reach the tab to remove the double sided tape on the back of the battery. The YouTube video shows both of the two adhesive tabs being quite useful for removing the battery. In my case, the swelling was quite bad, so I took my device to a more “spark/fire safe” spot(outside, on concrete), and used the plastic prying tools, and worked my way around the battery’s edges. Eventually I was able to fully separate the battery from the device.
5. Near the top of the battery is a slim and long board, that can be revealed by carefully peeling away the black plastic. Once fully uncovered, use a clipper to cut the two tabs between the battery and this board.
6. Properly dispose of the remaining portion of the battery.
7.  Solder wires and use heat shrink tubes to connect the capacitors as show in this image:
![](https://cdn.discordapp.com/attachments/534139378772082749/901697700238618674/IMG_5721.jpg?ex=6841ce2c&is=68407cac&hm=056372eeb81cb7c54c16a988e03500277fe9b53debbad051465489cabb19506d&)
8. Connect the remaining two wires to the battery board we saved. Ensure to look at the board for B- or B+, and solder the associated cord from the capacitors(note the + on the left of the capacitors). This is what mine looked like completed:
![](https://cdn.discordapp.com/attachments/534139378772082749/901697805968613436/IMG_5722.jpg?ex=6841ce45&is=68407cc5&hm=0de179325e23beab2be1d24f7f37cc245ece83ec796bab24d88e9b6262745e6b&)
9. Reconnect the battery ribbon cable to the main board and fit the capacitors and wiring inside the frame like so:
![](https://cdn.discordapp.com/attachments/534139378772082749/901697928199036938/IMG_5723.jpg?ex=6841ce62&is=68407ce2&hm=93c15554916d799e4f92cfb1a5cd16e300048941c7c05410762e712f0b5b0d1b&)
10. To prevent shorts, cover the battery board with klapton or electrical tape. Possibly also apply some to the capacitors to affix in place:
![](https://cdn.discordapp.com/attachments/534139378772082749/901698025704013854/IMG_5725.jpg?ex=6841ce7a&is=68407cfa&hm=3478402abbebc8ca4dcdd48d631da5a25e9d45ff4ac8e813388590544c18b4c8&)
11. Replace the mid-frame, and replace a few screws on different sides to hold the mid frame in place temporarily. Connect the LCD ribbon cable, and connect the device to power for a few minutes. Ensure the LED at the top of the phone illuminates when power is applied, and give it a few minutes to finish charging up the super capacitors. Mine charged for about 2 minutes, and boot looped twice before fully coming up. 
12. If the previous step worked well, disconnect power and replace all the screws removed in the mid-frame(excluding any damaged/ irreplaceable from drilling them out)
13. Place the LCD back in its place and use slight pressure to re-use the previous adhesive. Alternatively you can use 2mm 3M double sided tape. I found the EON case held the LCD in place well enough that I did not need the 2mm 3M double sided tape.
---

# Software

## How to install NEOS OS

### Pre-requisites

You will need `platform-tools`, `eon-neos repo` and `python3` to unlock your bootloader and flash the OS.

- platform-tools
	- Windows: <https://dl.google.com/android/repository/platform-tools-latest-windows.zip> and extract.
	- Linux: `sudo apt-get install android-sdk-tools-platform -y` or your distro equivalent.
- python3
  - Older Version of Windows: <https://www.python.org/ftp/python/3.8.2/python-3.8.2.exe>
  - If you're running Windows 10 May 2019 (version 1903) of newer, type `python3` in Command Prompt and it will redirect you to Python installation page within Microsoft Store.
  - Linux: `sudo apt install python3` or distro equivalent.
- eon-neos: <https://github.com/commaai/eon-neos/archive/master.zip> and extract it.

### Preparation

#### Oneplus 3T
##### Modifying update.json
openpilot 0.8.3 dropped the support for EON (OnePlus 3T), therefore openpilot **0.8.2** is the last supported version for OnePlus 3T. Installing the latest version of NEOS as-is will result in bootlooping into bootloader. If you're planning to use EON (OnePlus 3T), modifying the `update.json` file to fetch the older OTA file is **required**.

Open `eon-neos-master` folder and find `update.json` file. Replace the contents with following:

    {
      "ota_url": "https://commadist.azureedge.net/neosupdate/ota-signed-827a2324b19e5ff45ec3553b8f73afa3ac8b9fafa3415df6e93926733deaa07c.zip",
      "ota_hash": "827a2324b19e5ff45ec3553b8f73afa3ac8b9fafa3415df6e93926733deaa07c",
      "recovery_url": "https://commadist.azureedge.net/neosupdate/recovery-db31ffe79dfd60be966fba6d1525a5081a920062b883644dc8f5734bcc6806bb.img",
      "recovery_len": 15926572,
      "recovery_hash": "db31ffe79dfd60be966fba6d1525a5081a920062b883644dc8f5734bcc6806bb"
    }

##### Rollback to OxygenOS 5.0.8
If your Oneplus 3T is running OxygenOS 9.0.x (which at this point it likely is), you will have to rollback to OxygenOS 5.0.8 or earlier to avoid issues. You can do this by:

- Using MSM Tool on windows
  1. Turn your device off. If it's unresponsive, hold the power button for 40 seconds.
  2. Once it's off, hold Volume Up while plugging the phone to computer.
  3. If Device Manager recognizes the device as `QDLoader` or `Qualcomm 9008`, It means you're running a recent version of Windows and installed the necessary drivers automatically.
  4.  If `Unknown devices` or `QHUSB_BULK`, you need to install drivers with [this guide](//forum.xda-developers.com/oneplus-3t/how-to/unbrick-unbrick-tutorial-oneplus-3t-t3515306). (Step 1-1, 5, 6)
  6. Download [OxygenOS 5.0.8 Unbrick Image](//www.androidfilehost.com/?fid=11410963190603910547) and extract.
  7. Launch MSMTool executable in extracted folder and press start.
  8. Once it finishes (goes green), it should restart. Otherwise, disconnect and boot into system.

- Flashing package with older firmware via TWRP.
	- XDA user hellcat50 has compiled a list of OnePlus 3/3T modem firmware images [here](//forum.xda-developers.com/t/op3-3t-flashable-firmware-modem-zips.3816066/).
	- Dropbox: https://www.dropbox.com/sh/5hewkxyl1nm767h/AAD5dPL64kPB5jmGp6Id6CHQa?dl=0
	- MEGA: https://mega.nz/folder/GvwRRAQb#TI94QsrN6nwDuWH6fKQAAw/folder/LuYDVSKL
	- Download **OnePlus 3T 5.0.8 image** and flash it from the recovery (TWRP or other custom recovery is needed in advance)

### Unlocking bootloader

Unlocking allows you to flash custom firmware. Necessary for NEOS. You can lock bootloader after installing NEOS to save your precious bootloader warning seconds.

#### Oneplus 3T

  1. Enter settings app.
  2. Press 'About phone'.
  3. Tap 'Build Number' like a mad lad till you see results.
  4. Go back, click 'Developer Options'.
  5. Enable 'OEM unlocking' and 'Advanced Reboots'.
  6. Hold power button. Press restart then bootloader.
  7. Plug your phone in and use fastboot.
   - On windows, go to folder you extracted and open CMD. use 'fastboot.exe'
    - On linux, fastboot is avaliable in terminal.
  8. Check if phone is properly connected by typing 'fastboot devices'. It should appear and show connection as 'fastboot'.
  9. (Warning: will clear data.) Type 'fastboot oem unlock' and say yes to prompts. Your phone will clear data and reboot.

#### Le Eco LePro 3

- Flashing Guide [here](https://eyezenheim.medium.com/how-to-install-openpilot-on-a-leeco-phone-by-noob-4e068fa0fe34)

- LeEco not connected to the internet fix [here](https://github.com/jyoung8607/neos-manual-install)

### Installation

Windows:
  1. Open powershell in the `eon-neos-master` directory.
  3. Run `python download.py`.
  4. Put your Eon into fastboot mode by turning off your Eon, then holding **volume down + power** (comma two, EON Gold, LePro 3), or **volume up + power** (EON, OnePlus 3T).
  5. Run `flash.ps1` (right click, run with powershell).

Linux/OS X:
  1. Open a terminal.
  2. Run `./download.py`
  3. Put your Eon into fastboot mode by turning off your Eon, then holding volume down + power (comma two, eon gold), or volume up + power (eon).
  4. Run `./flash.sh`
  5. Alternatively, if you

Success! With NEOS OS installed, you are ready to install openpilot.

## Other / Old guides

* Image Flashing
  * https://medium.com/@kirk_40929/getting-comma-openpilot-running-on-a-used-phone-c72d609cb4d3
  * https://drive.google.com/file/d/1HCqYRi2cavgelM00v4bv-S8CnI0neyaI/view

Flashing Steps and Troubleshooting


Flashing Notes from @Erich
> Images that'll work with 0.6...
> system.simg https://drive.google.com/file/d/1ySz1zLiy9bP6c8lDRgCo7k2kcCReGF__/view?usp=drivesdk
> boot.img https://drive.google.com/file/d/1c1ovbvBP8TqOEiNbh-KAPyI5hxlW1_a1/view?usp=drivesdk
> recovery.img https://drive.google.com/open?id=1mbXjhU2qlfz0jCNdDxHFnFj1YM5CeAQn
> logo.bin https://drive.google.com/file/d/1UEFVnuMp3wlfN9P9pdys33-sNlVfDkLj/view?usp=sharing

Flashing Notes from @Ari
> Just for everyone stuck, I took my working eon and flashed the latest Android 9 then flashed neos and got mac 02:00:00
> Then I flashed this unbrick image
> https://androidfilehost.com/?fid=11410963190603910547
> Booted into android 8, enabled oem unlock and unlocked the bootloader again. After it finished booting into android, > I went back to the bootloader and flashed the system and boot images extracted from this OTA zip
> https://commadist.azureedge.net/neosupdate/ota-signed-c992abb59cbaf6588f51055db52db619061107851773fc8480acb8bb5d77a28f.zip
> Then I ran fastboot format userdata (because neos doesn't support encrypted data partition from Oxygen OS) and then I rebooted into neos and wifi was working again

# Hardware Modifications/Additions

* [Smart DSU/SDSU](//github.com/commaai/openpilot/wiki/Smart-DSU)
* [Zorro Steering Sensor](//github.com/commaai/openpilot/wiki/Zorro-Steering-Sensor)

