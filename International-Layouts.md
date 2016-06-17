# [International Keyboard Layouts](#international-layout)

If you have an international keyboard and you are trying to use the configurator you may have discovered that the configurator does not pick up certain keys. The reason is because the USB HID spec only defines a US ANSI keyboard and the OS converts from a US ANSI keyboard layout to your specific layout.

The easiest way to figure out where (most) of the keys are on your keyboard would be to set (in your OS) your non-US ANSI keyboard to US English then press each key. The resulting key is what you should assign in the configurator.

Another way to think about it, is to visually compare to a US ANSI keyboard. Use these keys (and their position) when doing the configuration. Should work for most keys. Some of the layouts have an extra key next to the left shift. This key is defined underneath in the key definitions as "ISO/".
![US ANSI Layout](https://mdn.mozillademos.org/files/3374/KB_United_States.svg)

Some keys do not have US ANSI equivalents, you will find these in the key picker under the configurator.

## Links
* [USB HID](http://www.usb.org/developers/hidpage/)
* [USB HID Spec](http://www.usb.org/developers/hidpage/HID1_11.pdf) (Page 23)
* [USB HID Usage Tables](http://www.usb.org/developers/hidpage/Hut1_12v2.pdf) <- This is what you're interested in
* [KLL Spec 0.5](https://www.overleaf.com/read/cfqydmrpfdrs)