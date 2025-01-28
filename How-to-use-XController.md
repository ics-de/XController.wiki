## Before you start
* Since the software uses the [dmxP512 library](https://motscousus.com/stuff/2011-01_dmxP512/), it is only compatible with [ENTTEC DMX USB Pro](https://www.enttec.com/product/dmx-usb-interfaces/dmx-usb-pro-professional-1u-usb-to-dmx512-converter/) and [LanBox LCE](https://www.lanbox.com/products/LCEDataSheet.html)
* Make sure you have the [ENTTEC drivers](https://www.enttec.com/product/dmx-usb-interfaces/dmx-usb-pro-professional-1u-usb-to-dmx512-converter/) installed
* Make sure that your computer properly detects the desired MIDI input to be used.

## Steps
1. Launch XController
2. Create [+] as many tracks as needed for your project
3. Assign the desired track MIDI input [IN] and DMX output [OUT] for each track
4. Select where should the MIDI input come from
5. Type the USB DMX Pro ENTTEC address and press Connect DMX
6. You can now control the channels, either manually and real-time with a MIDI controller or programming a MIDI track in a DAW and sending CC values from there. Read this wiki's article on [MIDI connections](https://github.com/ics-de/XController/wiki/MIDI-connections) to continue.