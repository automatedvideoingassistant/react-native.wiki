# AVA Device API
This document outlines the move protocol for the AVA device.

Each command param accepts 8 bits. You can send the decimal/hexadecimal to AVA as referenced in the Usage Example sections in each scenario below. This will move the motor according to the scenario

## Stop Rotation:
Rotation stop function is used to stop the movement of the motor

**Command structure:**

{Command head(32), Function ID(0), XOR hash}

**Usage Examples:**

Decimal: [32, 0, 32]

Hexadecimal: [0x20, 0x00, 0x20]

## Clockwise rotation:
Motor rotation to clockwise direction

**Command structure:**

{Command head(32), Function ID(1), Speed(1-255), Angle(A), Angle(B), Delay(1-255 seconds), XOR hash}

**Usage Examples:**

Decimal: [32, 1, 3, 0, 0, 0, 34]

Hexadecimal: [0x20, 0x01, 0x03, 0x00, 0x00, 0x00, 0x22]

## Counterclockwise rotation:
Motor rotation to counterclockwise direction

**Command structure:**

{Command head(32), Function ID(2), Speed(1-255), Angle(A), Angle(B), Delay(1-255 seconds), XOR hash}

**Usage Examples:**

Decimal: [32, 2, 3, 0, 0, 0, 33]

Hexadecimal: [0x20, 0x02, 0x03, 0x00, 0x00, 0x00, 0x21]

## Double speed clockwise rotation:
The speed is a double byte speed Max. 11520 means 24 hours per full rotation.

**Command structure:**

{Command head(32), Function ID(41), Speed(A), Speed(B), Angle(A), Angle(B), XOR hash}

Angle = Angle(A) * 256 + Angle(B)

Speed = Speed(A) * 256 + Speed(B)

**Usage Examples:**

Decimal: [32, 65, 3, 1, 1, 4, 102]

Hexadecimal: [0x20, 0x41, 0x03, 0x01, 0x01, 0x04, 0x66]

## Double speed counterclockwise rotation:
The speed is a double byte speed Max. 11520 means 24 hours per full rotation.

**Command structure:**

{Command head(32), Function ID(42), Speed(A), Speed(B), Angle(A), Angle(B), XOR hash}

Angle = Angle(A) * 256 + Angle(B)

Speed = Speed(A) * 256 + Speed(B)

**Usage Example:**

Decimal: [32, 66, 3, 1, 1, 4, 101]

Hexadecimal: [0x20, 0x42, 0x03, 0x01, 0x01, 0x04, 0x65]

## Clockwise X degree rotation with return movement:
Motor rotation to clockwise X degree

**Command structure:**

{Command head(32), Function ID(3), Speed(1-255), Angle(A), Angle(B), Delay(1-255 seconds), XOR hash}

Angle = Angle(A) * 256 + Angle(B)

Angle range 0-3600

**Usage Example:**

Decimal: [32, 3, 3, 1, 4, 0, 37]

Hexadecimal: [0x20, 0x03, 0x03, 0x01, 0x04, 0x00, 0x25]

## Counterclockwise X degree rotation with return movement:
Motor rotation to counterclockwise X degree

**Command structure:**

{Command head(32), Function ID(4), Speed(1-255), Angle(A), Angle(B), Delay(1-255 seconds), XOR hash}

Angle = Angle(A) * 256 + Angle(B)

Angle range 0-3600

**Usage Example:**

Decimal: [32, 4, 3, 1, 4, 0, 34]

Hexadecimal: [0x20, 0x04, 0x03, 0x01, 0x04, 0x00, 0x22]

## Delay X sec and clockwise move:
Motor rotation to clockwise direction and delay X sec

**Command structure:**

{Command head(32), Function ID(5), Speed(1-255), Angle(A), Angle(B), Delay(1-255 seconds), XOR hash}

Angle = Angle(A) * 256 + Angle(B)

Angle range 0-3600

**Usage Example:**

Decimal: [32, 5, 3, 1, 255, 10, 210]

Hexadecimal: [0x20, 0x05, 0x03, 0x01, 0xff, 0x0a, 0xD2]

## Delay X sec and counterclockwise move:
Motor rotation to couterclockwise direction and delay X sec

**Command structure:**

{Command head(32), Function ID(6), Speed(1-255), Angle(A), Angle(B), Delay(1-255 seconds), XOR hash}

Angle = Angle(A) * 256 + Angle(B)

Angle range 0-3600

**Usage Example:**

Decimal: [32, 6, 3, 1, 255, 10, 209]

Hexadecimal: [0x20, 0x06, 0x03, 0x01, 0xff, 0x0a, 0xD1]

## Battery level:
Battery level query

**Command structure:**

{Command head(32), Function ID(255), XOR hash}

**Usage Example:**

Decimal: [32, 255, 223]

Hexadecimal: [0x20, 0xFF, 0xDF]

**Response:**

Hexadecimal: [0x20, 0x0D, 0-100, 0x00, 0x00, 0x00, XOR hash]

## Green led control:
Turn on/off green led

**Command structure:**

{Command head(32), Function ID(54), Action(0-1), XOR hash}

0: Led turn off

1: Led turn on

**Usage Example:**

Decimal: [32, 54, 1, 23]

Hexadecimal: [0x20, 0x36, 0x01, 0x17]

## Once green led blinking:
**Example Usage:**

Decimal: [32, 52, 20]

Hexadecimal: [0x20, 0x34, 0x14]

## Custom IR remote speeds:
Set custom speeds 1-16 to IR remote.

The speed is a double byte speed Max. 11520 means 24 hours per full rotation.

**Command structure:**

{Command head(32), Function ID(242), Speed A1, Speed B1, ..., Speed A16, Speed B16, XOR hash}

Speed 1-16 = Speed A(X) * 256 + Speed B(X)

**Usage Example:**

Decimal: [32, 242, 0, 2, 0, 2, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 0, 3, 210]

Hexadecimal: [0x20, 0xF2, 0x00, 0x02, 0x00, 0x02, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0x00, 0x03, 0xd2]

## Reset IR remote speeds:
Set default speeds 1-16 to IR remote

**Command structure:**

{Command head(32), Function ID(241), XOR hash}

**Usage Example:**

Decimal: [32, 241, 209]

Hexadecimal: [0x20, 0xf1, 0xd1]

## Auto tracking:
Auto tracking of an object with specified parameters

**Command structure:**

{Command head(32), Function ID(243), Sensitivity(1-Super Slow,2-Slow,3-Medium,4-Fast,5-Super Fast), Direction(Right:0,Left:1), Middle width(Default:8), Screen width, Screen height, Detected object X axis, XOR hash}

Middle width = Screen width * A / 100

Screen width, Screen height, Detected object X axis = A * 100 + B

0 <= A, B <= 255

**Usage Example:**

Decimal: [32, 243, 3, 0, 8, 3, 60, 6, 92, 0, 48, 141]

Hexadecimal: [0x20, 0xF3, 0x03, 0x00, 0x08, 0x03, 0x3C, 0x06, 0x5C, 0x00, 0x30, 0x8D]

## Auto tracking coefficent:
Set auto tracking coefficent PID and angle speed range

**Command structure:**

{Command head(32), Function ID(244), Parameter(0:Use default), XOR hash}

{Command head(32), Function ID(244), Parameter(1:Set new coefficents), Super Slow lower index, Super Slow upper index,P,I,D, Slow sensetivity lower index, Slow sensetivity upper index, P, I, D, Normal sensetivity lower index, Normal sensetivity upper index, P, I, D, Fast sensetivity lower index, Fast sensetivity upper index, P, I, D, Super Fast sensetivity lower index, Super Fast sensetivity uppper index, P, I, D, XOR hash}

{Command head(32), Function ID(244), Parameter(2: Set speed ranges for sensetivities), Sensetivity(1:Super Slow, 2: Slow, 3: Medium, 4: Fast, 5: Super Fast), Lower index, Upper index, XOR hash}

{Command head(32), Function ID(244), Parameter(3: Set PIDs for sensetivities),Sensetivity(1:Super Slow, 2: Slow, 3: Medium, 4: Fast, 5: Super Fast), P, I, D, XOR hash}

Lower, upper index range: 0-100

P,I,D = ((A * 256)+B)/100

**Usage Example:**

Decimal: [32, 244, 1, 1, 20, 0, 40, 0, 8, 0, 36, 1, 20, 0, 40, 0, 8, 0, 36, 1, 20, 0, 40, 0, 8, 0, 36, 1, 20, 0, 40, 0, 8, 0, 36, 1, 20, 0, 40, 0, 8, 0, 36, 196]

Hexadecimal: [0x20, 0xf4, 0x01,0x01, 0x14, 0x00, 0x28, 0x00, 0x08, 0x00, 0x24, 0x01, 0x14, 0x00, 0x28, 0x00, 0x08, 0x00, 0x24, 0x01, 0x14, 0x00, 0x28, 0x00, 0x08, 0x00, 0x24, 0x01, 0x14, 0x00, 0x28, 0x00, 0x08, 0x00, 0x24, 0x01, 0x14, 0x00, 0x28, 0x00, 0x08, 0x00, 0x24, 0xC4]

## Firmware version:
Firmware version query

**Command structure:**

{Command head(32), Function ID(8), XOR hash}

**Usage Example:**

Decimal: [32, 8, 40]

Hexadecimal: [0x20, 0x08, 0x28]

Response:

Hexadecimal: [0x20, 0x08, 0x01, 0x00, 0x00, 0x00, XOR hash]

## Current position of motor:
Get current position of motor

**Command structure:**

{Command head(32), Function ID(9), XOR hash}

**Usage Example:**

Decimal: [32, 9, 41]

Hexadecimal: [0x20, 0x09, 0x29]

## Response:

Hexadecimal: [0x20, 0x09, Speed, Angle(A), Angle(B), 0x00, XOR hash]

## Serial number:
Get serial number

**Command structure:**

{Command head(32), Function ID(12), XOR hash}

**Usage Example:**

Decimal: [32, 12, 44]

Hexadecimal: [0x20, 0x0c, 0x2c]

**Response:**

Decimal: [32, 12, X.., XOR hash]

Hexadecimal: [0x20, 0x0c, X.., XOR hash]

## Events:
Low battery event: [0x20, 0x0f, battery level, 0x00, 0x00, 0x00, XOR hash]

Note: Battery level less than 5% will active report once.

Error event: [0x20, 0x10, 0x00, 0x00, 0x00, 0x00, XOR hash]

Active position event: [0x20, 0x11, Speed(A), Speed(B), Angle(A), Angle(B), XOR hash]

## IR Remote events:
Zoom In: [32, 52, 0, 255, 64, 191, 20]

Zoom Out: [32, 52, 0, 255, 25, 230, 20]

Take Photo: [32, 52, 0, 255, 12, 243, 20]

AI Toggle: [32, 52, 0, 255, 24, 231, 20]

Video Record: [32, 52, 0, 255, 94, 161, 20]
