MIDI Transfer is a utility that allows the transfer of complete Ornament and Crime data states to and from computers running System Exclusive Librarian software. It saves user scales, user patterns, user chords, and all application data. It does _not_ save, nor does it overwrite, calibration data.

## Connection

The back of the Ornament and Crime module has a micro USB port. This is what you use to make a MIDI connection to a USB host, usually a Windows, macOS, or Linux computer. Hemisphere Suite uses a class-compliant MIDI interface, which should be recognized as "O_C MIDI" by your operating system and DAW/MIDI software.

## From Ornament and Crime to Computer

The state that you wish to save must first be written to EEPROM. Do this by holding down the right encoder button from the Ornament and Crime main menu for about two seconds. When you release the button, a rectangle will fill the screen from the center, indicating a successful write. Now, open the MIDI Transfer app, at the bottom of the main menu.

Make the USB connection, as described above, and set up your System Exclusive Librarian software to record. Press the right encoder button ([SEND]). Your software should receive about 60 small system exclusive messages for a total of about 2.5K. Save this to your computer as a single file.

## From Computer to Ornament and Crime

Make the USB connection, as described above. Open the MIDI Transfer app on the Ornament and Crime, and your System Exclusive Librarian on your computer. Press the left encoder button ([RECEIVE]). The display indicates "Listening..." Select the file containing the saved group of SysEx messages and send it to the Ornament and Crime.

The display should show a progress bar indicating reception of the data. When the transfer is complete, Ornament and Crime will reset to the saved state.