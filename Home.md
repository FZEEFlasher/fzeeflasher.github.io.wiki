```markdown
## Welcome to FZEE Flasher!

FZEE Flasher is the UNOFFICIAL Flipper Zero ESP32 Dev board web flasher.

This website is designed to assist you in updating the firmware of your ESP32 Dev Boards for the Flipper Zero. To utilize this web tool, follow these steps:

- **Driver Installation:** You might need to install the driver from Silicon Labs for the ESP32 to be recognized.
- **Bootloader Mode:** Check if your ESP32 Dev Board needs to be in bootloader mode. This is done by holding the boot button and plugging in the USB at the same time. (some boards may not require this step.)
- **GPIO/UART Bridge:** Some ESP32 Dev Boards require the use of the Flippers GPIO/UART Bridge software (koko wifi dev board pro or Rabbit Minion) in order to flash the Dev Board. [GPIO menu flipper docs](link_here)
- **Connect:** Click on the "Connect" button located at the top right of the page. A dialog box will appear, prompting you to connect the paired COM device. Click "Connect."
- **Select Model:** In the "Select Model" menu that appears, use the drop-down menus to choose your board, version, and firmware.
- **Program:** Click on "Program." We've included an erase function in case you encounter issues with your ESP32.
- **Completion:** Once the flashing process is complete, your ESP32 board will be ready to use with its new firmware.

* If you encounter a connection or sync error, try rebooting or power cycling the dev board and refreshing the web-page.

**Disclaimer:** FzeeFlasher and its affiliated entities disclaim any liability for damages, misuse, or unintended consequences resulting from the use of this firmware tool or the flashing of firmware onto your device.

### FZEE Flasher FAQ:

**Q: Is FZEE Flasher affiliated with Flipper Devices or any other custom hardware sites?**
A: No, this site was built for the community by the community.

**Q: Why can I not connect my ESP32 and get the error "browser not supported?**
A: Some browsers have disabled serial support for security reasons and will not allow a connection to the ESP32 board. You will need to enable it in the browser or use a browser that supports it.

**Q: Where is Evil Portal?**
A: Evil Portal is now a part of ESP32Marauder and is no longer needed.

**Q: Will you support X firmware and when?**
A: At this time, FZEE Flasher supports boards that are compatible with Flipper Blackmagic and justcallmekoko/ESP32Marauder firmwares. Other custom firmwares might be added in the future.

**Q: How can I help FZEE Flasher?**
A: We are planning to open the site up to the community for further development in the near future.

Feel free to contribute to the development of FZEE Flasher and help improve the tool for the community!
```