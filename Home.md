Welcome to the KiiConf wiki!

## Loading Firmware
* [Infinity 60%](https://github.com/kiibohd/controller/wiki/Loading-DFU-Firmware)
* [WhiteFox](https://github.com/kiibohd/controller/wiki/Loading-DFU-Firmware)
* [Infinity ErgoDox](https://github.com/kiibohd/controller/wiki/Loading-DFU-Firmware)
* [K-Type](https://github.com/kiibohd/controller/wiki/Loading-DFU-Firmware)

## International Keyboard Layouts

The USB HID spec only defines US ANSI keyboard layouts. Your OS actually does the conversion from a US ANSI keyboard layout to your specific layout.

The easiest way to figure out where (most) of the keys are on your keyboard would be to set (in your OS) your non-US ANSI keyboard to US English then press each key. The resulting key is what you should assign in the configurator.

Another way to think about it, is to visually compare to a US ANSI keyboard. Use these keys (and their position) when doing the configuration. Should work for most keys.
![US ANSI Layout](https://mdn.mozillademos.org/files/3374/KB_United_States.svg)

Some keys do not have US ANSI equivalents, you will find these in the key picker under the configurator.

## Links
* [USB HID](http://www.usb.org/developers/hidpage/)
* [USB HID Spec](http://www.usb.org/developers/hidpage/HID1_11.pdf)
* [USB HID Usage Tables](http://www.usb.org/developers/hidpage/Hut1_12v2.pdf) <- This is what you're interested in
* [KLL Spec 0.3b](https://www.overleaf.com/read/zzqbdwqjfwwf)
