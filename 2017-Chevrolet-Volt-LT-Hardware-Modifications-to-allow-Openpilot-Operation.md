Several people have successfully enabled Openpilot operation on 2017 LT Volts without stock Premier features. This section will cover the hardware modifications required to enable Openpilot. [Remember, firmware modifications are also required.](https://github.com/commaai/openpilot/wiki/2017-Chevrolet-Volt-LT-Firmware-Modifications-to-allow-Openpilot-Operation)

# **Radar Module Installation**

### **Parts Required**
* Radar: 13395934
* Connector: GM 19299773, or CET1259-2 ([connectorexperts.com](https://connectorexperts.com/i-31249334?q=radar))
* Radar Connector Pins x8: 19300649
* OBDII Pins (2): J1962 Connector/Pins ([amazon.com](https://www.amazon.com/Fotag-Replacement-Sockets-Connector-Adapter/dp/B01ETRIDUI/ref=sr_1_20?crid=3A5WATSBP4WH4&keywords=J1962+connector&qid=1669511798&s=automotive&sprefix=j1962+connecto,automotive,296&sr=1-20))
* Radar Grille: 84036277

### **Introduction**

In order for OpenPilot to work, at this time you must have a radar. Since the LT does not have Adaptive Cruise Control, it does not have a radar, which means you have to install one. The stock mounting location for the radar is on the LT Volt, but the LT grille is not radar compatible and the wiring harness is not installed. If you do not have a replacement grille, the old silver grille can be removed, leaving only a black base plate with a cutout for the radar. I ran my setup like this for several months without issue before I found a Premier Grille.

To install the radar the front bumper needs to be moved out of the way (only removing wheel-well and top bolts and tilting the bumper down). The LT grille also needs to be removed as it is not radar transparent. This is done by releasing a series of tabs that attach the silver grille to the black base plate.
<br>
<br>

<p align="center" width="100%">
    <img picture title="Left Wheelhouse Liner" src="https://user-images.githubusercontent.com/6963660/204149656-78469149-4df6-474d-a5fe-bb824f21fb97.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Right Wheelhouse Liner" src="https://user-images.githubusercontent.com/6963660/204149778-e8357203-797e-4804-ac32-e7c5bebc59ef.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Front Bumper Fascia Removal and Installation" src="https://user-images.githubusercontent.com/6963660/204149851-892b231f-0c58-4b0c-9e1c-2bdc7abaa288.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Forward Range Radar Sensor Replacement" src="https://user-images.githubusercontent.com/6963660/204149924-b7b2e50b-7dfa-4165-97c5-032c90947507.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Front Upper Grille Replacement" src="https://user-images.githubusercontent.com/6963660/204149950-6b583ff3-b5d0-4239-bb62-f5990c2d6419.png" width="700">
</p>
<br>

At this point we need to build a wire harness for the radar module since the LT Volt does not have this installed from the factory. I used 4 18 gauge wires because that’s what I had laying around, you could probably get away with using a smaller wire. I bundled the 4 wires together using electrical tape wrapped around the entire length of the harness (about 15 feet), you could use something else if desired. I used a tap-a-circuit at the drivers side fuse panel to power the radar. Here they are listed for your reference:
* Pin 6 - 12V ignition power for radar
* Pin 7 - Ground
* Pins 3, 5, 11 - Tied together, connect to OBDII Pin 3
* Pins 2, 4, 10 - Tied together, connect to OBDII Pin 11
<br>

<p align="center" width="100%">
    <img picture title="B233B Radar Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204152692-07cab5ac-637f-4ca7-8ff2-e4a4cf89b196.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="X84 OBDII Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204152724-a541f5d9-cb16-4202-9425-89d0b9e9af77.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Tap-A-Fuse Location" src="https://user-images.githubusercontent.com/6963660/204150105-566210e2-92e9-4cc8-bee6-45d6df7b7ed9.jpeg" width="700">
</p>
<br>
I chose to solder and heat shrink the wires from the connector to the harness I made, for something as sensitive as this and as exposed to weather that it is, I wanted very good connections. Route the harness you made towards the drivers side following the factory harnesses, once up near the driver’s side corner of the engine compartment, find the hood release cable. In the driver’s side footwell you will see where it enters the engine compartment. I will say getting the wire into the cabin took a while for me, I ended up using a wire fish cable poked from inside the cabin to the engine compartment. It goes up and gets trapped in the vents under the windshield wipers. Then I attached the harness and pulled it into the cabin. This was by far the hardest part of this project.
<br>
<br>
Once the wires are inside the cabin we will complete the electrical connections. The power wire will go up to the fuse box in the dashboard. The ground wire will connect behind the hood release cable (that panel must be removed). The two CANBUS wires will connect to the OBDII port. The stock OBDII port will not have wires in these locations (officially these pins are considered the object detection bus on a Premier Volt).

# **Premier Steering Wheel Installation** _(Optional)_

### **Parts Required**
* Clock Spring: 39136243
* Steering Wheel: 23365557
* Clock Spring Connector Pins (3): 13575867
* BCM Connector Pins: 13582297

### **Introduction**

The LT Volt does not have LKAS (Lane Keeping Assist System) or ACC (Adaptive Cruise Control) switches. The premier wheel does, and it also has a steering wheel heater! So how do we get this functionality on the LT? It’s a rather simple procedure. The wheel can be found for about $70 on ebay. You will also need a new clock spring that has the contacts required for these options. That, in addition to a few wire terminals and you have the full functionality of a Premier steering wheel. This modification is optional, as it has no real functionality on the stock fork of Openpilot. Certain forks, such as Twilsonco's, allow use of the LKAS and ACC switches to turn on and off Lateral control and change following distance.
<br>
<br>
**First, disconnect the 12V battery since you will be working with the airbag.**
<br>
<br>
<p align="center" width="100%">
    <img picture title="Airbag Removal" src="https://user-images.githubusercontent.com/6963660/204211527-18c8bd56-a62d-46eb-a668-1ae1aa4700cc.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Steering Wheel Removal" src="https://user-images.githubusercontent.com/6963660/204155478-30dfcef2-af92-4b91-8997-01a708892c82.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Steering Column Lower Trim Removal" src="https://user-images.githubusercontent.com/6963660/204155567-14d4c887-e87f-49e5-9fa4-b136d15055e6.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Clock Spring Removal"  src="https://user-images.githubusercontent.com/6963660/204155603-4b69ab5b-da8e-471e-97df-c7188d8a423b.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Clock Spring Re-Centering" src="https://user-images.githubusercontent.com/6963660/204212303-c2e6ccf4-4de3-490b-91b8-8c21f21458ae.png" width="700">
<br>
Only required if yellow locking pin was accidentally removed prior to install, or there is any doubt whether the new clock spring is centered.
</p>
<br>

### **Wiring modifications for ACC switches**

One wire is required to be added between the clock spring connector _(Module X85, Connector X1, Pin 15)_ and the BCM _(Module K9, Connector X3, Pin 8)_. The BCM is located under the shifter center console, on the floor. The connectors are towards the drivers side.
<br>
<br>
<p align="center" width="100%">
    <img picture title="X1 Clock Spring Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204151414-fd069aea-d3d4-44bd-8805-69fe25f718a8.jpeg" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="X1 Clock Spring Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204154164-f782e57f-50cb-4cd2-b992-be15b02637ed.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="BCM Location" src="https://user-images.githubusercontent.com/6963660/204153623-0c562946-5705-45bd-baab-652bd48c521b.jpeg" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="X3 BCM Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204151329-68727262-21ce-4226-baba-f77c4f598e85.jpeg" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="X3 BCM Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204154031-5bd3e692-6230-4478-92f1-732cee29aba9.png" width="700">
</p>

_NOTE: The LKAS LED will never light up, but it will turn LKAS off and on if you have a compatible fork of openpilot._
<br>
<br>

### **Wiring modifications for Heated Steering Wheel**

Two wires are required to be added at the clock spring connector _(Module X85, Connector X1, Pins 8/21)_ for ignition power and ground. For ground I found a bare bolt behind the steering column, for power I tapped into the same ignition power tap-a-fuse of the radar.
<br>
<br>
<p align="center" width="100%">
    <img picture title="X1 Clock Spring Connector Wiring" src="https://user-images.githubusercontent.com/6963660/204154207-8ff5f69e-185f-483c-b390-645186eaf887.png" width="700">
</p>
<br>
<p align="center" width="100%">
    <img picture title="Stock Volt LT Steering Wheel" src="https://user-images.githubusercontent.com/6963660/204214815-6ba13c26-39bc-45cf-96a5-0c49b6d81e73.jpg" width="700">
<br>
Stock Volt LT Steering Wheel
</p>
<br>
<p align="center" width="100%">
    <img picture title="Upgraded Volt Premier Steering Wheel" src="https://user-images.githubusercontent.com/6963660/204148463-d29eb2bc-6456-44ee-94cd-eee39869d5c6.jpeg" width="700">
<br>
Upgraded Volt Premier Steering Wheel
</p>
<br>