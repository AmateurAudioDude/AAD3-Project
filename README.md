# AAD3 Project

Unlocked TEF668X features forked from:

\- [PE5PVB](https://github.com/PE5PVB/TEF6686_ESP32): TEF6686_ESP32\
\- [kkonradpl](https://github.com/kkonradpl/FM-DX-Tuner): FM-DX-Tuner

\- [NoobishSVK](https://github.com/NoobishSVK/fm-dx-webserver): FM-DX Webserver\
\- [William Greiman](https://github.com/greiman): I2C library used by the firmware\
\- [DXChat team](https://dxchat-team.fmstream.ru/) (L15): live spectrum from the chip, used for the 600 kHz and 40 kHz spectrum\
\- [wwek](https://github.com/wwek/tef6686-esp32-idf): port of the DXChat live spectrum that the code here is based on\
\- Steven Franke (K9AN), Bill Somerville (G4WJS) and Joe Taylor (K1JT): the FT8 protocol ([WSJT-X](https://wsjt.sourceforge.io/))\
\- [Kārlis Goba](https://github.com/kgoba/ft8_lib) (ft8_lib): FT8 error correction table and message format\
\- [Terry Gilton](https://github.com/tgilton/ft8-explained) (ft8-explained): FT8 message format

### Personal firmware used by a TEF6687 module with a 32KB ATmega328P microcontroller.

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
* 600 kHz & 40 kHz spectrum with waterfall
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
[TEF Module plugin (required)](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-TEFModule)  

Admin:

Access at `https://<your server>/tef-module-plugin/settings`
