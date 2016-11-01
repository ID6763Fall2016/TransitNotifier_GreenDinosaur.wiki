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

#Model Fabrication
### Materials
* 1/16” chipboard
* 1/16” clear acrylic 
* White spray paint
* Gray spray paint
* Black spray paint
* Red spray paint
* Tracing paper
* Fine tip sharpie
* Paper
* Hot glue
* Spray adhesive

### Instructions
1. Laser cut bottom piece and the two inner layers on 1/16” chipboard. 
2. Laser cut the concrete slabs and the curb on 1/16” chipboard. Be sure to label the backside of the concrete slabs. 
3. Laser cut the two silhouette pieces on 1/16” chipboard. 
4. Laser cut the brick outline on 1/16” acrylic. Etch the red interior lines. 
5. Spray paint the curb piece gray. 
6. Spray paint the bottom piece black. 
7. Spray paint the concrete slabs with the white spray paint. Try to spray the paint from farther away than usual. This is to try and mimic the visuals of real concrete, so the paint doesn’t have to be applied evenly. 
8. Spray paint the bottom of the acrylic bricks red. 
9. Once the bricks have dried, take a sharpie and color in the back side. This will ensure that the black color fills in the gaps and make the bricks look like they were colored differently. 
10. Using the spray adhesive, glue the inner layer to the bottom piece. Then, glue the second inner layer to the top of this stack.
11. Cut out a strip of trace paper to fit over the light tiles. Glue the trace paper over the light tile holes.
12. Hot glue the curb piece on top as indicated in the overall plan. 
13. Hot glue the bricks to the top layer. 
14. Hot glue the concrete slabs to the top layer. Be sure to carefully place them as indicated.
15. Cut out a piece of paper that measures the same size as a light tile. Write “Trolley” on it and glue it into the first light tile hole. 
16. Using a fine tip sharpie, write “1”, “2”, … all the way up to “9” and then “>10” on the trace paper that is covering the remaining light tile holes. 
17. Hot glue the two silhouette pieces together. Then, glue silhouette so that it is upright near the “Trolley” tile. 
18. Hot glue the platform pieces to create a structure for the overall model. 
19. Tape the DotStar strip to the underside of the model so that they light up the transit light tiles. 