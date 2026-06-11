This page requires cleanup, but is mostly completed. At the time of writing, this only covers the AGBM-01 design.

# Input Power and Bootloop Prevention

![image](https://github.com/user-attachments/assets/8b0cc97e-1bd7-4e12-8627-bb62cec1d6a4)

Starting from the batteries on the left, D1 provides reverse polarity protection in the event a user somehow jams the AA batteries in backwards. In this instance, the batteries will short circuit and a (large) negative voltage will be prevented from hitting the rest of the system. F1 is a 2A fuse that shouldn’t ever really pop unless something goes terribly wrong or you do something really dumb while the game is on, like jump in a pool or hit it with a hammer. And even then, PTC1 might provide enough protection to prevent anything very catastrophic depending on the failure mode.

PTC1 is a resettable fuse with a trip current of 750 mA, but reacts slower than the fuse. It’s purpose is more for providing an easy way of troubleshooting during assembly without having to replace blown fuses. Importantly, the PTC has a small series resistance that drops the voltage tens of millivolts. That doesn’t matter for normal operation, but it does affect the battery life measurement for the purposes of power LED color and bootloop protection circuit (detailed below), so that circuitry is located before the PTC and only protected by the fuse.

## Bootloop Circuitry

Bootloops happen when the batteries are at a very low charge and cannot supply enough power to keep the system operational. It’s important to note that the voltage on a battery is dependent on the amount of load applied to it (how much power is being drawn) – the higher the load, the lower the voltage. When batteries are at low charge, their voltage begins rapidly trending towards zero volts. Without the bootloop protection, at a certain point the batteries fail to provide enough power to the Game Boy and the system shuts off. Once this happens, the load on the batteries suddenly becomes much smaller. Due to the lighter load, the voltage on the batteries rises back up. The Game Boy sees this higher voltage and turns on again. But, this increases the load yet again on the batteries, dropping the voltage, and shutting the system off. This loops repeatedly (usually causing the screen to flash on and off) until the batteries have no charge left to even start the system up anymore.

To prevent this, I have added a bootloop protection circuit, with U3 at the heart of it. This device is a voltage supervisor, and pulls the EN net to GND whenever the voltage on the VDD pin drops below 2V. The current draw of the supervisor is approximately 300 nanoamps – which is important because it is always powered by the batteries even when the switch is turned off. Additionally, due to the low current, the large resistance on the VDD pin only incurs a small voltage drop for the voltage detection (~30mV). (So, technically, the EN net is pulled to GND when the batteries drop below 2.03V.)

The large resistance is there to create a heavy RC filter with the C1 capacitor, to dampen the voltage response (the time constant is 2.2 seconds). This is because during start-up after you turn the switch on, the inrush current the system requires may drop the battery voltage lower than 2V for an extended period of time while capacitors are charging up. The RC network keeps the VDD voltage on the supervisor at a higher level to ride through this transient period, but can still respond to too-low of voltages on the batteries as they die. If the RC was not there, then the undervoltage lockout could be triggered with only partially discharged batteries. D2 provides a quick path for charging up the C1 capacitor when you first put batteries in the system – without it, it would take a few seconds for the capacitor to charge before you could successfully turn power on. This is a minor annoyance, but I’d be lying if I said it didn’t trick me into thinking something was really wrong and it was just because I hadn’t waited more than a few seconds to turn the Game Boy on after putting batteries in.

The rest of the components in the circuit provide the necessary latch on the EN net to keep it low once the battery voltage has dropped below 2V. When the power switch is first turned on, the SW net is connected to VBATT (which we assume is above 2V). This sets the EN net to ~2V through the resistor divider R11//R24 allowing start-up of the power stage detailed below. At the same time, Q10B’s gate-source voltage is high enough to conduct the drain of the FET to GND. This pulls the base resistor R15 on Q3 low, which allows conduction of Q3. Now, R17 is pulled up to the SW voltage, which turns on Q1. With Q1 turned on, the Q3 is guaranteed to continue to remain on no matter what happens on the EN net (without this, if EN was pulled low by the supervisor, Q3 would stop conducting).

The voltage across R17 is also applied to the gate of Q10A. The source of Q10A is connected to the EN net, which is already approximately at the SW voltage. This means conduction of Q10A will not occur until EN drops low enough to apply a sufficient gate-source voltage past the threshold of the device. Now, when U3 detects a voltage below 2V, the /RESET pin pulls EN to GND, which surpasses that threshold. This allows conduction of Q10A, whose drain is connected to the master reset (/MR) pin of U3. When the /MR pin is pulled low, this keeps /RESET pulled low as well, no matter what happens on VDD. Because Q3 is now always conducting, the /MR pin will be held low, until the SW voltage is power cycled by turning the switch off.

# Main Power Generation

![image](https://github.com/user-attachments/assets/17e583ad-2199-409c-a800-b7eb3ae2f551)

Early on in my tinkering, I was having trouble getting a converter system to start up without it really struggling and drawing a lot of extra current. It haunted me for a long time and actually caused me to shelve the project for a while to work on other things. The thing that was giving me so much issue was that the CPU requires a specific power-on sequence - the core (VDD2, the 2.5V supply) must be powered on first, *then* VDD3 (3.3V supply) can be powered on. If you do it in reverse, the CPU gets very hot and draws a bunch of power. This is what was giving me issues on start-up, because I was generating the 2.5V *from* the 3.3V supply, so it was always applied to the CPU *after* the 3.3V was already up. Reversing the order made it work without issue. The 5V supply is generated last, because the CPU doesn't actually require 5V to run at all; it is only used to interface with Game Boy and Game Boy Color games and power the screen.

The heart of the system is the LTC3527, a dual DC/DC converter that supplies the main 3.3V and 5V rails. The max current you can get out of the first half of the converter (VOUT1 pin) is 800mA, and the max current out of the second half (VOUT2 pin) is 400mA. Since the screen runs on the 5V line, and is by far the heaviest load in the system, I use the higher output converter half for the 5V supply. 

Additionally, to generate a 2.5V supply (VDD2), I run a low-noise LDO (U8) on the 3.3V output of the main converter. The max current I estimated on the 2.5V line was approximately 30mA, so the power drop across the LDO is minimal - only ~24 mW. LDOs are (usually) less efficient than a switch mode power supply, but in my (admittedly early) testing I found that with a SMPS for the 2.5V supply I could hear more audio noise than with an LDO, so the minimal lost power is worth it in my view. (In reality - since my original testing I have done a lot to improve the audio quality in other ways that a 2.5V SMPS might not affect the audio quality as it used to, but at this point in the design I am done messing with things for such minimal gain).

The voltage outputs from U5 are labeled "VOUT3" and "VOUT5" in the schematic and are *not* directly connected to the CPU; instead they are applied in order based on the necessary power sequencing I mentioned earlier. To achieve a smooth startup, I utilize a number of TPS22917 load switches. The general sequence is as follows:

1) The power switch is turned on, pulling the EN net high.
2) EN activates the /SHDN2 pin on U5, which starts up the second converter (VOUT3).
3) Once 3.3V is reached on VOUT3, the PGOOD2 pin releases from GND and the PG3V3 net is pulled high by R13.
4) When PG3V3 goes high, the 2.5V regulator (U8) is enabled, and the VDD2 supply is generated. It is connected directly to the CPU. Afterwards, the PG2V5 net pulls high through R8.
5) PG2V5 activates both the 5V half of the main converter U5 generating VOUT5, as well as activating the load switch U18 to apply the 3.3V output to the CPU on the VDD3 net.
6) When VOUT5 is settled, the PGOOD1 pin on U5 is pulled up and the main CPU /RESET power-on circuitry begins charging.

# Power LED Logic

![image](https://github.com/user-attachments/assets/c3fb373f-a3b2-41e6-a6cf-80421a96d733)

The power LED circuits are powered by the 5V supply, and detect the battery voltage from the SW net. This way, the (admittedly small) voltage drop across PTC1 does not play into the voltage detection. Driving the LEDs from the 5V rail serves as a handy troubleshooting tool - if you're having problems, but the LEDs are on, then you at least have 2.5V, 3.3V, and 5V supplies working properly. 

Both the "low battery detect circuit" and "blinking low power circuit" halves utilize the TPS3840DL20, the same chip used on the bootloop protection circuit above. Again, this chip drives /RESET to GND whenever the voltage on VDD is below 2.0V. When it is larger, the /RESET pin is open collector, and pulled up to VOUT5 by R18 or R66.

For the low battery detection portion, the voltage divider made with R3 and R4 effectively shifts the detection voltage of U10 to 2.3V. For the blinking LED circuit, the detection is shifted to 2.1V for U17. The general flow is pretty straightforward - when the battery voltage (SW) is above 2.3V, /RESET on U10 is pulled high, which turns on Q9A. When this happens, the D1A net is pulled to GND, and this allows DL1 to conduct (the green LED). This *also* pulls the gate of Q9B to GND, which keeps conduction for DL2 off. When the voltage drops below 2.3V, /RESET is pulled to GND, which reverses the state of the LEDs. C68 is added to the gate-source of Q9B to keep the red LED off during power-up (without it, the red LED will flash on momentarily every time the system powers on as C10 charges up). 

The blinking low power LED circuit is similar, but with the lower threshold voltage, and with a 555 timer chip (U14). This chip oscillates the output pin based on the time constant set up between R64 and C44, when active. When the battery voltage is higher than 2.1V, /RESET is high, Q5B is on, and CS on U14 is pulled to GND which keeps the output low. When the output is low, Q5A is off, and DL2 remains on. When the battery voltage drops below 2.1V, the state flips and the 555 timer is activated. The output pin oscillates high and low, which turns on and off Q5A. When Q5A is on, R10 is pulled to GND, and that prevents DL2 from lighting up.

The capacitors C10 and C12 are there to dampen the voltage detection, similar to the bootloop circuit. The TPS3840 does have a built-in 100mV hysteresis, so the RC dampening is not as crucial here as it is for the bootloop circuit (also since we're not latching anything here), but the filter on the blinking LED circuit is heavier. The reason for this is as AAs drain, any load changes will have a larger impact on the output voltage (recall that the load applied to a battery will affect its operating voltage). So it is important to make sure the voltage doesn't shift *too* quickly when the batteries are low, otherwise you might get the power LED to flip between solid red and flashing red whenever, say, the audio is temporarily louder than usual. The graph below is one of the first tests I ran with AA batteries to pick the low power thresholds, and you can see that as the battery life gets low, the slope of the curve gets sharper. This is the reason for the heavier filter with C12.

![image](https://github.com/user-attachments/assets/9fac0f01-2747-45c3-9937-ea12bcc9b1b5)

# Audio

![image](https://github.com/user-attachments/assets/d296a6e0-1fe3-4aff-81eb-51635807e3cd)

During the start-up sequence, the audio power supply is also turned on. PG2V5, the powergood signal from the 2.5V regulator, activates a second 2.5V LDO (U4) used for the audio supply. In normal GBAs (and on the original design), the audio is powered directly from the batteries - this is done to try to provide as low-ripple of supply voltage as possible to avoid audio interference from the converter. However, the audio amplifier I use (LM4853) has a *minimum* operating voltage of 2.4V. Below this, the audio can cut out randomly. Since the AA battery voltage can get as low as 2V, I had to find an alternate source of power for the audio circuit. During testing, I measured that the maximum power draw of the audio circuit is very roughly 100mW (max volume, speaker output, loud audio from Pokemon FireRed intro sequence), agnostic of the input voltage. At 2.5V, this corresponds to ~40mA, which when drawn from the LDO powered from VOUT3 will only generate about ~32mW of power loss. This is obviously not totally ideal, but audio quality was a main goal of this project, and a low noise LDO will provide a more solid supply than the SMPS output of the converter. 

Here's an aside I'd like to mention while I'm writing this. To be completely fair, I have *not* tested the audio quality when powering the amp from VOUT3 since implementing the other methods of cleaning up the audio quality (that I will cover in the next few paragraphs). It may prove that you get good audio quality by powering from VOUT3 with the added benefit of not incurring the minor power losses from the LDO. On the other hand, even if you had the maximum volume blaring out of your speaker at all times and were operating on an Everdrive with the Hispeedido laminated IPS kit's screen brightness turned all the way up, the impact the LDO losses have on the battery life is roughly 15 minutes (compared to the total battery life of ~6.5 hours). So... to me this isn't really worth chasing down.

Moving on.

## Single Point Ground

The other thing of note here in this small screenshot is the net tie. I utilized what's known as a "single point ground" on this board. Very generally, I have two separate ground references on this board - one for the audio, and one for everything else. They are completely separated, except for at the single point - the net tie you see in the schematic. In this screenshot you can see how the audio ground is laid out as a separate region of the board. (Not highlighted is the direct path from the audio ground on the left side to the negative battery terminal, routed away from the rest of the ground path)

![image](https://github.com/user-attachments/assets/a9833ab6-881f-4128-9fd0-ce96593287df)

This grounding scheme has the major benefit of keeping any of the power converter noise and noise incurred by things like the screen kit on a separate ground path from the audio. This way the audio supply voltage can be as "clean" as possible and not be subject to interference from the other parts of the Game Boy. 

This is only *one* part of the overall audio quality improvements, though. Even if your audio supply voltage is solid as a rock, if the audio signal you're receiving isn't, then you'll still hear that noise. And the GBA CPU is powered from the supplies referenced to the more noisy ground path. At first, I didn't think this would be as impactful because the audio coming from the CPU is a PWM signal - it's digital audio that you convert to analog. However, if your digital signal is powered from a noisy power source, that noise is superimposed on top of that digital signal. 

In purely digital systems, that's not usually a problem. But in our case, to get an analog audio output from the digital signal, we have to apply a low pass filter to convert it to intelligible sound. And that low pass filter is going to also pass any audible-range noise that might be superimposed on the signal. When I first did this, even with the single point grounding scheme, I could still hear an approximately 60 Hz hum in the background. It wasn't as loud as a regular modded GBA, but it was noticeable enough that I wanted to tackle it. The 60 Hz hum, I suspect, comes from the CPU as it is still audible without a screen plugged in (some have pointed out to me that is approximately the refresh rate of the screen, so perhaps the CPU is pulling more power for a short period of time, periodically, that's causing a 60 Hz ripple to be induced on the supply).

## Buffering and Filter

In order to further filter out this noise, I simply used a buffer chip, seen here:

![image](https://github.com/user-attachments/assets/59b337d3-128b-433f-8602-714156b1a71d)

LOUT and ROUT are the PWM signals coming from the CPU, and they have the hum from the converter superimposed on top of the real signal. To get rid of this, the buffer (U9) down-converts the "noisy" 3.3V-referenced digital signal to a "clean" 2.5V digital signal, as VAUD is the 2.5V generated from the low-noise LDO shown earlier. This single improvement ended up removing ALL the audible noise to produce crystal-clear audio.

After the buffer, the series capacitor and resistor divider connected to VAUD place the PWM waveform at 1/2*VAUD (1.25V), the center of the range of the op-amp(s), to maximize resolution and avoid distortion near the rails. The rest of the downstream circuitry makes up the low pass filter that converts the digital PWM to an analog audio signal. The topology is a fourth-order Sallen-Key filter, for each the left and right audio. I used this online calculator (www.beis.de/Elektronic/Filter/ActiveLPFilter.html#SallenKey) to design the circuit, with a cutoff frequency of ~16kHz. The filter feeds into the potentiometer VR2, which is the volume wheel, to scale each of the signals for input into the audio amp.

## Audio Amplifier

![image](https://github.com/user-attachments/assets/7003d716-05f7-4435-8e3f-417de311f3c4)

The audio amp I have chosen (and have chosen for every design since the DMGC) is the LM4853. It's one of the only amps I was able to find that has stereo headphone output and mono speaker output. It's extremely straightforward to use - in fact most of this circuit is straight from the datasheet's example circuitry. So there's not much to say, other than changing the ratio of R30/R57 and R31/R56 can change the amplification of the audio output - keep R56 and R57 at 20k, and adjust R30/R31 up for lower max volume, or down for higher max volume. 100k was the sweet spot between being louder than the original GBA, but not too loud that it hurts my ears. Note that the higher the volume, the higher the power draw, which can really impact battery life.

The only deviation from the example schematic in the datasheet is the added series capacitor CP1 to the speaker output, which is something many audio circuits include anyway to remove any DC voltage dissipating power in the speaker (which is only 8 ohms). The datasheet does not have this capacitor, but I found without it, there is a DC voltage across the speaker coil. I'm actually not sure why that is - the datasheet implies it shouldn't be necessary to include it since it's using a BTL (bridge-tied load) topology - but adding the capacitor fixes the issue.

The state of the shutdown pin is decided by the VDD5 supply. When VDD5 is on, Q6 conducts, the shutdown pin is grounded, and the amp is enabled. When VDD5 is off, the logic flips. VDD5 is the output of the load switch with VOUT5 as the input. VDD5 only turns on after the GBA CPU is out of the power-on reset mode, and the VCNT5 pin is pulled low. A bit of foreshadowing, VCNT5 responds to the sleep state of the GBA that some games use. When VCNT5 is high, VDD5 is disconnected from the main 5V and causes the screen (and audio) to shut down to save battery life while sleeping. (This is also why the power LEDs are not powered by VDD5 and instead driven by VOUT5 which is always on.)

# CPU Main Power and Clock

In the schematic, I've split the CPU (U1) up into separate sections depending on their function.

![image](https://github.com/user-attachments/assets/d4f44d3e-ae83-4e61-ab6f-aea436393d1b)

U1H represents the core power of the system. As mentioned, the CPU uses both 2.5V and 3.3V supplies to operate. Each supply has two decoupling capacitors, 0.1uF and 1uF. Originally this was to attempt to reduce the noise on the audio as much as possible, but it might not be as necessary now that I have narrowed down how to get rid of it.

The /RESET input to the CPU controls when it operates. R29 and C30 create an RC filter that ramps up the voltage on /RESET as the capacitor charges up. EM7 is for noise filtering. The line is also connected to the main power page, on the main regulator's first half powergood pin (PGOOD1). When VOUT5 has completed charging up, PGOOD1 is released from GND and C30 is allowed to charge. Because PGOOD1 is the last powergood signal, If ever there is an issue on *any* of the voltage rails (not just VOUT5), PGOOD1 will be pulled down to GND and shut down the CPU.

U1G is the clock section of the CPU. It runs on a 4.194304MHz crystal. The passives connected to the crystal act to stabilize the signal. The values here are taken from the original GBA schematic for use with the original GBA crystal oscillator, but are also compatible with the selected aftermarket crystal in the BOM.

U1I represents the extra pins that don't have any functionality (unless you're a weirdo who likes to mess with that kind of stuff).

# RAM

![image](https://github.com/user-attachments/assets/21a8d0b8-7621-4e33-8a83-9414ae057de8)

The RAM connections are also very straightforward. There's not too much to discuss here, but I would like to mention that as of the time of writing, I was not able to find a *drop-in* replacement part for the RAM that fit on the footprint of the original. So the AGBM-01 requires the use of the original RAM chip. This probably isn't a big deal - if the RAM is dead, then the CPU also has a good chance of being dead being co-located.

There is, however, one part that is newly manufactured I was able to locate that might be a functional replacement: CY62157EV30LL. It's a pin-for-pin replacement, except for pin 17 (MA17, which needs to be grounded or tied to VDD2) and pin 47 (/BYTE, which should be tied to VDD2). There are two problems, one surmountable, another not so much. The easy issue is I am unable to find datasheets for the original RAM chips (or they are not detailed enough), so I don't know if OEM RAM cares what you do to MA17 and /BYTE. They are not connected (NC) on GBAs. You should avoid tying NC pins to any given voltage, unless it's explicitly allowed by the datasheet. We could get around this by just providing solder jumpers. But the more difficult issue is the replacement part is *longer* than the original footprint. I would have included pads for it on the AGBM boards, but it's large enough that it would also interfere with the plastic rim around the screen on the front shell, keeping it from closing properly. Because I had found it to be too large after I had finished routing, I opted to not try it out because it would be quite an undertaking to re-layout that portion of the board. A project for a future revision, perhaps. Maybe a project for you, dear reader!

# Display

![image](https://github.com/user-attachments/assets/288fbc87-50f7-468c-8b3a-2a7735224b0a)

The display connections are fairly straightforward - just connect the same name pins from the CPU to the FFC connector. I won't get into what all of these pins do (because I'm not too well-versed in this myself... yet) but I will point out a few things of note.

## Potentiometer Setting (VR1)

Did you know GBAs have a little dial potentiometer accessible from the back of the system with a screwdriver? It's true! What does this do, you ask? Well... to put it simply, it makes the screen look good (or bad). IPS kits don't use this pot (from what I can find anyway) so if you're using an IPS screen, you probably don't need to fiddle with this. But if you're using one of those ITA kits, you *will* need to include the pot. Otherwise your screen will look, well, bad. You can try adjusting it while testing outside a shell, or you can wait until you've assembled the GBA to mess with it from the back of the shell. The hole is under the sticker, so that might influence when you adjust it ;)

![image](https://github.com/user-attachments/assets/faee161b-9841-4d42-8071-9ed4903d4f82)

*Image from IGN.*

## Sleep Mode

Alright, I'll finally talk about the sleep mode logic. On some GBA games (like the very aptly-named Super Mario Advance 4: Super Mario Bros. 3) you can put the Game Boy in a sleep mode where the audio and screen turns off in order to save battery life. I mention this earlier in the audio section. Sleep mode is controlled *in software*, triggered by the game, and is mirrored on pin R10 (VCNT5). During normal gameplay, VCNT5 is low, and when sleep mode is selected, it goes to 3.3V.

The net /VCNT5 is the logical inverse of VCNT5 - when VCNT5 is low, the gate-source voltage of Q8 is zero, so /VCNT5 is high, and vice versa. U12, the load switch that is used in earlier sections, turns the VSHD net on and off (referenced to 3.3V supply) that goes to the display. VSHD is turned on when /VCNT5 is high, and vice versa. /VCNT5 also controls the load switch that turns on or off the VDD5 net, as shown earlier:

![image](https://github.com/user-attachments/assets/07bf63ec-135e-4e8f-84e3-7b5c241bb6ae)

When VDD5 is shut off, the audio amp is shut down (via Q6 connected to the SHUTDOWN pin), and also the screen turns off as power is removed. The actual 5V supply is *not* turned off, however, as VOUT5 is still powered on. As mentioned previously, VOUT5 supplies power to the power LEDs so they stay on even when in sleep mode (as is done on the original GBA).

# Cartridge Connector

The wiring on the cart connector is pulled from the original GBA schematic.

![image](https://github.com/user-attachments/assets/3a3fad16-b048-4708-8265-1357d72b1dda)

There's not a lot to cover here, it's pretty straightforward. The various series resistors are (likely) for reducing ringing on the data lines, and the other resistors are pull-ups. R5 is a pull-down resistor for the IN35 pin, which is how the CPU detects if there's a regular Game Boy cartridge or Game Boy Advance cartridge in the slot. There's a switch inside the cart connector, which is represented by the top-half of the symbol. When a GBA cart is inserted in the slot, the switch is not actuated. This applies VDD3 to the VDD35 net, meaning the cart operates at 3.3V. Also, R5 pulls IN35 down, signaling to the CPU that a GBA game is being played. When a DMG/GBC cart is inserted in the slot, the cartridge shell activates the internal switch on the connector, and it redirects VDD5 to the VDD35 net which causes the cart to operate at the proper 5V. It also connects VDD3 to the IN35 pin which tells the CPU a DMG/GBC game is being played.

# Link Port

![image](https://github.com/user-attachments/assets/ef068fd1-4539-4e81-8e76-e2383124c797)

The link port is also straightforward. All of the components are for noise filtering. EM1 and EM2 are common mode filters that may or may not be actually required for operation. If they are out of stock, for whatever reason, you can short circuit them (I added the SCK test point for easier access to that net). Not much else notable to say.

# Buttons

Finally, the buttons.

![image](https://github.com/user-attachments/assets/0c6a4aa8-2232-4435-95b4-13103fe694bd)

The only notable thing here is the extra capacitors everywhere. The original GBA had only a 0.01uF cap on the up button input. This was, as postulated by gekkio, to be for noise filtering since the main switching converter was located on the opposite side of the board to the up button. Now, with a modern SMPS as I have on this system, the noise induced on the input lines is much smaller. But it doesn't hurt to add them just in case there are any input glitches - though you could probably get away without them.

## Hotkey Combinations

I added one fun little addition to the AGBM - configurable hotkey combinations. The overall logic is make four different button combos to activate features as defined by the user: L+R+Start, and A, B, Select, or Up.

![image](https://github.com/user-attachments/assets/a6347cb0-a867-4f2e-b834-79d7853fe5c4)

By default, the L+R+ST+Up combination goes to the /RESET line on the CPU. Triggering the button combo will cause a soft reset on the system. This function is enabled by adding a solder bridge to JP1.

For the L+R+ST+SEL combination, the test point TP12 is pulled to GND when activated, and pulled up to VDD3 when not. This causes TP12 to act the same as any regular button input would - which means you can connect it to external mods that have space for a user to solder a wire to one of the button test points. For example, if you wanted to install the GBAccelerator mod to control the clock, you could substitute TP12 as one (or all) of the inputs for controlling the clock speed, so instead of pressing three buttons to activate the change it would take up to six. I don't think many people will *use* TP12 for this, but it also leaves room for other creative people to make some piggyback mods if they wanted.

The L+R+ST+A and L+R+ST+B combinations can be configured in two different ways, depending on what components you choose for Z57, Z58, Z70, and Z71.

![image](https://github.com/user-attachments/assets/fd9a4182-c3aa-4bd9-a7dc-c4b044f5d0e2)

If you want either/both of the combinations to act like TP12, where they mimic a button input, then solder the 100k resistor in for Z70/Z71, and short circuit Z57/Z58 with a solder joint or a 0 ohm resistor (jumper).

However, if you want the combinations to act like a touch input for a screen kit, then solder in the designated capacitor values in the Z component footprints. Then, on TP10 and/or TP11/TP31, solder a wire from that point to the conductive touch pad on the screen kit. Some screen kits have specific test points on the ribbon for this. As long as you make electrical contact to the touch input, you can cut off any vestigial connection.

Please note that this is *not* foolproof. On the Hispeedido Laminated IPS kit I purchased, only the brightness touch input worked with the hotkey circuit. The color palette swapping touch input did *not* work. I don't know why this is; I tried switching the hotkey combinations between the two, I tried routing the wires differently, I even checked it out on an oscilloscope to see if they were behaving differently, but nothing seemed to make it work for me. Since documentation for the kits doesn't really exist, I can't troubleshoot much past that. Maybe my kit was just finicky.