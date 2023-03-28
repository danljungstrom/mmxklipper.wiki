The initial installations of Klipper has been made using the USB A port. You could technically install it using UART or the USB C, however, these connect to different ports and require further testing. USB C is on PB14/PB15 and we have not been able to make it work. UART also requires more testing.

## How to install
Download the firmware file from the firmware folder. As mentioned before, UART requires more testing, so unless you are performing tests, use the USB Firmware.  

The installation of the firmware itself is the same as the regular marlin firmware updates. 
* Rename the firmware to firmware.bin and place it on an SD Card. 
* Insert the SD card in to the printer and reboot. You should see a bar confirming that the firmware is being installed.
* After installation, the screen will stop working, and you should then be able to connect to the printer using the USB connection.
* Upload the printer.cfg, mainsail.cfg and the macros.cfg to Klipper.
* Edit the mcu information in the printer.cfg file to match your printer serial.