# AAD3 Project

Unlocked TEF668X features forked from [PE5PVB](https://github.com/PE5PVB/TEF6686_ESP32) and [kkonradpl](https://github.com/kkonradpl/FM-DX-Tuner).

Personal firmware used by a TEF6687 module with a 32KB microcontroller.

To fit the firmware into 32KB, it contains these:

* Weak-signal RDS (custom improvements)
* MPX spectrum view
* SSB and Narrow FM
* AM bandwidths up to 17 kHz
* True peak deviation reading
* Wider frequency coverage to 327.1 MHz
* SAM and CW decoding
* FM filters below 56 kHz
* Quieter noise on AM and SSB reduces volume when there's no signal
* PPM correction in firmware (set by the plugin) (custom addition)

It doesn't contain these: 

* Polar stereo
* RDS2
* RTTY and PSK31 decoding

Miscellaneous changes:

* `controlSensitivity` & `lowLevelSensitivity` reduced from `100%` to `80%` - affects auto bandwidth, which now stays wider on weak signals
* `FM_Set_NoiseBlanker` `1000, 1000` to `1250, 1000, 950`
* `ConfigSeek.hpp` added, with seek thresholds

Links:

[FM-DX-Tuner firmware](https://github.com/AmateurAudioDude/FM-DX-Tuner/tree/aad3-project)  
[FM-DX-Tuner firmware (.zip file)](https://github.com/AmateurAudioDude/FM-DX-Tuner/archive/refs/heads/aad3-project.zip)  
[FM-DX-Tuner firmware (.bin file) (TEF Headless configuration)](https://github.com/AmateurAudioDude/FM-DX-Tuner/tree/aad3-project/TEF-Headless)  
[TEF Module plugin](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-TEFModule)  
[MetricsMonitor plugin](https://github.com/AmateurAudioDude/MetricsMonitor/tree/aad3-project) (sampleRate = `192000`, MPXInputCard = `"tuner"`, SpectrumInputCalibration = `-17`, fftSize = try `2048`, `4096`, or `8192`)  
[Spectrum Graph plugin](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-Spectrum-Graph) (46-64 MHz & 108-327.1 MHz compatibility added)  
