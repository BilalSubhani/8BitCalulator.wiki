# 8-Bit Calculator using 8051 Microcontroller

## Introduction

This project implements an 8-bit calculator using the 8051 microcontroller, focusing on two main functionalities: elementary math operations and base conversions. The calculator is designed to operate with user inputs via a 4x3 keypad and display outputs on a 16x2 LCD screen. It was developed using assembly language in Keil software and simulated using Proteus.

## Features

### Elementary Math Operations

To initiate this mode, the user enters the `#` opcode followed by two 8-bit numbers via the keypad. Supported operations and their respective opcodes:

- `#*` for addition
- `##` for subtraction
- `**` for multiplication
- `*#` for division

Results are displayed on the LCD screen in ASCII format.

### Base Conversion

Accessed by entering the `*` opcode, this mode converts numbers between different bases. Conversion options include:

- `**` Binary to Decimal
- `*#` Decimal to Binary
- `#` Binary to Hexadecimal

Converted results are shown on the LCD screen.

## Implementation Details

- **Keypad Interfacing:** Utilized P2.0-3 and P3.0-2 ports for input.
- **Elementary Math Operations:**
  - Each operation (addition, subtraction, multiplication, division) implemented separately using 8051 instructions (`ADD`, `SUBB`, `MUL`, `DIV`).
  - Handling of signed numbers and carry flags for correct operation results.
- **Base Conversion:**
  - Implemented in three parts:
    - **Decimal to Binary:** Serialized conversion using `RLC` instruction.
    - **Binary to Decimal:** Iterative subtraction of powers of 2 for conversion.
    - **Binary to Hexadecimal:** Conversion via intermediate decimal form, then split into nibbles.

## Project Structure

- **Input Handling:** Managed through keypad interfacing, comparing input values at each row.
- **LCD Display:** Outputs formatted results in ASCII characters, with appropriate delays for visibility.
- **Error Handling:** Ensured correct results within the 8-bit limit (0-255).

## Circuit

![image](https://github.com/BilalSubhani/8BitCalulator/assets/139504369/a537ed45-552e-47a7-9eb0-bfea1d6bd5b0)

## Proteus Simulation

### Elementary Math

![image](https://github.com/BilalSubhani/8BitCalulator/assets/139504369/3055af39-5ae1-428a-9755-286e22737354)

![image](https://github.com/BilalSubhani/8BitCalulator/assets/139504369/874bdf51-7c36-41c5-8f83-b7cac1977103)

### Base Conversion

![image](https://github.com/BilalSubhani/8BitCalulator/assets/139504369/5a41abeb-13a3-4e1f-a1eb-e1ba899e743f)

![image](https://github.com/BilalSubhani/8BitCalulator/assets/139504369/f4d2bd4a-00fe-4211-8f61-d2b94c73ed42)


## Conclusion

This project demonstrates the use of the 8051 microcontroller for building a versatile 8-bit calculator capable of basic arithmetic operations and base conversions. It leverages assembly language programming to maximize control and efficiency on embedded systems.
