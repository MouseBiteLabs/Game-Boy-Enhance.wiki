This is the order I would recommend building the AGBM-11. Because Lithium-ion batteries are generally dangerous, **verifying you have built the board correctly is mandatory for safety purposes**. This will also make troubleshooting MUCH EASIER! If you ask me why your AGBM is not working, my very first question will be "did you follow the build guide." If the answer is no, I will direct you here (hello and welcome to anyone directed here in this manner).

Required equipment:
- Multimeter 
- Power source (the USB port is convenient to use)

Notes:
- Remember to disconnect the power from the board while you're soldering! You can blow a fuse if you don't.
- For each step, if you encounter problems, the very first troubleshooting things you should do is **check your soldering** and **check component orientations** (if it has an orientation). Also, make sure you actually put all of the marked parts on the board.
- If you have success on one step, but after the next step you encounter issues, then you can be fairly confident it was one of the new parts you put on (or failed to put on properly) that's the culprit.

# Step 0: Protect the Button Contacts

Before starting, I recommend taping off the eight contacts for the D-pad, A, B, Start, and Select button contacts. Use kapton tape to keep solder off of the pads. (This isn't extremely necessary if you are adding tactile buttons instead, but still.)

# Step 1: Lithium-Ion Battery Management

The first and most important step for this board is making sure you've set up the lithium-ion battery management circuitry correctly.

* C22, C23, C59
* D2, D3
* DL3
* F1, F2
* J1
* P5
* PTC1
* Q4
* R26, R27, R28, R32, R33, R59, R60, R61, R62
* U4, U13

![image](https://github.com/user-attachments/assets/8fb3badb-6c52-4c84-a44e-b9fe120f1997)
![image](https://github.com/user-attachments/assets/79328f86-568d-4da3-a3b0-ed9e0f32d800)

# Test 1: Battery Checks

Test

# Step 2: Input Voltage Set-up
* C1
* R9, R11, R12, R15, R16, R17
* Q1, Q3, Q10
* SW1
* U3

![image](https://github.com/user-attachments/assets/0eb93d0b-5918-40de-af73-4bef23d365e0)
![image](https://github.com/user-attachments/assets/dba9f85d-ac54-40f7-8ac4-5813ef69b3f9)

# Test 2: Checking Undervolt Lockout

If you have a multimeter, you might want to test this out just to make sure all the parts were correct (I have accidentally switched Q1 and Q3 more times than I care to admit)

- Apply power to the BT terminals with SW1 off. Check these voltages:
   - VCC to GND: input voltage
   - SW to GND: 0V
- Turn switch on, check this voltage:
   - SW to GND: input voltage
- Momentarily short circuit the terminals on C1 without turning the switch off. Check this voltage:
   - SW to GND: 0V

If SW doesn't drop to 0V and stay there when you short C1, make sure you're actually shorting C1 with a good connection. If it still doesn't work, then at least you only have a few parts to check out. If you don't put the correct parts on for Q1 or Q3, then you it won't work. Some 2N3904 and 2N3906 chips come with different pinouts than others, so make sure you purchased the correct ones. If you have your own, check the datasheets.

# Step 3: VDD2 Generation

Once you've got the input voltage set up, it's time to start making the regulated supplies. The first one to generate is the 2.5V supply - without it, the CPU will get very angry at you. 

* C2, C60
* R8, R24
* U8

![image](https://github.com/user-attachments/assets/08fb4bb6-e051-4553-9356-ae41b97d0ba0)
![image](https://github.com/user-attachments/assets/19def75f-b612-4e58-ad47-96dc6a5af6a6)

# Test 3: 2.5V Output

Connect the power, turn the power switch on, and check that the voltage from VDD2 to GND measures 2.5V.

# Step 4: Main Converter

This is another QFN part that's somewhat tricky to solder. For soldering this chip, I usually use a hot plate, but hot air can also be used. *Do not attempt to hand solder this part - it will not work. This is not a challenge. You cannot do it and safely attach it to the board.*

* C21, C37, C40, C41, C42
* R13, R21, R22, R23, R55
* L1, L2
* U5

![image](https://github.com/user-attachments/assets/905e6e28-bb60-4ced-8cd7-fdc25142fdf7)
![image](https://github.com/user-attachments/assets/9101e1d8-b230-4f77-bbab-b54fcca29bf9)

# Test 4: 3.3V and 5V Output

Connect the power, turn the power switch on, and check the following voltages:

- VDD3 to GND: 3.3V
- VOUT5 to GND: 5V

# Step 5: Voltage Gates, Power LEDs

Now we will add the rest of the power management, and the power LEDs! At this point since you've been checking the voltages as you go, you should already have all the correct voltages for the power supplies! So if the LEDs don't turn on... good luck figuring out why.

* C10, C30, C61, C65, C69, C72, C73
* D5
* DL1, DL2
* Q8, Q9
* R3, R4, R7, R10, R18, R25, R29
* U10, U11, U12, U17

![image](https://github.com/user-attachments/assets/421862dd-f1ab-40bb-88c7-286292eb411a)
![image](https://github.com/user-attachments/assets/e00ac50a-3026-4e85-9b80-e68d4f5dc857)

# Test 5: Voltage Outputs

Test

# Step 7: Audio Circuitry
 
* C9, C24, C25, C26, C27, C29, C31, C32, C33, C35, C36, C38, C44, C54, C55, C56, C66, C67
* CP4, CP5, CP6
* EM4, EM5, EM6
* Q6
* R14, R19, R20, R30, R31, R34, R37, R42, R45, R46, R47, R48, R49, R50, R51, R52, R53, R54, R56, R57
* U6, U7, U9

![image](https://github.com/user-attachments/assets/0e630e05-d554-4002-937b-e8cb7fa70f96)
![image](https://github.com/user-attachments/assets/12beb665-3223-4a02-ae4d-9917e57e2177)

# Test 7: Audio Test

Test

# Step 8: CPU, RAM

![image](https://github.com/user-attachments/assets/85481361-8456-4a32-93f2-7f222e4e9ad2)
![image](https://github.com/user-attachments/assets/5de6a5ea-79d9-436c-b751-02ccea3d7e3c)

* C3, C4, C5, C6, C8, C15, C16, C34, C45, C46, C47, C48, C49, C50, C51, C52, C53
* EM7
* R1, R41
* U1, U2
* X1

# Test 8: Audio Ding Test

Test

# Step 9: Display

![image](https://github.com/user-attachments/assets/48d6c3e2-0f14-40ba-9131-328db4b2154f)
![image](https://github.com/user-attachments/assets/6727bf72-b613-491f-8ea5-534744cd3dbf)

* C11, C13, C14
* P2
* R36