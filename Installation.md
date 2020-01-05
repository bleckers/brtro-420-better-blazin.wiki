Before disassembling the control board, be sure to label all the cables with a marker:

![](https://cdn.hackaday.io/images/1784021566819771548.jpg)

This mod board is designed to be pretty simple. It just needs to be soldered onto the bottom of the PCB over the existing through hole leads (it lines up quite neatly, so difficult to get wrong). You may need to remove some solder from the existing joints or bend some leads into the right spot to get it to fit, it doesn't have to sit flush though, just make electrical contact. 

![](https://cdn.hackaday.io/images/8512821569844217684.jpg)

To check that pins have wetted, you can shine a light through the gaps in the PCB:

![](https://cdn.hackaday.io/images/4406051569844182338.jpg)

You also need to put a jumper on the W1 pins near the existing MCU (or bridge them with solder if it's missing the jumper); this is the DEBUG I/F pin. This places the original MCU into serial communication mode (MD = 0, DEBUG I/F = 0) and effectively renders the old microcontroller inoperable. 

![](https://cdn.hackaday.io/images/7370441569844267128.jpg)

You can now put the machine back together and start it up (or read further about UART and thermocouples). There is a reset jumper on the mod board you can short, which will disable the mod and allow you to run the existing firmware as well (after removing the DEBUG I/F jumper). _WARNING: DO NOT RUN BOTH MICROCONTROLLERS AT THE SAME TIME!!!_

There are two separate PID loops which control the front and back of the oven. By default TC0 is used to control the back PID loop and TC1 is used to control the front, but there is a menu option which can be used to swap this around or use both as an average temp for both channels. Once connected you can determine which TC belongs to which label (TC0/TC1) by holding it to your hand. If the temp decreases when doing so, you have the polarity reversed, so swap the TC wires.

The thermocouples will need to be replaced (the existing ones are glued in) and placed on the tray/PCBs for better thermal readouts (having them floating in the air with a black PCB can get the PCB up to 290 degrees Celsius). You can feed new thermocouples through the chassis like so:

![](https://cdn.hackaday.io/images/5918601572931606843.jpg)

In the firmware, TC0 corresponds to the back two elements and TC1 corresponds to the front two (the back and front elements are individually controlled). Try to situate the thermocouples in the center of the elements on a sacrificial PCB or the PCB you are firing. If you aren't using a zone, just leave it where it is in the center of those elements. More info [here](https://hackaday.io/project/167324-brtro-420-better-blazin-mod/log/170604-getting-baked-gets-you-routed). Please note, some metal shielded thermocouples ground the tip to the shield, if you use these and you get GND error, you need to change the thermocouple type or disconnect the tip from the shield somehow.
