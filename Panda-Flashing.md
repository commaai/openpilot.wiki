![panda flashing](https://user-images.githubusercontent.com/37757984/82701897-d5a05900-9c25-11ea-84aa-8439bde81975.png)

[◄ Home](https://github.com/commaai/openpilot/wiki)

### SSH into your device

See [SSH](../wiki/SSH) for more information.

### Navigate to the Panda folder

`cd /data/openpilot/panda/board`

### Flash the Panda (car should be off)
On newer code...

```
./recover_h7.sh  # for Red Panda only
./recover.sh     # for all other Pandas
```

On older code...

`pkill -f boardd; cd /data/openpilot/panda/board; make; reboot`

Note: C2's (Comma Two) built-in Panda requires 12V over "OBD-C" (ie. USB-C). 

Doing this a few times may unstick a Panda that isn't flashing properly.

## Advanced methods

### Alternative command

This alternative command can be ran if flashing the Panda via the standard process proves unsuccessful.

`cd /data/openpilot/panda ; pkill -f boardd ; PYTHONPATH=.. python -c "from panda import Panda; Panda().flash()"`

### Checking Panda connectivity

Run the command, `lsusb` and look for a line like the following to see if the Panda shows as a connected usb device:

```Bus 001 Device 005: ID bbaa:ddcc```

If you see that line among the five lines of output; good. Try the above recovery steps, but try harder.

If not, power down your c3 and wait at least 20 minutes for the power to fully drain. The Panda should start on the next boot, perhaps into DFU mode, and connect.

### Try at your desk

In some cases, the problem with your Panda may be due to code that only runs when CAN traffic is present. 

You can disconnect your C2 or C3 from your car and instead plug it into an appropriate alternative 12V power source (15W or more; C3 can also take 5V), so the Panda can start and none of the CAN traffic-related code will run.

(You'll need to ensure the power source is sufficient and being delivered through a USB-A to USB-C adapter. High power USB-C to USB-C *will not work*.)

### Level 9000 recovery (GPIO)

If you accidentally try to run `recover_h7.sh` on your red panda via SSH while it is connected to the C3, you may soft brick your internal Panda. That will result in Camera Malfunction error when you turn on your car with the RP connected. If this did indeed happen, you should also see a "No Panda" in red on OP when your RP is disconnected. 

To fix the internal black Panda, run the following lines one at a time when connected to the device via SSH. You can ignore any output about the device resource being busy.
 
```sh
echo 124 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio124/direction
echo 1 > /sys/class/gpio/gpio124/value
 
echo 134 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio134/direction
echo 1 > /sys/class/gpio/gpio134/value
 
echo 124 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio124/direction
echo 0 > /sys/class/gpio/gpio124/value
```
 
With these done you should see "STM Device in DFU mode" or something similar when you run `lsusb`. If you do you should be able to run the recover.sh script in the panda folder. It may still be held in DFU after the flash, in which case run the following to get it out of DFU.
 
```sh
echo 124 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio124/direction
echo 1 > /sys/class/gpio/gpio124/value
 
echo 134 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio134/direction
echo 0 > /sys/class/gpio/gpio134/value
 
echo 124 > /sys/class/gpio/export
echo "out" > /sys/class/gpio/gpio124/direction
echo 0 > /sys/class/gpio/gpio124/value
```

https://github.com/commaai/panda