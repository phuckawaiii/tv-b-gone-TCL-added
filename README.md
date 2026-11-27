# tv-b-gone-TCL-added esp32 c3
code tv b gone chơi luôn TCL(base on code maltman23)
IR LED connected to digital output pin 2 through an NPN (2N3904) digital current amplifier:
-- Emitter to GND
-- Base through a 1K resistor to digital output pin 2
-- Collector to 47 Ohm resistor to IR LED to +3.3V (LED Anode to +3.3V)
Visible LED connected to digital output pin 13 to ground through 1K resistor
NA pushbutton attached between digital input pin 10 and GND (with 10K pullup resistor):
-- pullup resistor: use internal 10K resistor (connected from digital input pin 10 to 3.3V)
EU pushbutton attached between digital input pin 9 and GND (with 10K pullup resistor):
-- pullup resistor: use internal 10K resistor (connected from digital input pin 9 to 3.3V)
