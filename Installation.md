The initial installations of Klipper has been made using the USB A port. You could technically install it using UART or the USB C, however, these connect to different ports and require further testing. USB C is on PB14/PB15 and we have not been able to make it work. UART also requires more testing.

## Connection
Since we will be using the USB A port for installation you will need a USB A - USB A cable. 
Here is an example of an A to A cable:  
<a href="https://www.amazon.com/Monoprice-Male-24AWG-Cable-Plated/dp/B002KKZRYM/ref=sr_1_6?crid=2VWT8AOWJONDZ&keywords=usb+a+to+a&qid=1677765580&sprefix=usb+a+to+%2Caps%2C358&sr=8-6"><img height=180 src="https://m.media-amazon.com/images/W/IMAGERENDERING_521856-T1/images/I/51hf51loE8L._AC_SX679_.jpg"></a>  
(Clickable image - Amazon Link)

**You must block off the 5v pin** on the cable or there will be damage to the Pi or The MMX mainboard.
<img aling=left height=240 src="https://github.com/danljungstrom/mmxklipper/blob/main/Assets/5v%20tape.jpeg?raw=true" />  
Since both the host and the printer sends out 5V through the USB A connection, we want to block off the 5V.
You could cut the internal 5V cable in the USB, but an easy fix is to tape over the 5V connector. As seen in the image, putting some electical tape over the 5V will make sure that none of the devices take any damage from receiving unwanted voltage.

## How to install
Download the firmware file from the firmware folder. As mentioned before, UART requires more testing, so unless you are performing tests, use the USB Firmware.  

To install Klipper, I recommend using Kiauh. Through Kiauh you can also find your MCU serial very easy.
A guide to install klipper using Kiauh by ModBot can be found here: [Installing KIAUH](https://www.youtube.com/watch?v=Ib1Dd3rIE2I&t=517s)

The installation of the firmware itself is the same as the regular marlin firmware updates. 
* Rename the firmware to firmware.bin and place it on an SD Card. 
* Insert the SD card in to the printer and reboot. You should see a bar confirming that the firmware is being installed.
* After installation, the screen will stop working, and you should then be able to connect to the printer using the USB connection.
* Upload the printer.cfg, mainsail.cfg and the macros.cfg to Klipper.
* Edit the MCU serial information in the printer.cfg file to match your printer serial.