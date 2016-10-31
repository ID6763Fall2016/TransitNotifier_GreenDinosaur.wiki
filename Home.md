Welcome to the Transit Notifier Green Dinosaur wiki!

# Breakout Board

The PCB is designed for Amica NodeMCU. Different versions of ESP8266-12E have different pin spacing (e.g. HUZZAH). If yours is not compatible, you can edit the breakout_v2.brd PCB board file in EAGLE. The design is single-sided and can be milled on FR1, FR4, etc.

# Hardware hookup

Connect ESP8266-12E on breakout PCB along with DotStar pins on DS pin header.


# Server Setup

Required NPM modules: express, child_process, xml2js

Run with
```
node server_FULL.js
```

# Client Setup
Load the file TransitNotifier_FULL.ino in the Arduino IDE

You will need to setup the macros:
```
SERVER_ADDRESS
WIFI_SSID
WIFI_KEY
```

Then program the ESP8266-12E board with the Arduino IDE and then start the Serial Monitor for debug output.

Default is Demo Mode (set with the DEMO_MODE macro in server_FULL.js) and you should see the DotStar LEDs gradually turning on every 1.2 seconds.

