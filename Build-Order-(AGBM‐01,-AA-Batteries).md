This is the order I would recommend building the AGBM-01. I also *highly* suggest checking the circuit as you go. This will make troubleshooting MUCH EASIER! If you ask me why your AGBM is not working, my very first question will be "did you follow the build guide." If the answer is no, I will direct you here (hello and welcome to anyone directed here in this manner).

Recommended equipment:
- Multimeter 
- Power source (greater than 2V... like 2x AA batteries)
    - If you put the board in a GBA shell with the battery tabs soldered in, you can put the batteries in this way, though it might be difficult/not possible to do some tests.

Notes:
- For the purposes of testing voltages, BT- is the same as GND, so you can use it as an easy test point for GND.
- Remember to disconnect the power from the board while you're soldering! You can blow a fuse if you don't.
- For each step, if you encounter problems, the very first troubleshooting things you should do is **check your soldering** and **check component orientations** (if it has an orientation). Also, make sure you actually put all of the marked parts on the board.
- If you have success on one step, but after the next step you encounter issues, then you can be fairly confident it was one of the new parts you put on (or failed to put on properly) that's the culprit.

# Step 0: Protect the Button Contacts

Before starting, I recommend taping off the eight contacts for the D-pad, A, B, Start, and Select button contacts. Use kapton tape to keep solder off of the pads. (This isn't extremely necessary if you are adding tactile buttons instead, but still.)

# Step 1: Input Voltage Set-up

First step is to get the input voltage and undervolt shutoff circuit set up.

![image](https://github.com/user-attachments/assets/05039542-5895-48db-bd88-79d73da125a8)
![image](https://github.com/user-attachments/assets/c88311ca-015c-4b2a-b7e8-cae06c405fe9)

I recommend doing front side first, then back side parts.

**Front side parts:**
- C1
- D1
- F1
- Q3
- R9, R11, R12, R16, R17
- U3

**Back side parts:**
- Q1, Q10
- R15, R24
- SW1

## Test 1: Checking Undervolt Lockout

If you have a multimeter, you might want to test this out just to make sure all the parts were correct (I have accidentally switched Q1 and Q3 more times than I care to admit)

- Apply power to the BT terminals with SW1 off. Check these voltages:
    - VCC to GND: input voltage
    - SW to GND: 0V
- Turn switch on, check this voltage:
    - SW to GND: input voltage
- Momentarily short circuit the terminals on C1 *without* turning the switch off. Check this voltage:
    - SW to GND: 0V

If SW doesn't drop to 0V and stay there when you short C1, make sure you're actually shorting C1 with a good connection. If it still doesn't work, then at least you only have a few parts to check out. If you don't put the correct parts on for Q1 or Q3, then you it won't work. Some 2N3904 and 2N3906 chips come with different pinouts than others, so make sure you purchased the correct ones. If you have your own, check the datasheets.

# Step 2a: Main Converter

This will generate the 3.3V supply, though it will be gated to the CPU until the 2.5V is generated afterwards. The converter is also responsible for the 5V generation, which is also turned on after the 2.5V rail is up.

For soldering the main converter chip, U5, I usually use a hot plate, but hot air can also be used. *Do not attempt to hand solder this part - it will not work. This is not a challenge. You cannot do it and safely attach it to the board.* 

**NOTE:** Reminder to tape off the button contacts with kapton tape if using a hot plate.

![image](https://github.com/user-attachments/assets/00e94ddc-7fb8-45e8-b343-f7fef66b2edd)

**Back side parts:**
- C21, C37, C40, C41, C42
- L1, L2
- R13, R21, R22, R23, R55
- U5

## Test 2: VOUT3 Generation

Turn the switch on and make sure VOUT3 to GND measures 3.3V. If it doesn't, then you PROBABLY have a problem with U5. It is a tricky part to solder correctly. Use lots of flux!

# Step 2b: Finish Converter Part Assembly

Populate these two parts after confirming VOUT3 voltage. They are not used for the VOUT3 generation!

![image](https://github.com/user-attachments/assets/4a9c4f8d-1328-48ac-b129-93bad6d0923b)

**Front side parts:**
- C30
- R29

# Step 3: VDD2 Generation

This step will make the 2.5V supply and allow the 3.3V to connect to the CPU. The 5V supply will also be generated.

![image](https://github.com/user-attachments/assets/969c44ee-327e-47fb-9c57-320504ebdfcb)

**Back side parts:**
- C2, C60, C79, C80, C81
- R8
- U8, U18

## Test 3: Power Rails

Connect the power, turn the power switch on, and check the following voltages:
- VDD2 to GND: 2.5V
- VDD3 to GND: 3.3V
- VOUT5 to GND: 5V

# Step 4a: Power LEDs

Now we will add the power LEDs! If you haven't been checking the voltages with a multimeter, this step will serve as a check on your work so far. If the LEDs turn on, great! If they don't... good luck figuring out why.

![image](https://github.com/user-attachments/assets/3e7260f6-50fd-4bfd-8466-ee7e5656312b)
![image](https://github.com/user-attachments/assets/c94da108-c4f8-4975-9cd7-46de95aa6b0a)

**Front side parts:**
- DL1, DL2
- Q9
- R3, R4, R18
- U10

**Back side parts:**
- C10, C68
- R10, R25

## Test 4a: Power LEDs

Check to make sure the power LED turns on, either green or red. If you have the ability to change the input voltage, try sweeping it from 2V to 3V to see if the color changes.

As a final test, short C1 to make sure power/LEDs shut off until the power switch is cycled.

# Step 4b: Adding a Blinking Red Light (Optional)

This step is optional. This circuit just makes the red LED blink when battery levels are getting critically low.

![image](https://github.com/user-attachments/assets/bb712bbf-d681-492e-9f53-df8d1aff72ab)

**Back side parts:**

- C12, C44, C72
- Q5
- R58, R63, R64, R65, R66
- U14, U17

## Test 4b: Blinking Light Win!

Only really works if you can control the voltage. Make sure when it gets too low, the red LED blinks!

# Step 5: Final Power Staging

These parts manage the 5V supply going to the IPS screen, and the gating to the audio supply voltage.

![image](https://github.com/user-attachments/assets/b4e2b058-afb7-42b2-bd19-b88cd4f04c15)
![image](https://github.com/user-attachments/assets/23c694c0-2777-4394-8138-ef6cb00dcd1a)

**Top side parts:**

- C9, C66, C67
- U9

**Bottom side parts:**

- C61, C65
- R7
- U11

## Test 5: Verify Gated 5V Supplies

Apply power, turn on the power switch, and measure these voltages:
- VDD5 to GND: 5V
- VAUD to GND: 3.3V

# Step 6a: LCD Connector

This is just to make assembly easier. It won't be needed yet. As such, there's not really a test for it. Just put it on while the space is empty!

![image](https://github.com/user-attachments/assets/35887cbf-5e07-4cb7-80a3-4c8a34b8b1f0)

**Back side parts:**

- P2
- R67

# Step 6b: CPU and RAM

Alright, this is what it's all been leading up to. If you've made it this far, the CPU and RAM shouldn't be all too hard. Just be careful and take your time. 

For this step, I would probably use a hot plate for all the components (depending on the package style, I might leave off the crystal for hand soldering later just for convenience), and then go over the CPU and RAM pins with a soldering iron using a drag soldering technique.

![image](https://github.com/user-attachments/assets/4481b1c4-fae3-44f9-855f-4acb391e5bc7)

**Front side parts:**

- C3, C4, C5, C6, C8, C15, C16, C34, C45, C46, C47, C48, C49, C50, C51, C52, C53
- EM7
- R1, R36, R41
- U1, U2
- X1

## Test 6b: Screen Test (GBC Mode)

The biggest step so far - plugging in your screen kit and trying it out. It should boot to the GBC splash screen intro. Here are a few things to check if something goes wrong:

- If your power LED turns off, that means something is tripping the undervoltage lockout. That might be because of a short circuit somewhere on the board. First thing to try would be taking your screen kit out and seeing if it still happens, to rule out any screen kit issues.
   - Check the continuity of F1 to make sure you didn't blow the fuse!
- Make sure to check the soldering on both the CPU *and* the FFC connector (P2). The connector is usually a point of failure for many (including me). Make sure you also clean out any flux in the connector with isopropyl alcohol, it might be causing poor connection on the ribbon cable.
- Speaking of the ribbon cable, make sure you've put it in the connector the proper way, inserted it in fully, and secured it with the bale.
- If the screen turns on but there's a failure to boot to the splash screen, or the animation looks weird, or the colors are off, then you may have an issue with the RAM connection. Check pins 44-83 on the CPU (the right side pins and the right half of the top pins on the CPU) and all the RAM pins. Even one pin missing solder here can screw it up. This is one of my personal common points of failure.
- If the screen turns on, and the GBC splash screen animates as intended, but the *entire* color tint is off (not just part of the logo), then check out pins 84-107 on the CPU and pins on the FFC connector.
- Make sure you have *all* the parts placed on the board up until this point. One example - if you forgot R36, then the screen will remain black when it's turned on.

# Step 6c: Enable GBA Mode

Now that you've confirmed the GBC mode works, adding this part forces the boot into GBA mode.

![image](https://github.com/user-attachments/assets/f69a2ecc-05e0-449e-bde6-18cc7b6d1751)

**Front side part:**
- R5

## Test 6c: Screen Test (GBA Mode)

Same as last test, but this time it will boot into GBA mode. Unfortunately, not *all* errors will be able to be caught this way - a missing pin here or there might still give you the splash screen, but may not boot into a game properly. You will have to wait until the step where we add the cartridge connector to truly check everything is connected properly. But successfully testing GBC and GBA booting will get you the majority of the way there.

# Step 7: Audio

I probably would populate the back side parts with a hotplate first, then hand solder the top side parts.

![image](https://github.com/user-attachments/assets/cf547da2-7efc-493f-b6dd-a1703999200b)

![image](https://github.com/user-attachments/assets/e0c212b7-6470-4038-9e50-04988197243e)

**Back side parts:**

- C25, C26, C27, C28, C29, C31, C32, C33, C35, C36, C38, C54, C55, C56
- P3
- R14, R30, R31, R42, R45, R46, R47, R48, R49, R50, R51, R52, R54, R56, R57
- U7
- VR2

**Front side parts:**

- C24
- CP1, CP2, CP3
- Q6
- R19, R20, R34, R37, R53
- SP1

## Test 7: Speaker and Headphone Check

Connect power, turn the switch on, and listen for the start-up noise! That's all there is to it. Test the speaker, then also probably should plug in headphones to make sure both the left and right audio channels are working.

# Step 8a: Cartridge connector components

You should make sure everything is working up until this point! Once you put the cart connector on, some parts get hard to access. There are only parts to add to the top side, other than the cart connector on the back (not pictured, I don't have a 3D model for it).

![image](https://github.com/user-attachments/assets/f8af38ac-b3ef-4f94-8cf5-c93f54b17ac2)

**Front side parts:**

- C7
- R2, R6, R38, R39, R40

**Back side parts:**

- P1

## Test 8: Playing a Game

Time for the moment of truth - a full cartridge test. This is where you might discover some problems with your soldering on the CPU/RAM. Depending on the game, if you're missing a connection somewhere or have a solder bridge, the game may act strangely or lock up. I don't know exactly how every game will react, but here's an example I ran into:

I usually use Pokemon Sapphire or Fire Red to test with. If I have a connection issue with the RAM or the CPU pins connecting to the RAM (the right side pins and the right half of the top row of pins), sometimes I'll get the Game Boy logo at start-up, but *not* the "Nintendo" text on the bottom. Then, the copyright information for the game will flash on screen instead of fading in, and then the game locks-up. Reflowing the RAM and CPU solder joints has always fixed this. It might also be worthwhile to reflow the cartridge connector pins on the CPU as well (the bottom row of pins).

Once you've got a game booting, if you have a flash cart, I recommend the [240p test suite ROM](https://github.com/pinobatch/240p-test-mini/releases) and/or Natalie the Nerd's [GBA test ROM](https://github.com/nataliethenerd/enhancedcontrolcheckerGBA/). To test the buttons, you can remove the kapton tape and use a button membrane to go over each button contact! Or...

# Step 8b: Adding Tactile Switches (Optional)

...you can add the tactile buttons. I personally don't like these, but you might.

**Front side parts:**

- SW4 (x2)
- SW5 (x2)
- SW6 (X4)

# Step 9: The Rest (Partially Optional)

Last step is to add all the remaining parts. This will add link port functionality, the sleep mode electronics, and the special button combination functionality (optional).

![image](https://github.com/user-attachments/assets/4d806c67-0e64-4f76-af94-2d7967134fae)
![image](https://github.com/user-attachments/assets/cd146e29-5e16-4448-a254-c6a7998cf1a7)

**Front side parts**:

- C43, C62

**Back side parts:**

- C11, C13, C14, C17, C18, C19, C20, C63, C64, C69, C74, C75, C76, C77, C78
- EM1, EM2, EM3
- P4
- Q8
- RA1
- R35, R43, R44
- U12

Here are the parts for the button combination circuitry that you might not want (but why not? it's cool):

**Front side parts (optional):**
- C57, C58
- Q2, Q7
- U16

**Back side parts (optional):**
- C39, C70, C71
- R68
- U15

## Test 9: The Rest

Now that you've finished assembly, you can verify:
- Link cable compatibility
- Special button combinations
- Sleep mode

Not many games use the sleep mode functionality; the one I use is the best and clearest-named game on the Game Boy Advance, Super Mario Bros. Advance 4: Super Mario Bros. 3. There's an option for it in the overworld menu.