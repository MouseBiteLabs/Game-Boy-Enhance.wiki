# Tactile Buttons

If you would like to add the clicky buttons like the SP had, you can solder them on top of the button pads. The part series is [SKRRA](https://www.digikey.com/en/products/filter/tactile-switches/197?s=N4IgjCBcoLQCxVAYygMwIYBsDOBTANCAG4B2aWehA9lANrhiNwCcIAuoQA4AuUIIAXwGEArIhCcoYLpMhgADPKFA), and when I use them I pick [SKRRABE010](https://www.digikey.com/en/products/detail/alps-alpine/SKRRABE010/18109112?s=N4IgjCBcoLQCxVAYygMwIYBsDOBTANCAG4B2aWehA9lANrhiNwCcIAuoQA4AuUIIAXwGEArIhCcoYLpMhgADPKFA) which feel the closest to the SP buttons in my opinion. The AE010 requires *less* force to push the button, and the CE010 requires *more* force, so you can experiment if you'd like.

Please note the orientation of the buttons! The silkscreen will guide you as to what way the buttons need to be installed.

![image](https://github.com/user-attachments/assets/03239875-e415-4eff-9d88-aa750709373c)


# LED Brightness

A nice feature of the AGBM is that you can select any color you want for the LEDs, given that they have a 0603 footprint size. Different LEDs and different colors have different brightnesses based on their current. Figuring out the brightness of an LED is mostly a guess-and-check endeavor. **To increase the brightness**, decrease the resistance; **to decrease brightness**, increase the resistance.

* High Power LED Resistor: R25

* Low Power LED Resistor: R10

* Charging LED Resistor: R27

# Hotkey Configuration

The AGBM includes the ability to assign "hotkey" button presses to whatever functions a user might want. There are four combinations by pressing L, R, and Start, along with either A, B, Select, or Up. When the four buttons are pressed simultaneously, they will trigger whatever feature they are connected to.

- If you bridge JP1 with solder (labeled "RST", on the back top right corner of the board), then pressing L + R + Start and Up will reset the system.
- A and B can be configured (independently) to either act as a normal button inputs for external mods, or can be set up to replace a touch input seen on many display kits. If you populate the designated Z components (Z57, Z58, Z70, Z71) with the labeled capacitors, then you can solder a wire from the touch control on the screen kit to the ZA or ZB holes/pads on the board. If instead the Z components are populated with resistors/jumpers, it can be used to interface with triggering external mods.
- The test point labeled "LR" (near the RST pads) corresponds to pressing L + R + Start + Sel. This does not do anything unless a user solders a wire to the LR point to control an external mod. This is kind of included for people to tinker with; you'll probably not need to do anything with it.

## Note about Touch Inputs

Using ZA and ZB for replicating touch inputs can be *very* finicky. It seems to change based on a lot of factors, even from kits of the same type. The sensitivities of the touch controls seem to be variable, and because we don't have much insight into the touch controls on the kits themselves, it's hard to work around (that, and I do not feel comfortable on giving instructions for modifying the kits' circuit boards). In some cases, I would recommend not using the touch controls at all, and instead rely on the button inputs to control the OSDs on the kits. Of the three units I've built at the time of writing, only one of them can reliably fake out the touch inputs - for the other two builds, I have opted to not use ZA or ZB at all and removed the touch inputs from the ribbons completely.

# Screen Kit Connections

At the top of the board, there are five pads - L, R, Sel, ZB, and ZA.

![image](https://github.com/user-attachments/assets/45bc43b5-62e8-4e0c-9019-1c6016d49741)


- The L, R, and Sel pads are connected to their corresponding button inputs/test points (TP9, TP8, and TP2, respectively). These are common buttons used to interface with screen kits - solder a wire between these pads and the pads on the screen kit for more convenient wiring than using the test points.
- ZB and ZA correspond to the hotkey configurations detailed above (L+R+Start+B or +A). As mentioned, they can be used to replace touch inputs by soldering capacitors for the Z components, or button inputs by soldering resistors/jumpers for the Z components.

# New RAM Jumpers

For AGBM-02 and AGBM-12, [new RAM chips](https://www.digikey.com/short/tw8cn4v1) can be used, part number CY62157EV30LL. **ONLY IF YOU ARE USING A NEW RAM CHIP**, you will need to add a solder bridge to JP2 and JP3 below. 

**IF YOU ARE USING A DONOR'S RAM, DO NOT SOLDER JP2 and JP3.**

![image](https://github.com/user-attachments/assets/5b38efe8-5fe6-4576-b5e0-a4382118e39c)
