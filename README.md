# AAD3 Project

Unlocked TEF668X features forked from [PE5PVB](https://github.com/PE5PVB/TEF6686_ESP32) and [kkonradpl](https://github.com/kkonradpl/FM-DX-Tuner).

Personal firmware used by a TEF6687 module with a 32KB microcontroller.

To fit the firmware into 32KB, it contains these:

* Weak-signal RDS (custom PS/RT improvements)
* MPX spectrum view (custom improvements)
* SSB and Narrow FM (custom SSB filter improvements)
* AM bandwidths up to 17 kHz
* True peak deviation reading
* Wider frequency coverage to 327.1 MHz
* SAM and CW decoding
* FM filters below 56 kHz
* Quieting on AM and SSB with no signal
* Noise blanker control (set by the plugin) (custom addition)
* PPM correction in firmware (set by the plugin) (custom addition)

It doesn't contain these: 

* Polar stereo
* RDS2
* RTTY and PSK31 decoding

Miscellaneous changes:

* `controlSensitivity` & `lowLevelSensitivity` reduced from `100%` to `80%` - affects auto bandwidth, which now stays wider on weak signals
* `ConfigSeek.hpp` added, with seek thresholds

Links:

[FM-DX-Tuner firmware](https://github.com/AmateurAudioDude/FM-DX-Tuner/tree/aad3-project)  
[FM-DX-Tuner firmware (.zip file)](https://github.com/AmateurAudioDude/FM-DX-Tuner/archive/refs/heads/aad3-project.zip)  
[FM-DX-Tuner firmware (.bin file) (TEF Headless configuration)](https://github.com/AmateurAudioDude/FM-DX-Tuner/tree/aad3-project/TEF-Headless)  
[TEF Module plugin](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-TEFModule)  

Admin:

Access at `https://<your server>/tef-module-plugin/settings`
