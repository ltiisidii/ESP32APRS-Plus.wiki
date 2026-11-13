**English** | [Español](ES-Meteorologia-y-Sensores)

# Weather Station and Sensors

## Purpose

The **Sensors** page reads up to **10 external sensors** (temperature, humidity, pressure, voltage, ...).
The **Weather** page builds APRS weather reports from them, and the telemetry functions can send them as
telemetry channels ([Telemetry](EN-Telemetry)).

```mermaid
flowchart LR
    HW["Sensor hardware<br/>I2C · 1-Wire · ADC · counter · Modbus · GNSS"] --> S["Sensors page<br/>10 slots: port, address,<br/>sample s, average s, a·v²+b·v+c"]
    S --> TS["taskSensor<br/>(started at boot if a slot is on)"]
    TS --> V["Sample + average values"]
    V --> WX["Weather page:<br/>each WX value ← SENSOR#n"]
    V --> TLM["Telemetry channels<br/>iGate / Digi / Tracker"]
    V --> WEB["/api/sensors<br/>(live readings, every 5 s)"]
    WX --> REP["wx_report()<br/>APRS weather packet"]
    REP --> RF["RF and/or APRS-IS"]
```

## Sensor slots (Sensors page)

Each slot has: **On**, **Type** (fills name and unit), **Name**, **Unit**, **Port**, **Addr/Reg/GPIO**,
**Sample** (s), **Average** (s), and the equation **a·v² + b·v + c**. Changing a slot needs a reboot when
it starts or stops `taskSensor` (the task is created at boot only if at least one slot is on).

### Ports with a reader in the code

| Port | Reads | Source |
|---|---|---|
| `BME280_I2C0` / `BME280_I2C1` | Temperature, humidity, pressure | `src/sensor.cpp` |
| `BMP280_I2C0` / `BMP280_I2C1` | Temperature, pressure | |
| `SI7021_I2C0` / `SI7021_I2C1` | Temperature, humidity | |
| `SHTxx_I2C0` / `SHTxx_I2C1` | Temperature, humidity (Sensirion arduino-sht) | |
| `CCS811_I2C0` / `CCS811_I2C1` | CO2, TVOC | |
| `DS1820_1Wire` | DS18B20 temperature; needs **Modules → 1-Wire bus** enabled | |
| `ADC` | Analog input; the address is the GPIO | |
| `COUNTER_0` / `COUNTER_1` | Pulses on a GPIO (rising edge interrupt), e.g. rain gauge, anemometer | |
| `LOGIC` | Digital input state | |
| `M701_Modbus`, `M702_Modbus` | Air-quality modules over Modbus | |
| `PZEM` | Voltage, current, power, energy, frequency, power factor (Modbus) | |
| `MODBUS_16Bit` / `MODBUS_32Bit` | Any Modbus register | |
| `GNSS_NUM` / `GNSS_HDOP` | Satellites in use / HDOP | |
| `SYS_BAT` | Battery voltage | |
| `CPU_TEMP` | ESP32 internal temperature | |

`UART0_CSV`, `UART1_CSV`, `I2C_0` and `I2C_1` appear in the port list but have no reader in
`getSensor()`: they log "Sensor Not config" and produce no value.

Modbus needs **Modules → Modbus** (port, slave address, DE GPIO for an RS-485 driver). I2C 1 needs
**Modules → I2C 1** enabled with its pins.

## Weather settings (Weather page)

| Section | Field | Key | Default |
|---|---|---|---|
| Station | Enable | `wxEn` | Off |
| | Callsign / SSID | `wxMycall` / `wxSSID` | NOCALL / 13 |
| | Object name | `wxObject` | empty (3–9 characters to send as object/item) |
| | PATH | `wxPath` | WIDE2-1 |
| | Comment | `wxComment` | `WX MODE` |
| | Time stamp | `wxTime` | Off |
| Position | Interval | `wxInv` | 600 s |
| | Location | `wxGPS` | Fixed |
| | Send to RF / Send to Internet | `wxTx2rf` / `wxTx2inet` | On / On |
| | Latitude, Longitude, Altitude | `wxLAT`, `wxLON`, `wxALT` | placeholder, 0 |
| Sensors | For each of the 26 weather values: Use, Sensor (SENSOR#1–10), Sample/Average | `wxSenEn`, `wxSenCH`, `wxSenAvg` | All off |

The 26 weather values: wind course, wind speed, wind gust, temperature, rain 1 h, rain 24 h, rain since
midnight, humidity, barometric pressure, luminosity, snow, soil temperature, soil humidity, water
temperature, water TDS, water level, PM2.5, PM10, CO2, CH2O, TVOC, UV, sound, battery voltage, battery
current, solar voltage.

The report uses the standard APRS weather fields (`ddd/sss gGGG tTTT rRRR pPPP PPPP hHH bBBBBB ...`);
values not configured are sent as dots. Units are converted to APRS units (for example km/h to mph,
°C to °F). Source: `src/weather.cpp`, `src/main.cpp` `wx_report()`.

## Example: BME280 on I2C 0

| Page | Field | Value |
|---|---|---|
| Sensors, slot 1 | On, Type, Port, Address | On, TEMPERATURE, `BME280_I2C0`, 118 (0x76) |
| Sensors, slot 2 | On, Type, Port, Address | On, HUMIDITY, `BME280_I2C0`, 118 |
| Sensors, slot 3 | On, Type, Port, Address | On, PRESSURE, `BME280_I2C0`, 118 |
| Weather | Temperature / Humidity / Barometric | Use on, SENSOR#1 / #2 / #3 |
| Weather | Enable, Callsign, SSID | On, your call, -13 |

The page fills address 118 when a BME280/BMP280 port is selected (`portAddress()` in `web/hw.js`).
Use the address your module actually answers on (**Diagnostics → I2C 0** lists the devices found at
start).

## CPU temperature

The dashboard shows the ESP32 chip temperature and an estimated air temperature
(`air = chip × gain + offset`, set on **Modules → CPU temperature**, default gain 1, offset −30 °C). The
chip runs 10–40 °C above the air, so the estimate is rough until you calibrate it with a thermometer. On
the classic ESP32 the internal sensor is undocumented and gives readings on some chips only. For real
temperature measurement use an external sensor.

## Limitations

- Hardware sensor drivers come from the original firmware. This wiki confirms they are in the code, not
  that each one was tested on hardware.
- Sensor tasks start only at boot.

## Related pages

[Telemetry](EN-Telemetry) · [Hardware Wiring](EN-Hardware-Wiring) · [Configuration Reference](EN-Configuration-Reference)
