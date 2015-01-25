# General configuration

Copy the default configuration in `share/PointIR/ExampleConfiguration/etc` to `/etc`

The PointIR daemon itself is configured via command line parameters.
Simply run `pointird --help` to get a list of options.


# Automatic calibration

PointIR needs a way to enable or disable an IR-pass filter that is attached to the webcam (e.g. a photo negative film).

Two simple shell scripts that can be found in `/etc/PointIR/` are used to switch the filter before and after calibration.
Any mechanism that can be controlled via command line is suitable.

The default scripts are using [ServUSB](https://github.com/zwostein/ServUSB).


# Running the daemon

Run `pointird` then perform a calibration using `pointir_calibrate_SDL2`:
The screen should be entirely visible in the preview, then press "space" to calibrate.
A calibration pattern will appear and the IR-pass filter will be removed (if configured accordingly).
After the calibration the filter will be inserted again.
Either a red (failure) or a green (success) icon will appear.
After a successful calibration, the system is usable.