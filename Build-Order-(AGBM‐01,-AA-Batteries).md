# Step 1: input voltage

<img width="2364" height="1308" alt="image" src="https://github.com/user-attachments/assets/05039542-5895-48db-bd88-79d73da125a8" />
<img width="2364" height="1308" alt="image" src="https://github.com/user-attachments/assets/c88311ca-015c-4b2a-b7e8-cae06c405fe9" />

SW1
U3
R9
C1
R11
Q10
Q1
Q3
R12
R15
R16
R17
R24
F1
D1

## Test 1

test

# Step 2: 3.3V rail, set up for 5V

<img width="2364" height="1308" alt="image" src="https://github.com/user-attachments/assets/4a9c4f8d-1328-48ac-b129-93bad6d0923b" />
<img width="2364" height="1308" alt="image" src="https://github.com/user-attachments/assets/00e94ddc-7fb8-45e8-b343-f7fef66b2edd" />


U5
C42
R23
R55
R13
C41
L2
L1
C37
C40
R21
R22
C21
R29
C30

## Test 2:

Measure VOUT3 to GND

# Step 3: 2.5V rail

C2
U8
C60
R8
C79
C80
C81
U18

## Test 3

Measure VDD2 to GND
Measure VDD3 to GND
Measure VOUT5 to GND

# Step 4: 5V rail

U10
R3
R4
C10
R18
Q9
DL1
DL2
R25
R10
C68

## Test 4:

check LEDs
Short C1 to make sure power shuts off

# Step 4b: blinking red LED

R58
R63
C12
U17
R66
Q5
R65
U14
C72
R64
C44

## Test 4b

Blinking red light

# Step 5: final power staging

U11
C61
C65
C66
C9
U9
C67
R7

## Test 5

Measure VDD5, VAUD

# Step 6: LCD connector for ease of assembly

P2
VSHD Pullup

# Step 7: CPU and RAM

U1
R5
C3
C4
R1
R41
X1
EM7
C45
C47
C52
C53
C46
C48
C15
C16
C51
C6
C34
C50
C49
C5
R36
U2
C8

## Test 7

Screen test!

# Step 8: Audio

U7
R25
R45
R46
R42
R47
C26
C24
R34
R48
C27
C28
C36
C29
R49
R50
R51
R52
C31
C32
R53
R54
C33
C35
C56
C55
R30
R31
R57
R56
C54
C38
R14
R37
Q6
CP1
CP2
CP3
R19
R20
SP1
P3
VR2

## Test 8

Listen for ding

# Step 9: Cartridge connector components

C7
R38
R39
R40
R2
R6
P1

## Test 9

Cart tests - test ROMS!

# Step 10: the rest

C11
C13
C14
Q8
U12
C69
EM1
EM2
R17
EM3
C20
C19
C18
RA1
R35
R43
R44
C63
C64
U15
U16
Q2
Q7
C43
C39
C62
C76
C74
C75
C78
C77
JP1
P4
C57
C58
C70
C71

## Test 10