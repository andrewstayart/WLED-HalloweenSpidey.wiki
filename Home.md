# Welcome to the WLED-HalloweenSpidey wiki!

## Abstract
So the general idea is to create a mechanisim to move big spidey up and down some rope based guide lines with an ESP 8266 microcontroller. 

The mechanism will be driven by a nema 17 stepper motor, with an L298N motor driver. The initial version will include a single switch to indicate the "open" or "closed" position of a "treasure box". If the treasure box is in the "open" posiiton, big spidey should move to the bottom position of the mechanism to "protect the treasure". If the box is "closed" then big spidey can retreat to the top position. 

## The mechanism
The mechanism includes a pair of guy-wires, a single drive loop, and a control box. I will attach the two guy-wires, of equal length, to a short piece of electrical conduit (1/2") aprox 16" appart on each end so that the wires run parallell for the lentgh of travel, about 16 feet. There will a lightweight frame under the spider to keep it oriented. I plan to use some plastic tubing to follow the guy wires, attached to the frame with hot glue. this parallel guy-wire system will be held in place at the top by ropes connecting between two existing hooks on the facia boards above the front windows. At the bottom we need to connect to the control box, which will then need to be staked to the ground.

The "Drive" mechanisim will be a single loop of rope with pulleys on both ends. the loop will run parallel to the guy-wires in between them. the top pulley will incorporate a drum to manage a counter weight to reduce the strain on the drive motor.


## The Control module
The control module will include an ESP 8266 as the microcontroller, an L298N motor driver, an LM2596S buck converter, and a I2C logic level shifter (to drive LEDs in phase 2). We will use pins  D1, D2, D3, and D4 to drive the stepper motor, and D5, D6, and D7 for switch inputs and possibly one for an LED strip.

Here is a face view of the module:
![face view](faceview_small.png)

The electrical components are:
- One 12V/5A DC power supply
- One L298N Motor driver also used to supply 5V to the Microcontroller
- One ESP8266 D1 mini microcontroller with a I2C logic level shifter mounted on an electrocookie mini
- One Nema 17 stepper motor 

And here is a side view:

![side view](sideview_small.png)

Here you can see the synchronous 20/60 drive wheels attached to a roughly 6 inch rough wooden drive wheel.

## Programming
So far I have figured out how to set the WLED server name in the `platform_override.ini` file, and set the WiFi SSID and PASS in the "my_config.h" files.

#### 2026-01-01
I have backed up the truck so to speak - just a bit. I still need a better way to handle source control. I want to be able to update the wled code from the upstream, but after three months, I managed to create a big mess. At this time i have a new branch halloween-spidey and have made some configuration changes to avoid changing ".gitignore" so I don't get conflicts there. My local wifi details and "server name" settings are now in the "platformio_override.ini" file. I have learned that in order to pull in changes from this file, VS Code must be restarted.

I have also learned that by default, when wled is powered off, the motor pins are tured off so that is helpful.

#### 2026-01-02
Today saw a major breaktrhough! The mechanisim is working. There are several issues remaining to overcome, but the minimum viable product has been achieved. Here are the details:

* The "Usermod" interface in in the WLED app shows numerous settings:
    * Enabled
    * SwitchPin
    * 4 "Pin" selectors, needs UI cleanup
    * PositionA (defaults to 0)
    * PositionB (defaults to 200)
    * MaxSpeed (defaults to 1000)
    * Acceleration (defaults to 500)
* The stepper motor setup fails with the default configuration because one of the pins I used for the stepper motor (D3/GPIO0) is the default for the button or the data pin. Update the LED config settings and the motor responds to the button input.
* The code for the module is almost entirely AI generated. I'm really satisfied by the result. Here are some of the challenges that were presented
    * I was working with the "main" branch for WLED, which uses a different approach for regestering and activating user mods. It appeared to be unstable as the UI would not load reliably. I could see the new usermod settings, but any attempt to save them or even just go back to the main screen would cause the unit to crash. 
    * I restarted the project from the "v0.15.3" tag. Unfortunately, this required editing "core" files, in particular "./wled00/usermods_list.cpp". A second problem is that this method also requires the usermod to be contained in a single "*.h" (header) file.
    * Including the "AccelStepper" library in the project was a challenge. Attempting to use the PIO interface resulted in a full rewrite of the "platformio.ini" file. There is a library.json file that PIO appears to use, but I also needed to add it to the "platformio_override.ini" file as a lib_deps entry. The AI generated code did not include the library.json file, but not the changes to the platformio files. Oddly, it choose an outdated AccelStepper library that appears to no longer exist.

* The usermod does not respect the main WLED device power state, and builtin led no longer turns off when the device is powered off.

### Next steps

My Next step is to figure out how I want to control this device. Some key elements that I will need for this to work as expected:

1. Poweroff and Power on controled by the WLED app. This means that all lights, movements, and sounds will stop (the wled interface will need to continue working as with a standard wled controled device.)
2. Set the "top" and "bottom" positions of the spider.
3. Set the speed of the "attach" and "retreat" motions

