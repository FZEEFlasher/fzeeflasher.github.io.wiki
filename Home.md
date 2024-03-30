**Welcome to FZEE Flasher Wiki**<br>
We hope you find this project and documentation helpful.

# Help

**This website is designed to assist you in updating the firmware of your ESP32 Dev Boards for the Flipper Zero. To utilize this web tool, follow these steps:**

1. You might need to install the driver from Silicon Labs in order for the ESP32 to be recognized.

2. Check if your ESP32 Dev Board needs to be in bootloader mode. This is done by holding the boot button and plugging in the USB at the same time. (some boards may not require this step.)

3. Some ESP32 Dev Boards require the use of the Flippers GPIO/UART Bridge software (koko wifi dev board pro or Rabbit Minion) in order to flash the Dev Board. [GPIO menu flipper docs](https://docs.flipper.net/development/hardware/wifi-developer-board/update)

4. Click on the "Connect" button located at the top right of the page. A dialog box will appear, prompting you to connect the paired COM device. Click "Connect."

5. In the "Select Model" menu that appears, use the drop-down menus to choose your board, version, and firmware.

6. Click on "Program." We've included an erase function in case you encounter issues with your ESP32.

7. Once the flashing process is complete, your ESP32 board will be ready to use with its new firmware.


* If you are getting a connection or sync error try to reboot or power cycle the dev board and refresh the web-page.
* FzeeFlasher and its affiliated entities disclaim any liability for damages, misuse, or unintended consequences resulting from the use of this 
firmware tool or the flashing of firmware onto your device.

# FAQ
Q: Is FZEE Flasher affiliated with Flipper Devices or any other custom hardware sites?<br>
A: No, this site was built for the community by the community.

Q: Why can I not connect my ESP32 and get the error "browser not supported?<br>
A: Some browsers have disabled serial support for security reasons and will not allow a connection to the ESP32 board. You will need to enable it in the browser or use a browser that supports it.

Q: Where is Evil Portal?<br>
A: Evil Portal is now apart of ESP32Marauder and is no longer needed.

Q: Will you support X firmware and when?<br>
A: At this time FZEE Flasher supports boards that are compatable with Flipper Blackmagic and justcallmekoko/ESP32Marauder firmwares. Other custom firmwares might be added in the future.

Q: How can I help FZEE Flasher?<br>
A: We are planning to open the site up to the community for further development in the near future.

# Support for Firmwares Links

* [ FlipperZero Blackmagic Support](https://docs.flipper.net/development/hardware/wifi-developer-board/get-started)
* [ESP32 Marauder Support](https://github.com/justcallmekoko/ESP32Marauder/wiki)