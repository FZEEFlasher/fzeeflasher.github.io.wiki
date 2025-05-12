![fzeeflasher_banner](https://github.com/FZEEFlasher/fzeeflasher.github.io/assets/44716085/eaeba799-a4de-4ac0-adf5-928b950840ea)

# Firmware updating

**This website is designed to assist you in updating the firmware of your ESP32 Dev Boards for the Flipper Zero. To utilize this web tool, follow these steps:**

* You might need to install the driver from [Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) in order for the ESP32 to be recognized.
* If you are getting a connection or sync error try to reboot or power cycle the dev board and refresh the web-page.
* You have to install the Flipper Zero WiFi Marauder companion app in order to use this firmware. (https://lab.flipper.net/apps/esp32_wifi_marauder)

_**Some custom flipper firmware like Xtreme, RogueMaster, Momentum are custom and may require for you to use there tools, flasher, and software in order to work.**_

_FzeeFlasher and its affiliated entities disclaim any liability for damages, misuse, or unintended consequences resulting from the use of this_
_firmware tool or the flashing of firmware onto your device._

## Automatic Method

Some boards will automatically put themselves in bootloder mode if connected with fzeeflahser you can skip to step 3.

## Bootloder Method

1. Connect the board to your computer (USB not connected to the flipper GPIO.)

2. Switch your Board to Bootloader mode:
* Press and hold the BOOT button.
* Press the RESET button while holding the BOOT button.
* Release the RESET and BOOT buttons.

<br>

3. Click on the "Connect" button on the web page. A dialog box will appear, prompting you to connect the paired COM device. Click "Connect."
* If you get an error that you can not connect try refreshing the web page or resetting the board.

<br>

4. In the "Select Model" menu that appears at the top, use the drop-down menus to choose your board, version, and firmware.

5. Click on "Program." We've included an erase function in case you encounter issues with your ESP32.

6. Once the flashing process is complete, your ESP32 board will be ready to use with its new firmware.

## Serial UART Method

**Some ESP32 Dev Boards require the use of the Flippers GPIO/UART Bridge software (koko wifi dev board pro or Rabbit Minion) in order to flash the Dev Board.**

1. Connect the board to your Flipper GPIO.

2. Connect USB cable to the -Flipper- USB port.

3. Navigate to the flipper GPIO menu option.

![menu GPIO](https://github.com/FZEEFlasher/fzeeflasher.github.io/assets/44716085/097ba68c-141c-42fc-be02-a1b7c5a798bb)

4. Select USB-UART Bridge

![uart bridge](https://github.com/FZEEFlasher/fzeeflasher.github.io/assets/44716085/2f626cdf-26ab-47b8-8600-51c019b2dce4)

5. Once in the bridge software set COM to 0 and set baudrate to host or 921600.

![bridge ss](https://github.com/FZEEFlasher/fzeeflasher.github.io/assets/44716085/1607cf5f-a302-4d10-9c52-e883544b11bc)

7. Click on the "Connect" button on the web page. A dialog box will appear, prompting you to connect the paired COM device. Click "Connect."
* If you get an error that you can not connect try refreshing the web page or resetting the board.

<br>

8. In the "Select Model" menu that appears at the top, use the drop-down menus to choose your board, version, and firmware.

9. Click on "Program." We've included an erase function in case you encounter issues with your ESP32.

10. Once the flashing process is complete, your ESP32 board will be ready to use with its new firmware.

### (link to) Using the Flipper Zero UART bridge and FZEEFLasher.com to install the latest version of Marauder FW
https://github.com/nerdyjedi/tutorials/blob/main/F0-UART.md

# Cheap Yellow Display (CYD 2432S028) Firmware updating.

As of Marauder 1.5.0 FZEEFlasher has added the capability to flash the CYD 2432S028 (koko build.)
However, this only works with the Micro-USB version of the CYD 2432S028. The one that has both Micro-USB and USB-C ports will have the display that is rotated as the display driver is incorrect for that model.

![cyd no](https://github.com/user-attachments/assets/2e4e6abd-d6b1-40db-b5f0-dc0e0cf19f9c)

If you are trying to flash a different model of CYD head over to:
<br>
(github) https://github.com/Fr4nkFletcher/ESP32-Marauder-Cheap-Yellow-Display
<br>
(web flasher) https://fr4nkfletcher.github.io/Adafruit_WebSerial_ESPTool/
