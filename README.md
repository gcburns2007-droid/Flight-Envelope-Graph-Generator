# Read Me for Flight Envelope Graph Generator
# Project Overview

## Purpose

The purpose of this project is to give the user a general idea of what the flight envelope of their desired aircraft would be. This generator uses the following standards [Load Factor Standards](http://https://www.risingup.com/fars/info/part23-337-FAR.shtml "Load Factor Standards"). This is to ensure that the generalization is as safe as an amateur flight envelope generator can get.

## Status
### [Unreleased]

## Creator: G. Burns

### Created: 4/13/2026
### Last Edited: 5/2/2026
### IMPORTANT INFORMATION!
To *successfully* use this program you will need to know the following about your aircraft:
* Max Positive Load Factor
* Minimum Positive Load Factor
* Design Maneuvering Speed
* Design Max Cruise Speed
* Design Dive Speed
* Stall Speed
* Gust @ Cruise Speed
* Gust @ Max Speed

This is required to ensure that all of the necessary components of a flight envelope are graph generator accurately.

This project is up to date with the current MATLAB Version (MATLAB R2025b)

# Installation
This project requires the latest version of MATLAB (MATLAB R2025b) and can run through the desktop app or MATLAB.online. In order to ensure the program is up to date, give at least 72 hours from the newest update of MATLAB to try and run this code.

To run it, you will first need to download the 'flight_envelope_grapher.mlsx' file to your computer.

# How To Use
Once the program has been downloaded, click the triangle start button.

You will be prompted to choose which type of "General Aviation" aircraft you want to generate the envelope for. (It is important to select the correct one as the Federal Aviation Administration holds different standards for each type of aircraft.)

The next section of prompts asks for the 'Max Positive Load Factor' and the 'Minimum Positive Load Factor'. If the code determines that the inputted load factors are *outside* the range of acceptable load factors for a certain type of aircraft, the program will end.

If the load factors were deemed safe, you will then be required to input the known airspeeds. 

From there, you will be prompted for the gust speeds (if you do not wish to plot the gust lines, simply input 0 for both prompts.)

### Run Examples

If you want to run this code with established real world aircrafts, an Excel Workbook is included within the projects zipfile.




### Outputs

There are two different outputs that you will get from this program;
* FlightEnvelope.log
(Contains the user inputted aircraft information)
* FlightEnvelope.png
(An image file of the MATLAB figure)

These are both saved to 'C:\FlightEnvelopeProject\Output Files' folder. 
# FAQ
"*Why is my code not going pass the load factor inputs?*"

This is usually because you are inputting load factors that are unsafe for the type of aircraft. The standards that this program uses are as follows:
- General Aviation-Normal - Min: 2.5 / Max: 3.8
- General Aviation-Utility - Min: 4.4
- General Aviation-Aerobatic - Min. 6.0

"*What if I do not know some of my variables?*"

Unfortunately this generator only works with all of the priorly listed variables.

"*Why can't I find my outputs?*"

Try looking in the file for the project.

## License

MIT License

Copyright (c) 2026 G. Burns

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.