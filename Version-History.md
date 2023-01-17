# Past Version

<details>

<summary>Version 1.1</summary>

## Version 1.1

Version 1.1 is the initial version of this kit.

</details>

# Proposed Changes

Version 1.2 will likely be the first publicly-available version of the kit, implementing a number of changes and improvements;
* Consider swapping to 1206 components, easier for first-time SMD solderers to assemble
* Remove the SOT23-5 voltage regulator (testing found it too difficult to solder), also removes the need for logic-level shifting
* Remove the reverse-polarity MOSFET from the power input to reduce the part count
* Switch to easier-to-solder SMD LEDs
    * Potentially integrated WS2812-style LEDs to also eliminate the need for the external packaged drivers
* Consider moving the LEDs to the opposite side of the board for a cleaner look/design (will require taller feet for the potentiometers to clear)
* Silkscreen passive component values for easier assembly
* Designate position for JLCPCB identification number
* Replace the calibration pot for the noise-activated system with something easier to solder
* Expand board layout for easier assembly
* Consider alternative PCB colors
