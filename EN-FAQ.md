**English** | [Español](ES-Preguntas-Frecuentes)

# Frequently Asked Questions

### Do I need a TNC?
No. The ESP32 is the TNC: it generates and decodes the audio in software. You need an audio interface
(levels, filtering, PTT) between the ESP32 and the radio, such as the ESP32DR boards.

### Which radios work?
Any FM radio with speaker/discriminator audio out, mic in and PTT. SA818/SA868 and SUNRISE SR_FRS modules
can also be programmed by the station (frequency, tones, squelch, power). See
[Supported Hardware](EN-Supported-Hardware).

### Can it be an iGate and a digipeater at the same time?
Yes. Every role has its own enable switch. The digipeater can also turn itself on only while the APRS-IS
link is down (*Auto enable*).

### What is the APRS-IS passcode?
The station computes it from the callsign. There is no passcode field to fill in.

### Which SSID should I use?
iGate -10, digipeater -1 or -2 (local custom), tracker -9 (mobile) or -7 (handheld), weather -13. The web
forms mark the usual one with a star.

### Which path should I use?
Fixed stations `WIDE2-1`, mobiles `WIDE1-1,WIDE2-1`. See [APRS Fundamentals](EN-APRS-Fundamentals#paths-and-the-new-n-paradigm).

### Does it do 9600 bd?
Only the ESP32-S3 builds offer G3RUH 9600 bd, and your radio must provide flat (9600-capable) audio.

### Is FX.25 compatible with ordinary APRS stations?
Yes. An FX.25 frame contains a normal AX.25 frame; stations without FX.25 decode that part. FX.25 RX+TX
is the default. Set **Radio → FX.25 = NONE** if you prefer plain AX.25.

### Does it work without Internet?
Yes, as a digipeater, tracker, weather station or telemetry source on RF. Set the clock by hand on
**System → Clock** if there is no NTP or GPS (objects require a valid clock).

### Can I use it with APRSdroid or Xastir?
Yes: **KISS over TCP** (port 8001) on the network, or Bluetooth LE on the builds that have it. KISS TCP is
receive-only unless you turn on *Allow TX*.

### Is MQTT supported?
The code exists, but no build enables it. MQTT is not available in the release firmware.

### Will an update erase my settings?
No. Settings are in `/default.cfg`, which updates do not touch. Only a factory reset or a full flash erase
removes them.

### Why does the station restart twice after an update?
The first restart starts the new firmware on trial; after 2 minutes the supervisor confirms it and does a
full reset (needed by the SA868 radio). See [OTA Updates](EN-OTA-Updates).

### Should I enable the automatic reboot?
No. Leave it at 0. The supervisor restarts the station only when something really fails, and records why.

### Can I go back to the original nakhonthai firmware?
Yes. Install its `.bin` from the web update page or by USB; your settings stay, and the settings added by
this fork are ignored.

### Is it safe to expose the web page to the Internet?
No. See [Security and Reliability](EN-Security-and-Reliability): use a VPN.

### Where do I report a problem?
In the GitHub issues of [ltiisidii/ESP32APRS_Audio](https://github.com/ltiisidii/ESP32APRS_Audio/issues),
with the firmware version, the board, what Diagnostics shows, and a serial log if possible.

## Related pages

[Troubleshooting](EN-Troubleshooting) · [First-Time Configuration](EN-First-Time-Configuration)
