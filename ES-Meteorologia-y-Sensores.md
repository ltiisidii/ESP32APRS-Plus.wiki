[English](EN-Weather-and-Sensors) | **Español**

# Estación meteorológica y sensores

## Para qué sirve

La página **Sensors** lee hasta **10 sensores externos** (temperatura, humedad, presión, tensión, ...). La
página **Weather** arma informes meteorológicos APRS con ellos, y las funciones de telemetría pueden
enviarlos como canales de telemetría ([Telemetría](ES-Telemetria)).

```mermaid
flowchart LR
    HW["Hardware de sensores<br/>I2C · 1-Wire · ADC · contador · Modbus · GNSS"] --> S["Página Sensors<br/>10 lugares: puerto, dirección,<br/>muestra s, promedio s, a·v²+b·v+c"]
    S --> TS["taskSensor<br/>(se inicia al arrancar si hay un lugar activo)"]
    TS --> V["Valores de muestra + promedio"]
    V --> WX["Página Weather:<br/>cada valor WX ← SENSOR#n"]
    V --> TLM["Canales de telemetría<br/>iGate / Digi / Tracker"]
    V --> WEB["/api/sensors<br/>(lecturas en vivo, cada 5 s)"]
    WX --> REP["wx_report()<br/>paquete meteorológico APRS"]
    REP --> RF["RF y/o APRS-IS"]
```

## Lugares de sensores (página Sensors)

Cada lugar tiene: **On**, **Type** (completa nombre y unidad), **Name**, **Unit**, **Port**,
**Addr/Reg/GPIO**, **Sample** (s), **Average** (s) y la ecuación **a·v² + b·v + c**. Cambiar un lugar
necesita reiniciar cuando inicia o detiene `taskSensor` (la tarea se crea al arrancar solo si hay al menos
un lugar activo).

### Puertos con lectura implementada en el código

| Puerto | Lee | Fuente |
|---|---|---|
| `BME280_I2C0` / `BME280_I2C1` | Temperatura, humedad, presión | `src/sensor.cpp` |
| `BMP280_I2C0` / `BMP280_I2C1` | Temperatura, presión | |
| `SI7021_I2C0` / `SI7021_I2C1` | Temperatura, humedad | |
| `SHTxx_I2C0` / `SHTxx_I2C1` | Temperatura, humedad (arduino-sht de Sensirion) | |
| `CCS811_I2C0` / `CCS811_I2C1` | CO2, TVOC | |
| `DS1820_1Wire` | Temperatura del DS18B20; necesita **Modules → 1-Wire bus** habilitado | |
| `ADC` | Entrada analógica; la dirección es el GPIO | |
| `COUNTER_0` / `COUNTER_1` | Pulsos en un GPIO (interrupción por flanco ascendente), p. ej. pluviómetro, anemómetro | |
| `LOGIC` | Estado de una entrada digital | |
| `M701_Modbus`, `M702_Modbus` | Módulos de calidad de aire por Modbus | |
| `PZEM` | Tensión, corriente, potencia, energía, frecuencia, factor de potencia (Modbus) | |
| `MODBUS_16Bit` / `MODBUS_32Bit` | Cualquier registro Modbus | |
| `GNSS_NUM` / `GNSS_HDOP` | Satélites en uso / HDOP | |
| `SYS_BAT` | Tensión de batería | |
| `CPU_TEMP` | Temperatura interna del ESP32 | |

`UART0_CSV`, `UART1_CSV`, `I2C_0` e `I2C_1` aparecen en la lista de puertos pero no tienen lectura en
`getSensor()`: registran "Sensor Not config" y no dan ningún valor.

Modbus necesita **Modules → Modbus** (puerto, dirección de esclavo, GPIO DE para un driver RS-485). I2C 1
necesita **Modules → I2C 1** habilitado con sus pines.

## Opciones meteorológicas (página Weather)

| Sección | Campo | Clave | Por defecto |
|---|---|---|---|
| Station | Enable | `wxEn` | Apagado |
| | Callsign / SSID | `wxMycall` / `wxSSID` | NOCALL / 13 |
| | Object name | `wxObject` | vacío (3–9 caracteres para enviarlo como objeto/ítem) |
| | PATH | `wxPath` | WIDE2-1 |
| | Comment | `wxComment` | `WX MODE` |
| | Time stamp | `wxTime` | Apagado |
| Position | Interval | `wxInv` | 600 s |
| | Location | `wxGPS` | Fixed |
| | Send to RF / Send to Internet | `wxTx2rf` / `wxTx2inet` | Encendido / Encendido |
| | Latitude, Longitude, Altitude | `wxLAT`, `wxLON`, `wxALT` | de relleno, 0 |
| Sensors | Para cada uno de los 26 valores: Use, Sensor (SENSOR#1–10), Sample/Average | `wxSenEn`, `wxSenCH`, `wxSenAvg` | Todos apagados |

Los 26 valores meteorológicos: dirección del viento, velocidad del viento, ráfaga, temperatura, lluvia
1 h, lluvia 24 h, lluvia desde medianoche, humedad, presión barométrica, luminosidad, nieve, temperatura
del suelo, humedad del suelo, temperatura del agua, TDS del agua, nivel del agua, PM2.5, PM10, CO2, CH2O,
TVOC, UV, sonido, tensión de batería, corriente de batería, tensión solar.

El informe usa los campos meteorológicos estándar de APRS (`ddd/sss gGGG tTTT rRRR pPPP PPPP hHH bBBBBB
...`); los valores no configurados se envían como puntos. Las unidades se convierten a las de APRS (por
ejemplo km/h a mph, °C a °F). Fuente: `src/weather.cpp`, `src/main.cpp` `wx_report()`.

## Ejemplo: BME280 en I2C 0

| Página | Campo | Valor |
|---|---|---|
| Sensors, lugar 1 | On, Type, Port, Address | Encendido, TEMPERATURE, `BME280_I2C0`, 118 (0x76) |
| Sensors, lugar 2 | On, Type, Port, Address | Encendido, HUMIDITY, `BME280_I2C0`, 118 |
| Sensors, lugar 3 | On, Type, Port, Address | Encendido, PRESSURE, `BME280_I2C0`, 118 |
| Weather | Temperature / Humidity / Barometric | Use encendido, SENSOR#1 / #2 / #3 |
| Weather | Enable, Callsign, SSID | Encendido, tu indicativo, -13 |

La página completa la dirección 118 cuando se elige un puerto BME280/BMP280 (`portAddress()` en
`web/hw.js`). Usá la dirección en la que realmente responde tu módulo (**Diagnostics → I2C 0** lista los
dispositivos encontrados al arrancar).

## Temperatura de CPU

El dashboard muestra la temperatura del chip ESP32 y una temperatura del aire estimada
(`aire = chip × ganancia + offset`, se ajusta en **Modules → CPU temperature**, por defecto ganancia 1,
offset −30 °C). El chip trabaja 10–40 °C por encima del aire, así que la estimación es aproximada hasta que
la calibres con un termómetro. En el ESP32 clásico el sensor interno no está documentado y solo da lecturas
en algunos chips. Para medir temperatura de verdad, usá un sensor externo.

## Limitaciones

- Los drivers de sensores vienen del firmware original. Esta wiki confirma que están en el código, no que
  cada uno se haya probado en hardware.
- Las tareas de sensores solo se inician al arrancar.

## Páginas relacionadas

[Telemetría](ES-Telemetria) · [Cableado del hardware](ES-Cableado-de-Hardware) · [Referencia de configuración](ES-Referencia-de-Configuracion)
