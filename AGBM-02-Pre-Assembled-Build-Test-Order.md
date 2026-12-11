If you ordered pre-assembled AGBM boards (without the CPU/RAM), then you won't be able to do as easy of in-depth testing. And even though you got them pre-assembled from a board manufacturer, *there still may be hidden errors that you will need to troubleshoot*. Here's the steps you should take when completing the board assembly to try to catch errors as early as possible.

Recommended equipment:
- Multimeter 
- Power source (greater than 2V... like 2x AA batteries)
    - If you put the board in a GBA shell with the battery tabs soldered in, you can put the batteries in this way, though it might be difficult/not possible to do some tests.
    - Beware of the AA battery holders - the last one I purchased had a poor connection to one side of one of the AA batteries, and it was making testing work intermittently. You can certainly use them, just be wary they might have poor connections. You should be ok for the early test steps, it generally only should be a potential issue later on when the screen kit is plugged in.

Notes:
- For the purposes of testing voltages, BT- is the same as GND, so you can use it as an easy test point for GND.
- Remember to disconnect the power from the board while you're soldering! You can blow a fuse if you don't.
- For each step, if you encounter problems, the very first troubleshooting things you should do is **check your soldering** and **check component orientations** (if it has an orientation). Also, make sure you actually put all of the marked parts on the board.
- If you have success on one step, but after the next step you encounter issues, then you can be fairly confident it was one of the new parts you put on (or failed to put on properly) that's the culprit.

# Step 0: Test your Screen Kit

Before you remove any components from your donor GBA, you might want to test out your screen kit with that original GBA (if possible) to make sure the screen kit works normally. This can save headaches later on if your system doesn't turn on after you solder your CPU and RAM - it might not be your fault!

# Step 1: Protect the Button Contacts

Before starting, I recommend taping off the eight contacts for the D-pad, A, B, Start, and Select button contacts. Use kapton tape to keep solder off of the pads. (This isn't extremely necessary if you are adding tactile buttons instead, but still.) on the AGBM tape off the A/B/dpad/start/select button contacts with kapton tape to keep solder off of them.

## Test 1: Test the Power Supplies

**NOTE: When turning the power switch on and off, make sure you are switching in the intended direction of the switch; avoid putting perpendicular pressure on the plastic tab, as it may fall off if you press on it too hard.**

*If* you have a hidden issue with your pre-assembled board, it will likely be on the power supply circuitry as those have the QFN components. It is important to test this *before* continuing so you don't risk your donor components. To test, connect the power, turn the power switch on, and make sure the power LED turns on. If it does not, check the following voltages:

- VOUT3 to GND: 3.3V (made by U13)
- VDD2 to GND: 2.5V (made by U8)
- VOUT5 to GND: 5V (made by U5)

This is the order the various power rails will be generated in; that is, VOUT3 will be made first, then VDD2, then VOUT5. This should help you narrow down where the issue lies.

# Step 2: Remove CPU and RAM from Donor

Use hot air to remove the CPU and the RAM chip from your donor GBA. Alternatively, you can purchase a new RAM component if you want. [Be sure to take care of the solder jumpers if you do.](https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/Feature-Configurations#new-ram-jumpers)

# Step 3: Solder CPU and RAM

The big step - solder these components on your board.

## Test 3a: Screen Test (GBA Mode)

The biggest step so far - plugging in your screen kit and trying it out. It should boot to the GBA splash screen intro. Here are a few things to check if something goes wrong:

- If your power LED turns off, that means something is tripping the undervoltage lockout. That might be because of a short circuit somewhere on the board. First thing to try would be taking your screen kit out and seeing if it still happens, to rule out any screen kit issues.
- Make sure you've put the ribbon cable in the connector the proper way (not upside-down), inserted it in fully, and secured it with the bale.
- Check the soldering on both the CPU *and* the FFC connector.
- If the screen turns on but there's a failure to boot to the splash screen, or the animation looks weird, or the colors are off, then you may have an issue with the RAM connection. Check pins 44-83 on the CPU (the right side pins and the right half of the top pins on the CPU) and all the RAM pins. Even one pin missing solder here can screw it up.
- If the screen turns on, and the GBA splash screen animates as intended, but the *entire* color tint is off (make sure it's not a touch-sensor-induced color palette swap with your screen kit), then check out pins 84-107 on the CPU and the pins on the FFC connector.
- If you're using an ITA kit, you'll need to adjust VR1 to make the screen look correct.

## Test 3b: Screen Test (GBC Mode)

Same as last test, but this time it will boot into GBC mode. This mode has slightly different failure mechanisms than GBA mode, so it's worth running this now to help find errors earlier. In order to boot into GBC mode without the cartridge connector, you need to short circuit the C2 and S1 pins to apply 3.3V to IN35. This only needs to be done when the game first turns on. One thing I've done to activate GBC mode is to short the two points together with my conductive tweezers while I turn power on. Or, if you want to be a cooler person than me, you can solder a short wire - just make sure to get all the solder out of the holes afterwards to make soldering the cartridge connector easier.

![image](https://github.com/user-attachments/assets/75965130-71fd-43d1-a319-9245b97c17fa)

Unfortunately, not *all* errors can be screened for with these two tests - a missing pin here or there might still give you the splash screen, but may still not boot into a game properly. You will have to wait until the step where we add the cartridge connector to truly check if everything is properly soldered. But successfully testing GBC and GBA booting will get you the majority of the way there.

# Step/Test 4: Audio Check

Solder on your speaker. Connect power, turn the switch on, and listen for the start-up noise! That's all there is to it. Also you probably should plug in headphones to make sure both the left and right audio channels are working.

# Step/Test 5: Cartridge Connector

Now that most of the board has been tested, solder on your cartridge connector. After that's done, it's time for the moment of truth - a full cartridge test. This is where you might discover some problems with your soldering on the CPU/RAM. Depending on the game, if you're missing a connection somewhere or have a solder bridge, the game may act strangely or lock up. I don't know exactly how every game will react, but here's an example I ran into:

I usually use Pokemon Sapphire or FireRed to test with. If I have a connection issue with the RAM or the CPU pins connecting to the RAM (the right side pins and the right half of the top row of pins), sometimes I'll get the Game Boy logo at start-up, but *not* the "Nintendo" text on the bottom. Then, the copyright information for the game will flash on screen instead of fading in, and then the game locks-up. Reflowing the RAM and CPU solder joints has always fixed this. It might also be worthwhile to reflow the cartridge connector pins on the CPU as well (the bottom row of pins).

Once you've got a game booting, if you have a flash cart, I recommend the [240p test suite ROM](https://github.com/pinobatch/240p-test-mini/releases) and/or Natalie the Nerd's [GBA test ROM](https://github.com/nataliethenerd/enhancedcontrolcheckerGBA/). To test the buttons, you can remove the kapton tape and use a button membrane to go over each button contact! Or...

# Step 5b: Adding Tactile Switches (Optional)

...you can add the tactile buttons. I personally don't like these, but you might.

Tactile switches are basically the clicky buttons that the GBA SP had (pictured below). The AGBM has pads to optionally use them. [Make sure you put them in the correct orientation!](https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/Feature-Configurations#tactile-buttons)

![image](https://github.com/user-attachments/assets/c341af4f-559c-4d1c-810d-290259c0f709)

# Step 6: The Rest

If it boots and sounds good, then go ahead and solder on the rest of the parts: the link port (make sure it goes in the correct side of the board!), L/R buttons, and battery tabs (if you hadn't already soldered them during testing).

### RST - Soft Reset

If you install the hotkey components and want to be able to soft reset your system, you need to bridge JP1 (labeled as "RST", on the top right back side of the board) with solder to enable the functionality, which is activated by pressing L+R+Start+Up.

### The Z Components

If you want L+R+Start+A and L+R+Start+B to replace touch inputs on screen kits, populate the Z components with the designated capacitors. If you want them to act as a regular button input, use the resistors/jumpers specified. See the <a href="https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/Feature-Configurations">Feature Configurations</a> page for more info.

## Test 6: The Rest

Now that you've finished assembly, you can verify:
- Link cable compatibility
- Hotkeys
- Sleep mode

As mentioned earlier, I recommend the [240p test suite ROM](https://github.com/pinobatch/240p-test-mini/releases) and/or Natalie the Nerd's [GBA test ROM](https://github.com/nataliethenerd/enhancedcontrolcheckerGBA/). Not many games use the sleep mode functionality; the one I use is the best and clearest-named game on the Game Boy Advance, Super Mario Bros. Advance 4: Super Mario Bros. 3. There's an option for it in the overworld menu.