If your screen blinks, it might be the proximity sensor.
To test this hypothesis, wave your finger across the area left of the front speaker of the Pinephone.
If the screen start blinking, the problem is probably the proximity sensor.

To disable the screen blinking, you have to disable the sensor. 
Note that this might also disable other functionalities of the Pinephone like the phone receiving touch input when calling (not tested).
To disable the sensor, follow the instructions in the [comment of this reddit post](https://www.reddit.com/r/pinephone/comments/lsywno/how_to_turn_off_this_anoying_screen_dimming_thing/goya61z?utm_source=share&utm_medium=web2x&context=3). Summarized:

* Edit `/etc/modprobe.d/proximity.conf` with sudo
* Type in `blacklist stk3310`
* Reboot the phone.

If this does not work for your OS, try running `sudo systemctl disable iio-sensor-proxy` and restarting.
This will also disable the accelerometer.