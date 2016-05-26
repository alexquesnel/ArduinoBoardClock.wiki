# Team

Composed of Bryan Catudal, Matthias Lee Poy-Paxman, and Alexandre Quesnel

Computer Programming 4-1, 2015-2016 LHS

# Project Proposal

## Summary:
 
Our goal is to create a binary clock using multiple breadboards and two Arduino Unos. 

### Primary Objective:

#### Step 1: 

A first Arduino Uno implements code to a first and second breadboard. 

On the first breadboard, 4 blinking LEDs show seconds 1-10. Three other blinking LEDs, situated on top of these first four, show 10, 20, 30, 40, 50, and 60 second intervals. 

On the second breadboard, four LED's are displaying minutes 1-10, with three more LED's, situated on top of these four, showing 10, 20, 30, 40, 50 and 60 minute intervals.

#### Step 2:

We have successfully connected a second Arduino Uno and a third breadboard: 

- This new Arduino Uno is connected to the first Arduino Uno using separate Arduino wires (i.e. ground).
- It is powered using a second USB cable. 
- This new Arduino Uno implements code to the second and third breadboards.

On the third breadboard, four LED's will be used to show hours 1-8. Two more LED's, on top of these four, will show either 10 or 20 hours. 

This mimics a French-style hour system, where 13 hours means 1:00 PM, and so on.

### Upcoming Goal:

We would like to be able to display the days and month on a 4 Digital Tube monitor. This is yet to be accomplished. 
Furthermore, we would like to have the entire circuit be powered by one ardiuno. We would like to modify the amount of nested if statements and make it a case statement in the second arduino. 
