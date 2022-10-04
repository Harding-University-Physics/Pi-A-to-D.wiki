## Assumptions

This guide assumes that the user has worked through _The Official Raspberry Pi Beginner's Guide_ (4th) and knows how to use the GPIO terminals.

## Materials and Resources

* Raspberry Pi 400 (with monitor, mouse, etc.)
* Solderless Breadboard
* Extra Breadboard Cables
* [Adafruit T-Cobbler Plus](https://www.adafruit.com/product/2028)
* [Waveshare High Precision AD/DA Converter](https://www.amazon.com/High-Precision-AD-Expansion-Board-Raspberry/dp/B083WN119J/ref=sr_1_9?crid=3G1M3KZ1F3SHZ&keywords=raspberry+pi+dac&qid=1652382222&sprefix=raspberry+pi+dac%2Caps%2C278&sr=8-9)
* 40 pin ribbon cable
* Optional
  * Coaxial Cables
  * Coaxial to Breadboard Converter Cables
  * Banana Cables

## Procedure

1. If this is the first time working with this particular Pi, ensure the [AD/DA libraries](https://www.waveshare.com/wiki/High-Precision_AD/DA_Board) are installed.
    * Quick Check: Run `$ gpio -v` in the bash terminal. If the command _does not_ fail, then this step is complete.
    * If the preceding command fails, follow the instructions on the [AD/DA Wiki](https://www.waveshare.com/wiki/High-Precision_AD/DA_Board).
1. Plug the T-Cobbler Plus into a set of breadboard terminals.
    * The breadboard should have a set of red/blue or +/- lines running along the left and right of the board.
    * There is a hard break between these +/- lines and the adjacent set of five terminals.
    * Between the two sets of five terminals is another hard break.
    * The T-Cobbler plus should be oriented long ways with the breadboard such that one side of 20 pins falls to the left of the hard break and the other 20 pins falling to the right of the hard break.
1. Plug the AD/DA Converter into the 40 pin connector point of the T-Cobbler Plus.
    * The AD/DA Converter should be oriented such that the AD/DA board _does not_ lie on top of the T-Cobbler Plus.
    * Be aware that the AD/DA Converter is not well supported with this current setup.
1. Plug the ribbon cable into the back of the Raspberry Pi using the notch to guide you.
1. Plug the ribbon cable into the AD/DA converter such that the notch is pointed toward the center of the board.
1. Setup reference voltages on the breadboard.
    * Connect a 3V terminal to the left positive line.
    * Connect a 5V terminal to the right positive line.
    * Connect a ground terminal to the left and right negative lines.
1. Set the `VCC` jumper to `5 V`
1. Set the `VREF` jumper to `5 V`
1. If making "single-ended" measurements, jump `AGND` to `AINCOM` otherwise. This jumper is not necessary for differential measurements.
1. Ensure that grounds of instruments are not floating with respect to ADC/DAC

## Additional Notes

* `VCC` is the voltage to power the board.
* `VREF` is the logical reference voltage.
  * For example, if `VREF = 5 V`
  * `V` $\lt$ `5 V` is logical `0`
  * `V` $\ge$ `5 V` is logical `1`
* At this time, we are still unclear about the difference between `GND`, `AGND`, and `AIMCOM`

## References

* [High-Precision AD/DA Board Wiki](https://www.waveshare.com/wiki/High-Precision_AD/DA_Board). Accessed: 9-20-2022.
* [High-Precision AD/DA Board User's Manual](https://www.waveshare.com/wiki/File:High-Precision-AD-DA-User-Manual.pdf). Accessed: 9-20-2022.
* [_The Official Raspberry Pi Beginner's Guide_](https://magpi.raspberrypi.com/books/beginners-guide-4th-ed). 4th ed.