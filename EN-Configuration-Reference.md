**English** | [Español](ES-Referencia-de-Configuracion)

# Configuration Reference

Every setting of the station, as stored in `/default.cfg` and exchanged by the web API
(`GET` / `POST /api/config`). The tables were generated from the source code:
`configToJson()` in `src/config.cpp` (key → firmware field) and `defaultConfig()` in `src/main.cpp`
(factory default).

## How to read the tables

- **Key**: JSON key in `/default.cfg` and in the API. Some keys keep historic spellings
  (`inet2rfFiltger`, `vpnNetmark`); use them exactly as written.
- **Firmware field**: member of `Configuration` in `include/config.h`.
- **Default**: value written by `defaultConfig()`, as it appears in the source (C literals: `\>` is the
  two-character symbol `\>`). Several values separated by `/` are defaults for different boards, in
  the order they appear in the code: ESP32-C3 / T-TWR / ESP32-S3 / classic ESP32 (see
  [Hardware Wiring](EN-Hardware-Wiring)). An empty default means the field is not set by
  `defaultConfig()` (zero, empty, or a fallback applied when loading).
- **(array)**: a JSON array; for example `WiFiSTA` holds `[enable, ssid, password]` × 5 and `Sensor`
  holds 11 values × 10 sensors.
- Secrets (`WiFiAP_PASS`, WiFi client passwords, `httpPass`, `vpnPriKey`, `msgAESKey`, `pppPin`) are
  returned by the API as `********`. Sending the mask back keeps the stored value.

## Changing settings from a script

The API applies a **partial** JSON object: only the keys you send. Unknown keys and values of the wrong
JSON type are ignored.

```bash
# read
curl -u admin:yourpassword http://192.168.4.1/api/config -o config.json

# change two settings (applied and saved; the answer says whether a restart is needed)
curl -u admin:yourpassword -H "Content-Type: application/json" \
     -d '{"digiEn":true,"digiDelay":0}' http://192.168.4.1/api/config
```

> [!TIP]
> On Windows, write the JSON to a UTF-8 file and send it with `--data-binary @file.json`: some consoles
> mangle characters such as `°` or `µ` used in sensor units.

## Storage

```mermaid
flowchart LR
    WEB["POST /api/config<br/>(partial JSON)"] --> APPLY["configApplyPatch():<br/>known keys, same JSON type,<br/>masked secrets kept"]
    APPLY --> RAM["Configuration in RAM"]
    RAM --> SAVE["saveConfiguration()"]
    SAVE --> TMP["write /default.cfg.tmp"]
    TMP --> VER{"size and JSON<br/>parse OK?"}
    VER -- no --> FAIL["remove .tmp<br/>keep old file"]
    VER -- yes --> ROT["/default.cfg → /default.cfg.bak"]
    ROT --> REN["/default.cfg.tmp → /default.cfg"]
    BOOT["Boot"] --> LOAD{"load /default.cfg"}
    LOAD -- OK --> RAM
    LOAD -- "missing/corrupt" --> BAK{"load .bak"}
    BAK -- OK --> RESTORE["rewrite /default.cfg"] --> RAM
    BAK -- no --> DEF["defaultConfig()"] --> RAM
```

A power cut while saving leaves either the old file or the new one, never a truncated one
(`src/config.cpp`). Other small state lives in NVS (`Preferences`): the supervisor's last restart reason
and the start cause before a full reset.

## All settings

### iGate

| Key | Firmware field | Default |
|---|---|---|
| `igateEn` | `igate_en` | `false` |
| `igateBcn` | `igate_bcn` | `false` |
| `igateTime` | `igate_timestamp` | `false` |
| `rf2inet` | `rf2inet` | `true` |
| `inet2rf` | `inet2rf` | `false` |
| `igatePos2rf` | `igate_loc2rf` | `false` |
| `igatePos2inet` | `igate_loc2inet` | `true` |
| `rf2inetFilter` | `rf2inetFilter` | `0xFFFF` |
| `inet2rfFiltger` | `inet2rfFilter` | `4 (Message)` |
| `inet2rfLog` | `inet2rf_log` | `false` |
| `inet2rfRate` | `inet2rf_rate` | `4` |
| `igateSSID` | `aprs_ssid` | `1` |
| `igatePort` | `aprs_port` | `14580` |
| `igateMycall` | `aprs_mycall` | `"NOCALL"` |
| `igateHost` | `aprs_host` | `"rotate.aprs2.net"` |
| `igateFilter` | `aprs_filter` | `"m/10"` |
| `igateGPS` | `igate_gps` | `false` |
| `igateLAT` | `igate_lat` | `-40.763` |
| `igateLON` | `igate_lon` | `-71.635` |
| `igateALT` | `igate_alt` | `0` |
| `igateINV` | `igate_interval` | `600` |
| `igateSymbol` | `igate_symbol` | `"A&"` |
| `igateObject` | `igate_object` |  |
| `igatePHG` | `igate_phg` |  |
| `igatePath` | `igate_path` | `17` |
| `igateComment` | `igate_comment` | `""` |
| `igateSTSIntv` | `igate_sts_interval` | `1800` |
| `igateStatus` | `igate_status` | `project URL` |
| `igateTlmAvg` | `(array)` |  |
| `igateTlmSen` | `(array)` |  |
| `igateTlmPrec` | `(array)` |  |
| `igateTlmOffset` | `(array)` |  |
| `igateTlmPARM` | `(array)` |  |
| `igateTlmUNIT` | `(array)` |  |
| `igateTlmEQNS` | `(array)` |  |
| `igateTlmInv` | `igate_tlm_interval` | `0` |

### Modules: radio wiring

| Key | Firmware field | Default |
|---|---|---|
| `rfTx` | `rf_tx_gpio` | `-1 / 39 / 17 / 13` |
| `rfRx` | `rf_rx_gpio` | `-1 / 48 / 18 / 14` |
| `rfSQL` | `rf_sql_gpio` | `-1` |
| `rfPD` | `rf_pd_gpio` | `-1 / 40 / 4 / 27` |
| `rfPWR` | `rf_pwr_gpio` | `-1 / 38` |
| `rfPTT` | `rf_ptt_gpio` | `3 / 41 / 5 / 32` |
| `rfSQLAct` | `rf_sql_active` | `0` |
| `rfPDAct` | `rf_pd_active` | `1` |
| `rfPWRAct` | `rf_pwr_active` | `1` |
| `rfPTTAct` | `rf_ptt_active` | `0 / 1` |
| `adcAtten` | `adc_atten` | `0 / 4` |
| `adcOffset` | `adc_dc_offset` | `600` |
| `rfBaudrate` | `rf_baudrate` | `9600` |

### Radio and modem

| Key | Firmware field | Default |
|---|---|---|
| `txTimeSlot` | `tx_timeslot` | `2000` |
| `fx25Mode` | `fx25_mode` | `2` |
| `rfEnable` | `rf_en` | `false / true` |
| `rfRssiPoll` | `rf_rssi_poll` | `true` |
| `rfType` | `rf_type` | `1 (SA868_VHF)` |
| `rfModem` | `modem_type` | `1` |
| `rfPreamble` | `preamble` | `3` |
| `rfFreqRX` | `freq_rx` | `144.3900` |
| `rfFreqTX` | `freq_tx` | `144.3900` |
| `rfToneRX` | `tone_rx` | `0` |
| `rfToneTX` | `tone_tx` | `0` |
| `rfSql` | `sql_level` | `1` |
| `rfVolume` | `volume` | `6` |
| `rfBand` | `band` | `0` |
| `rfPwr` | `rf_power` | `false (LOW)` |
| `audioLPF` | `audio_lpf` | `false` |

### Digipeater

| Key | Firmware field | Default |
|---|---|---|
| `digiEn` | `digi_en` | `false` |
| `digiAuto` | `digi_auto` | `false` |
| `digiPos2rf` | `digi_loc2rf` | `true` |
| `digiPos2inet` | `digi_loc2inet` | `false` |
| `digiTime` | `digi_timestamp` | `false` |
| `digiSSID` | `digi_ssid` | `3` |
| `digiMycall` | `digi_mycall` | `"NOCALL"` |
| `digiPath` | `digi_path` | `17` |
| `digiDelay` | `digi_delay` | `0` |
| `digiFilter` | `digiFilter` | `all APRS types` |
| `digiBcn` | `digi_bcn` |  |
| `digiAlt` | `digi_alt` | `0` |
| `digiGPS` | `digi_gps` | `false` |
| `digiLAT` | `digi_lat` | `-40.763` |
| `digiLON` | `digi_lon` | `-71.635` |
| `digiINV` | `digi_interval` | `600` |
| `digiSymbol` | `digi_symbol` | `"A#"` |
| `digiPHG` | `digi_phg` |  |
| `digiComment` | `digi_comment` | `""` |
| `digiSTSIntv` | `digi_sts_interval` | `1800` |
| `digiStatus` | `digi_status` | `project URL` |
| `digiTlmAvg` | `(array)` |  |
| `digiTlmSen` | `(array)` |  |
| `digiTlmPrec` | `(array)` |  |
| `digiTlmOffset` | `(array)` |  |
| `digiTlmPARM` | `(array)` |  |
| `digiTlmUNIT` | `(array)` |  |
| `digiTlmEQNS` | `(array)` |  |
| `digiTlmInv` | `digi_tlm_interval` | `0` |

### Tracker

| Key | Firmware field | Default |
|---|---|---|
| `trkEn` | `trk_en` | `false` |
| `trkPos2rf` | `trk_loc2rf` | `true` |
| `trkPos2inet` | `trk_loc2inet` | `false` |
| `trkTime` | `trk_timestamp` | `false` |
| `trkSSID` | `trk_ssid` | `7` |
| `trkMycall` | `trk_mycall` | `"NOCALL"` |
| `trkPath` | `trk_path` | `19` |
| `trkGPS` | `trk_gps` | `false` |
| `trkLAT` | `trk_lat` | `-40.763` |
| `trkLON` | `trk_lon` | `-71.635` |
| `trkALT` | `trk_alt` | `0` |
| `trkINV` | `trk_interval` | `600` |
| `trkSmart` | `trk_smartbeacon` | `true` |
| `trkCompress` | `trk_compress` | `true` |
| `trkOptAlt` | `trk_altitude` | `true` |
| `trkLog` | `trk_log` | `true` |
| `trkOptRSSI` | `trk_rssi` | `false` |
| `trkLSpeed` | `trk_lspeed` | `5` |
| `trkHSpeed` | `trk_hspeed` | `120` |
| `trkMaxInv` | `trk_maxinterval` | `30` |
| `trkMinInv` | `trk_mininterval` | `5` |
| `trkMinDir` | `trk_minangle` | `25` |
| `trkSlowInv` | `trk_slowinterval` | `600` |
| `trkSymbol` | `trk_symbol` | `"/["` |
| `trkSymbolMove` | `trk_symmove` | `"/>"` |
| `trkSymbolStop` | `trk_symstop` | `"\\>"` |
| `trkItem` | `trk_item` |  |
| `trkComment` | `trk_comment` | `""` |
| `trkSTSIntv` | `trk_sts_interval` | `1800` |
| `trkStatus` | `trk_status` | `project URL` |
| `trkTlmAvg` | `(array)` |  |
| `trkTlmSen` | `(array)` |  |
| `trkTlmPrec` | `(array)` |  |
| `trkTlmOffset` | `(array)` |  |
| `trkTlmPARM` | `(array)` |  |
| `trkTlmUNIT` | `(array)` |  |
| `trkTlmEQNS` | `(array)` |  |
| `trkMicEType` | `trk_mice_type` | `7` |
| `trkTlmInv` | `trk_tlm_interval` | `0` |

### Weather

| Key | Firmware field | Default |
|---|---|---|
| `wxEn` | `wx_en` | `false` |
| `wxTx2rf` | `wx_2rf` | `true` |
| `wxTx2inet` | `wx_2inet` | `true` |
| `wxTime` | `wx_timestamp` |  |
| `wxSSID` | `wx_ssid` | `13` |
| `wxMycall` | `wx_mycall` | `"NOCALL"` |
| `wxPath` | `wx_path` | `17` |
| `wxGPS` | `wx_gps` | `false` |
| `wxLAT` | `wx_lat` | `-40.763` |
| `wxLON` | `wx_lon` | `-71.635` |
| `wxALT` | `wx_alt` | `0` |
| `wxInv` | `wx_interval` | `600` |
| `wxFlage` | `wx_flage` | `0` |
| `wxObject` | `wx_object` |  |
| `wxComment` | `wx_comment` | `"WX MODE"` |
| `wxSenEn` | `(array)` |  |
| `wxSenAvg` | `(array)` |  |
| `wxSenCH` | `(array)` |  |

### System telemetry

| Key | Firmware field | Default |
|---|---|---|
| `tlmEn` | `tlm0_en` | `false` |
| `tlmTx2rf` | `tlm0_2rf` | `true` |
| `tlmTx2inet` | `tlm0_2inet` | `true` |
| `tlmSSID` | `tlm0_ssid` | `0` |
| `tlmMycall` | `tlm0_mycall` | `"NOCALL"` |
| `tlmPath` | `tlm0_path` | `0` |
| `tlmInfoInv` | `tlm0_info_interval` | `3600` |
| `tlmDataInv` | `tlm0_data_interval` | `600` |
| `tlmComment` | `tlm0_comment` | `"SYSTEM STATUS"` |
| `tlmBIT` | `tlm0_BITS_Active` | `0xFF` |
| `tlmEQNS` | `(array)` |  |
| `tlmPARM` | `(array)` |  |
| `tlmUNIT` | `(array)` |  |
| `tlmDataCH` | `(array)` |  |

### Objects

| Key | Firmware field | Default |
|---|---|---|
| `objEn` | `(array)` |  |
| `objName` | `(array)` |  |
| `objLat` | `(array)` |  |
| `objLon` | `(array)` |  |
| `objSym` | `(array)` |  |
| `objCmt` | `(array)` |  |
| `objInv` | `(array)` |  |
| `objPath` | `(array)` |  |
| `objRF` | `(array)` |  |
| `objIS` | `(array)` |  |
| `objExp` | `(array)` |  |
| `objStart` | `(array)` |  |

### Messages

| Key | Firmware field | Default |
|---|---|---|
| `msgEnable` | `msg_enable` | `true` |
| `msgMycall` | `msg_mycall` | `"NOCALL"` |
| `msgRf` | `msg_rf` | `true` |
| `msgInet` | `msg_inet` | `true` |
| `msgPath` | `msg_path` | `9` |
| `msgEncrypt` | `msg_encrypt` | `false` |
| `msgAESKey` | `msg_key` | `"8EC8233E91D59B0164C24E771BA66307"` |
| `msgRetry` | `msg_retry` | `3` |
| `msgInterval` | `msg_interval` | `30` |

### WiFi and Bluetooth

| Key | Firmware field | Default |
|---|---|---|
| `WiFiMode` | `wifi_mode` | `3 (AP+STA)` |
| `WiFiPwr` | `wifi_power` | `74` |
| `WiFiAPCH` | `wifi_ap_ch` | `6` |
| `WiFiAP_SSID` | `wifi_ap_ssid` | `"ESP32APRS_Audio"` |
| `WiFiAP_PASS` | `wifi_ap_pass` | `"esp32aprs"` |
| `WiFiSTA` | `(array)` |  |
| `btSlave` | `bt_slave` | `false` |
| `btMaster` | `bt_master` | `false` |
| `btMode` | `bt_mode` | `1` |
| `btPower` | `bt_power` | `3` |
| `btPin` | `bt_pin` | `0` |
| `btName` | `bt_name` | `"ESP32APRS_Audio"` |
| `btUUID` | `bt_uuid` | `"00000001-ba2a-46c9-ae49-01b0961f68bb"` |
| `btUUIDRx` | `bt_uuid_rx` | `"00000002-ba2a-46c9-ae49-01b0961f68bb"` |
| `btUUIDTx` | `bt_uuid_tx` | `"00000003-ba2a-46c9-ae49-01b0961f68bb"` |

### VPN

| Key | Firmware field | Default |
|---|---|---|
| `vpnEn` | `vpn` | `false` |
| `vpnPort` | `wg_port` | `51820` |
| `vpnPeer` | `wg_peer_address` |  |
| `vpnLocal` | `wg_local_address` | `"192.168.1.2"` |
| `vpnNetmark` | `wg_netmask_address` | `"255.255.255.0"` |
| `vpnGW` | `wg_gw_address` | `"192.168.1.1"` |
| `vpnPubKey` | `wg_public_key` | `""` |
| `vpnPriKey` | `wg_private_key` | `""` |

### Sensors

| Key | Firmware field | Default |
|---|---|---|
| `Sensor` | `(array)` |  |

### Modules (hardware)

| Key | Firmware field | Default |
|---|---|---|
| `gnssEn` | `gnss_enable` | `true / false` |
| `gnssCH` | `gnss_channel` | `2` |
| `gnssPPS` | `gnss_pps_gpio` |  |
| `gnssTCPPort` | `gnss_tcp_port` | `8080` |
| `gnssTCPHost` | `gnss_tcp_host` | `"192.168.0.1"` |
| `gnssAT` | `gnss_at_command` |  |
| `i2cEn` | `i2c_enable` | `true / false` |
| `i2cSDA` | `i2c_sda_pin` | `5 / 42 / 21 / 8 / -1` |
| `i2cSCK` | `i2c_sck_pin` | `6 / 41 / 22 / 9 / -1` |
| `i2cFreq` | `i2c_freq` | `400000` |
| `i2c1En` | `i2c1_enable` | `false` |
| `i2c1SDA` | `i2c1_sda_pin` | `-1` |
| `i2c1SCK` | `i2c1_sck_pin` | `-1` |
| `i2c1Freq` | `i2c1_freq` | `100000` |
| `oneWireEn` | `onewire_enable` | `false` |
| `oneWireIO` | `onewire_gpio` | `-1` |
| `uart0En` | `uart0_enable` | `false` |
| `uart0BR` | `uart0_baudrate` | `115200 / 9600` |
| `uart0TX` | `uart0_tx_gpio` | `43 / 1` |
| `uart0RX` | `uart0_rx_gpio` | `44 / 3` |
| `uart0RTS` | `uart0_rts_gpio` | `-1` |
| `uart1En` | `uart1_enable` | `false / true` |
| `uart1BR` | `uart1_baudrate` | `9600` |
| `uart1TX` | `uart1_tx_gpio` | `20 / 6 / 17 / 19` |
| `uart1RX` | `uart1_rx_gpio` | `21 / 5 / 18` |
| `uart1RTS` | `uart1_rts_gpio` | `-1` |
| `uart2En` | `uart2_enable` |  |
| `uart2BR` | `uart2_baudrate` |  |
| `uart2TX` | `uart2_tx_gpio` |  |
| `uart2RX` | `uart2_rx_gpio` |  |
| `modbusEn` | `modbus_enable` | `false` |
| `modbusAddr` | `modbus_address` | `0` |
| `modbusCh` | `modbus_channel` | `0` |
| `modbusDE` | `modbus_de_gpio` | `-1` |
| `cnt0En` | `counter0_enable` | `false` |
| `cnt0Act` | `counter0_active` | `0` |
| `cnt0IO` | `counter0_gpio` | `-1` |
| `cnt1En` | `counter1_enable` | `false` |
| `cnt1Act` | `counter1_active` | `0` |
| `cnt1IO` | `counter1_gpio` | `-1` |
| `extTNCEn` | `ext_tnc_enable` | `false` |
| `extTNCCh` | `ext_tnc_channel` | `0` |
| `extTNCMode` | `ext_tnc_mode` | `2` |
| `cpuTempGain` | `cpu_temp_gain` | `1.0f` |
| `cpuTempOffset` | `cpu_temp_offset` | `-30.0` |
| `pppEn` | `ppp_enable` | `false` |
| `pppAPN` | `ppp_apn` | `"internet"` |
| `pppRST` | `ppp_rst_gpio` | `-1` |
| `pppRSTAct` | `ppp_rst_active` | `0` |
| `pppTX` | `ppp_tx_gpio` | `-1` |
| `pppRX` | `ppp_rx_gpio` | `-1` |
| `pppRTS` | `ppp_rts_gpio` | `-1` |
| `pppDTR` | `ppp_dtr_gpio` | `-1` |
| `pppCTS` | `ppp_cts_gpio` | `-1` |
| `pppRI` | `ppp_ri_gpio` | `-1` |
| `pppPWR` | `ppp_pwr_gpio` | `-1` |
| `pppPWRAct` | `ppp_pwr_active` | `1` |
| `pppRSTDelay` | `ppp_rst_delay` | `1000` |
| `pppPin` | `ppp_pin` | `"0000"` |
| `pppSerial` | `ppp_serial` | `0` |
| `pppSerialBaudrate` | `ppp_serial_baudrate` | `115200` |
| `pppModel` | `ppp_model` |  |
| `pppFlow` | `ppp_flow_ctrl` |  |
| `pppGNSS` | `ppp_gnss` |  |
| `pppNAPT` | `ppp_napt` |  |
| `cmdOnMqtt` | `at_cmd_mqtt` |  |
| `cmdOnMsg` | `at_cmd_msg` |  |
| `cmdOnBluetooth` | `at_cmd_bluetooth` |  |
| `cmdOnUart` | `at_cmd_uart` |  |
| `kissTcpEn` | `kiss_tcp_en` | `false` |
| `kissTcpTx` | `kiss_tcp_tx` | `false` |
| `kissTcpPort` | `kiss_tcp_port` | `8001` |

### System

| Key | Firmware field | Default |
|---|---|---|
| `cpuFreq` | `cpuFreq` | `240 / 160` |
| `syncTime` | `synctime` | `true` |
| `timeZone` | `timeZone` | `-3` |
| `ntpHost` | `ntp_host` | `"pool.ntp.org"` |
| `dspEn` | `oled_enable` | `true / false` |
| `dspTOut` | `oled_timeout` | `60` |
| `dspDim` | `dim` | `0` |
| `dspContrast` | `contrast` | `0` |
| `dspBright` | `disp_brightness` | `250` |
| `dspStartUp` | `startup` | `0` |
| `dspDelay` | `dispDelay` | `3` |
| `dspRotate` | `disp_rotate` |  |
| `dspDxFilter` | `filterDistant` | `0` |
| `dspHUp` | `h_up` | `true` |
| `dspTX` | `tx_display` | `true` |
| `dspRX` | `rx_display` | `true` |
| `dspFilter` | `dispFilter` | `FILTER_OBJECT \| FILTER_ITEM \| FILTER_MESSAGE \| FILTER_MICE \| FILTER_POSITION \| FILTER_WX \| FILTER_STATUS \| FILTER_BUOY \| FILTER_QUERY` |
| `dspRF` | `dispRF` | `true` |
| `dspINET` | `dispINET` | `false` |
| `dspFlip` | `disp_flip` | `false` |
| `httpUser` | `http_username` | `"admin"` |
| `httpPass` | `http_password` | `"admin"` |
| `path` | `(array)` |  |
| `pwrEn` | `pwr_en` | `false` |
| `pwrMode` | `pwr_mode` | `0 (A)` |
| `pwrSleep` | `pwr_sleep_interval` | `600` |
| `pwrStanby` | `pwr_stanby_delay` | `30` |
| `pwrSleepAct` | `pwr_sleep_activate` | `129` |
| `pwrIO` | `pwr_gpio` | `-1` |
| `pwrIOAct` | `pwr_active` | `1` |
| `logFile` | `log` | `0` |
| `hostName` | `host_name` | `"ESP32APRS_Audio"` |
| `resetTimeout` | `reset_timeout` |  |

## Related pages

[Web Interface](EN-Web-Interface) · [Advanced Configuration](EN-Advanced-Configuration) ·
[Security and Reliability](EN-Security-and-Reliability)
