
# Rock-Paper-Scissors Digital Logic Game

## Al-Naji University
College of Engineering  
Cybersecurity Engineering Department

**Course:** Digital Systems Design (CECSE2103)  
**Semester:** Three — 2026  
**Student:** Ahmed Ziyad  
**Supervised by:** Dr. Ali Mohammed Jassim Al-Bayaty

---

## Live Game

[Play Rock-Paper-Scissors](https://ahmed-web229.github.io/rock-paper-scissors-digital-logic/)

## Project Overview

An interactive web-based implementation of a
Rock-Paper-Scissors game using combinational logic.

The system uses four binary inputs and four digital
outputs to determine the result of each round.

## Binary Encoding

| Binary | Selection |
|--------|-----------|
| 00 | Rock |
| 01 | Paper |
| 10 | Scissors |
| 11 | Invalid |

## Digital Inputs

- A, B: Player 1
- C, D: Player 2

## Digital Outputs

| Output | Function | LED Color |
|--------|----------|-----------|
| Y1 | Player 1 Wins | Green |
| Y2 | Player 2 Wins | Green |
| Y3 | Draw | Yellow |
| Y4 | Invalid Input | Red |

## Boolean Expressions

- Y1 = A'B'CD' + A'BC'D' + AB'C'D
- Y2 = (Y1 + Y3 + Y4)'
- Y3 = (A XNOR C)(B XNOR D)Y4'
- Y4 = AB + CD

## Logic Circuit Diagram

![Logic Circuit](assets/circuit.png)

## Features

- Interactive two-player game
- Binary input representation
- Real-time digital outputs
- LED result indicators
- Invalid input detection
- Responsive landscape layout
- Light and dark modes

## Technologies

- HTML5
- CSS3
- JavaScript
- Boolean Algebra
- Combinational Logic
- GitHub Pages

## Implementation

The game implements Boolean expressions in
JavaScript to demonstrate combinational logic.

No FPGA board or physical electronic components
are required for this web-based implementation.

---

Designed by Ahmed Ziyad  
Al-Naji University — Academic Project 2026
