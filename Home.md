# # Trailer light tester made from ESP8266 8-Relay board flashed with Tasmota (13-pin European style)
![](https://user-images.githubusercontent.com/5324513/141003126-41ec225e-850c-4e55-94a3-f596929fc2e9.jpeg)

I recently bought a tester which turned out to be kind of crappy, it worked on a 9V battery only checking whether all the circuits are conductive, then firing green LEDs. So I decided to build my own - microcontroller-controlled and on 12V - lighting up the actual lights on the trailer.

## part list: (no affiliate links!)
* 13-pin jack (the cheapest will do, eg. https://banggood.app.link/n1RkxFNY1jb)
* 8 Relais ESP8266 card: https://banggood.app.link/n1RkxFNY1jb 
* 3 wood screws, that are slightly longer than the holes of the jack (3x30 eg.)
* 8 wires 0,5mm2 or 0,75, different colors, 20cm each
* 2 wires 0,7mm2, red/black, 1m each

optional:
XT60 plug (I have all my 12V-gear equipped with XT60.)

required tools:
* 3d-printer (alernative 3D print service)
* screwdriver matching above mentioned screws
* flat screwdriver small to match the connectors 
* ferrule pliers (or solder the wires)
* "Flash adapter" (eg. https://www.berrybase.de/raspberry-pi/raspberry-pi-computer/kabel-adapter/gpio-csi-dsi-kabel/usb-ttl/uart/rs232-adapterkabel-mit-pl2303hx-chipsatz, make sure to have a 3.3V version)
* (optional) soldering iron + solder lead

## 3d Print
tbd. (Will upload soon to thingiverse)

## Wiring
The board has 8 relays, but only 7 circuits are required on a regular trailer:
```13-pin jack  -  signal          - PCB
pin 1        - turn right       - relay 6
pin 2        - rear fog light   - relay 7
pin 3        - signal ground    - GND
pin 4        - turn left        - relay 5
pin 5        - rear light right - relay 4
pin 6        - brake light      - relay 2
pin 7        - rear light left  - relay 3
pin 8        - reversing light  - relay 8
```


(relay 1 is not used, I chose to leave our relay 1 as this is one of 2 which will be "on" right after power-up of the ESP8266)

additionally interconnect PCB 7-28V connector to + side of the XT60 plug and to middle connectors of all relays except for 1. Do not distribute power from relay to relay but use star-type distribution serving 2 or 3 relays using one wire, not all 7 relays using 1 wire.

connect PCB GND to - side of XT60 plug.


## Tasmota Firmware
I thought about programming it myself, but why the effort if it's done already. So flash Tasmota to it
(tbd. how to wire programmer + flashing Tasmota)
http://ota.tasmota.com/tasmota/release/
Tasmota Ref: https://templates.blakadder.com/ESP12F_Relay_X8.html
Connect the Flash cable as follows and use the Tasmota flash tool:
```PCB pins    - cable
5V          - red
TXD         - white/RXD
RXD         - green/TXD
GND         - black/GND
GPIO0       - black/GND
```

As soon as you plug in the USB to your PC(Linux) a device /dev/ttyUSB0 should appear (could be USB1 if 0 was exiting previously). For Windows refer to Flash Cable drivers that should have come with the cable, common chipsets (eg. according drivers) are CH34x, CP210x, PL2032, FT232. FT232 does not always deliver enough power for flashing.

## Configuration of Tasmota
After flashing, got to console and configure Tasmota:
``Template {"NAME":"ESP12F_Relay_X8","GPIO":[229,1,1,1,230,231,0,0,226,227,225,228,224,1],"FLAG":0,"BASE":18}``
``Module 0``
Rename the Buttons in Tasmota according to your wiring:

`WebButton2 Left`
`WebButton3 Right`
`WebButton4 Brake`
`WebButton5 Rev`
`WebButton6 Fog`
`WebButton7 RearLeft`
`WebButton8 RearRight`


`Rule1 on System#boot do RuleTimer2 2 endon`
`Rule2 on Rules#Timer=2 do Backlog Power2 on; Delay 2; Power2 off; Power3 on; Delay 2; Power3 off; Power4 on; Delay 2; Power4 off; Power5 on; Delay 2; Power5 off; Power6 on; Delay 2; Power6 off; Power7 on; Delay 2; Power7 off; Power8 on; Delay 2; Power8 off; ruletimer2 2 endon`

Check Tasmota which WifiMode you prefer:


After restart of Tasmota you can already use the device manually by clicking the 8 different buttons, but make sure to not enable all relays at the same time, as there will be too much current drawn, depending on your wiring and power supply.