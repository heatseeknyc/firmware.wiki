# Resetting the modem
After a few days, the 3g modem gets into a useless state :sob:

## Things we're [trying](https://github.com/heatseeknyc/firmware/commit/37deb51970a046e9ff4fca7dbfebea6800c34b0a), as of v1.3
- `echo 0 > /sys/devices/platform/soc/20980000.usb/buspower` - puts modem into a 'struggling' pulsing state…

## Things we've tried, that didn't help
- `echo 1-1 > /sys/bus/usb/drivers/usb/unbind` [[link](http://raspberrypi.stackexchange.com/a/7396)]
- `shutdown -r now`

## Things to try
- `udevadm trigger --subsystem-match=usb` [[link](https://nicovddussen.wordpress.com/2014/11/12/setting-up-your-raspberry-pi-to-work-with-a-3g-dongle/)] - doesn't seem to do anything
- `hub-ctrl -h 0 -p 0` [[link](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=93463)] - seems to do the same thing as `buspower`
- `echo 0 > /sys/bus/usb/devices/1-1/authorized` [[link](http://raspberrypi.stackexchange.com/questions/9264/how-do-i-reset-a-usb-device-using-a-script)] - seems to do the same thing as `unbind`
- `usbreset /dev/bus/usb/001/001` [[link](http://raspberrypi.stackexchange.com/a/9265)]
- `echo 0 > /sys/devices/platform/soc/20980000.usb/bussuspend` [[link](https://www.raspberrypi.org/forums/viewtopic.php?p=284594)]
- UMTSkeeper
- GPIO power via custom cable
