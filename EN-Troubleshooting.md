**English** | [Español](ES-Solucion-de-Problemas)

# Troubleshooting

Start with **Diagnostics** and the **Dashboard**: they show the start cause, supervisor restarts, the
radio module log, the I2C scan, APRS-IS drops and the audio level of every packet. A serial monitor at
**115200 baud** shows the start messages.

## No packets decoded

| Check | How |
|---|---|
| Audio reaches the ESP32 | **TNC2 terminal** meter moves when the channel is active |
| Level is right | Packets at **−10 to −20 dBV**. Lower: raise RX level. Above −10 dBV: clipping, lower it |
| SQL pin | If the squelch is not wired, **Modules → SQL GPIO = −1**. A configured but floating SQL pin can block reception |
| Squelch level of the module | SA868: squelch 1 is a good start; too high hides weak packets |
| Modem | **Radio → Modem** = AFSK 1200 for VHF APRS |
| De-emphasis | Off for normal speaker audio; on only for flat (discriminator) audio |
| Frequency | 144.390 / 144.800 MHz or your regional APRS frequency; same as the local network |
| Radio module setup | **Diagnostics → Radio module**: "every setting accepted", and the module answers `AT+VERSION` |

The ESP32DR SA868 had a "deaf after restart" problem fixed in this fork by a full reset at boot. If it still
happens, power-cycle the board and report it.

## Packets heard but nothing on aprs.fi

| Check | How |
|---|---|
| iGate enabled, callsign not `NOCALL` | iGate page |
| APRS-IS connected | **Diagnostics → APRS-IS**: "connected", logins, drops and reason |
| Internet | WiFi client connected (Dashboard → Network) |
| RF → Internet on and types | iGate → Gateway |
| Duplicates | A packet already gated in the last 30 s is not gated again |
| Path markers | Packets with `RFONLY`, `NOGATE`, `TCPIP`, `qA*` or a satellite alias are not gated by design |

## The station does not transmit

| Check | How |
|---|---|
| PTT pin and level | **Modules → Radio wiring**: PTT GPIO and *active* level match your interface (ESP32DR boards: active HIGH) |
| Callsign set | Beacons need a real callsign |
| Beacon enabled and "Send to RF" | Role pages |
| TX level | MIC trimmer / radio mic gain; check your own echo on **Diagnostics → Own RF echo** |
| Busy channel | The firmware waits for a free channel (up to 8 tries, then sends anyway) |
| PTT stuck | The PTT time-out releases it; the log shows `PTT time-out` |

On the classic ESP32, a PTT configured above GPIO34 is moved to GPIO32; on the ESP32-S3, a PTT in GPIO25–37
is moved to GPIO5.

## Web page

| Symptom | Cause / fix |
|---|---|
| Cannot find the station | Join its access point `ESP32APRS_Audio` and open `http://192.168.4.1` |
| "Session expired" notice | The browser dropped the saved login: reload the page and log in |
| "busy" / retrying | Free memory below the API limit (70 KB): the page retries; persistent = check Diagnostics → RAM free and largest block |
| Old bookmarks do nothing | The web interface was rewritten; start from `/` |
| Changes to Modules or WiFi not applied | Those need a reboot (the page offers one) |
| Forgot the password | Factory reset: hold BOOT at the end of the start countdown, then save any setting; or erase the flash by USB |

## Restarts

| Diagnostics shows | Meaning |
|---|---|
| Supervisor restart "taskX stalled Ns" | A task stopped running; the supervisor restarted the station |
| "loop stalled ... at <stage>" | The main loop hung at that stage |
| "RX ADC sampling stopped" | The audio sampling stopped for 30 s |
| "RX ADC paused too long" | An OTA upload or save left RX paused for over 5 minutes |
| "heap in pieces (largest block N)" | Memory fragmentation for 3 minutes |
| Two restarts after an update | Normal: confirmation of the new firmware + full reset |

Report repeated supervisor restarts with the reason text and the serial log.

## Display

| Symptom | Fix |
|---|---|
| Black display | **Diagnostics → I2C 0**: the display should appear at `0x3C`. Nothing found = wiring or power. "no display driver" = flash a build with a display (`*-sh1106`, `*-ssd1306`) |
| Wrong display type | SH1106 (1.3") and SSD1306 (0.96") need different builds |
| Screens do not change | **System → Display → Carousel**: 0 = button only |

## Updates

| Symptom | Fix |
|---|---|
| Upload fails at once | Another upload is running, or the image is invalid; RX resumes, try again |
| Upload stalls with `curl` | Add `-H "Expect:"` |
| Firmware returned to the previous version | The new one did not run 120 s healthy: it crashed or restarted; check Diagnostics |
| `NOOTA` build | No web update: use USB |

## GPS

| Symptom | Fix |
|---|---|
| No data on the GPS page | Enable the UART on Modules (pins, baud rate), then GNSS with that port; reboot |
| ESP32 board with an RF module | Use UART2 for the GPS, UART1 belongs to the module |

## Related pages

[FAQ](EN-FAQ) · [Radio and Modem](EN-Radio-and-Modem) · [Security and Reliability](EN-Security-and-Reliability)
