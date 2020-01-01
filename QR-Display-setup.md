## Product information
* Radio Dongle: [https://shop.bigclown.com/radio-dongle/](https://shop.bigclown.com/radio-dongle/)
* Climate Monitor Kit: [https://shop.bigclown.com/climate-monitor-kit/](https://shop.bigclown.com/climate-monitor-kit/)

## Assemble the modules
Note: Follow quick guide on [https://developers.bigclown.com/basics/quick-start-guide](https://developers.bigclown.com/basics/quick-start-guide)
1. Click Core Module on Battery Module (make sure to align pin numbers of the boards)
2. Click Climate Module on Core Module (also align pin numbers)
**-> Flash custom image and pair the module to the correct dongle**
3. Load batteries in Battery Module
4. Slide assembly in Enclosure (align USB port to opening in enclosure)
5. Assemble Radio Dongle in enclosure

## Flash custom image to LCD Module
1. Connect module to USB port
1. Open BigClown **Toolchain*** in _GitHub\smartys-blokko\bc_qr_display
1. Run `make`
1. Run `bcf flash` (select correct COM port, check in Playground under Devices or Firmware tab)

*Note: To run from (Visual Studio Code) terminal:
1. Install Clink from [http://mridgers.github.io/clink/](http://mridgers.github.io/clink/)
2. Open terminal in project directory (_GitHub\smartys\bigclown-smartys_)
3. Run `cmd.exe`

## Connect to BigClown Playground
1. In **Devices**: Connect Radio Dongle
1. Pair Climate Monitor
1. Rename device to "blokko-[id]" where [id] is e.g. the enclosure color or a unique number
1. Load an MQTT node by importing this code from the JSON file in this folder: [https://github.com/robertrongen/smartys-blokko/tree/master/node-red](https://github.com/robertrongen/smartys-blokko/tree/master/node-red)


## Troubleshooting

### Pair devices
Reference: [https://www.bigclown.com/academy/how-to-pair-kit/](https://www.bigclown.com/academy/how-to-pair-kit/)
1. Open the sensor module;
1. Disconnect the batteries;
1. Open the BigClown Playground application
1. Open the **Devices** tab. 
1. Select USB dongle in the toolbar;
1. Click on **Connect** and it will connect you to the Dongle;
1. Click on **Start pairing** to make the Dongle pick up the signal;
1. Then connect the batteries again. A red diode flashes wildly under the hood of USB Dongle to tell you that both devices are pairing.🚨