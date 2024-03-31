# Firmware updating

**This website is designed to assist you in updating the firmware of your ESP32 Dev Boards for the Flipper Zero. To utilize this web tool, follow these steps:**

* You might need to install the driver from [Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) in order for the ESP32 to be recognized.
* If you are getting a connection or sync error try to reboot or power cycle the dev board and refresh the web-page.

_FzeeFlasher and its affiliated entities disclaim any liability for damages, misuse, or unintended consequences resulting from the use of this_
_firmware tool or the flashing of firmware onto your device._

## Bootloder Method

1. Connecting the Developer Board to your computer

2. Switch your Developer Board to Bootloader mode:
1. Press and hold the BOOT button.
2. Press the RESET button while holding the BOOT button.
3. Release the BOOT button.


2. Some ESP32 Dev Boards require the use of the Flippers GPIO/UART Bridge software (koko wifi dev board pro or Rabbit Minion) in order to flash the Dev Board. [GPIO menu flipper docs](https://docs.flipper.net/development/hardware/wifi-developer-board/update)

3. Click on the "Connect" button located at the top right of the page. A dialog box will appear, prompting you to connect the paired COM device. Click "Connect."

4. In the "Select Model" menu that appears, use the drop-down menus to choose your board, version, and firmware.

5. Click on "Program." We've included an erase function in case you encounter issues with your ESP32.

6. Once the flashing process is complete, your ESP32 board will be ready to use with its new firmware.

## Serial UART Method