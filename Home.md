O_Csysex is modified firmware for mxmxmx's Ornament and Crime synthesizer module.

It's identical to Ornament and Crime 1.3.4, but it includes an app ([MIDI Transfer](https://github.com/Chysn/O_Csysex/wiki/MIDI-Transfer)) that enables transfer of module settings to and from a computer via MIDI system exclusive over USB.

## Compilation Note

If you compile Hemisphere Suite with the Arduino IDE, follow the instructions on the Ornament and Crime website _except for the following_:

* _USB Type_ should be set to "MIDI" instead of "No USB"
* To make room for MIDI Transfer, one of the apps should be removed from the software/o_c_REV/OC_apps.ino file by commenting out the two DECLARE_APP() lines corresponding to that app

## Installation

Follow the instructions for Installation Method A here: http://ornament-and-cri.me/firmware/#method_a

Except, for step 2, use this URL instead: https://github.com/Chysn/O_Csysex/releases

## Can I Go Back to Ornament and Crime?

Yes, going back to the original firmware is just as easy. Simply follow the procedure above. Your module's calibration will not be affected (by either installation). You may lose saved data, though. If you're switching _from_ Hemisphere Suite, you can back up your work via MIDI System Exclusive so you don't lose it.

## License

Copyright 2018, Jason Justian

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.