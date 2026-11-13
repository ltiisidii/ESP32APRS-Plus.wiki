[English](EN-Configuration-Reference) | **Español**

# Referencia de configuración

Todas las opciones de la estación, tal como se guardan en `/default.cfg` y como las intercambia la API web
(`GET` / `POST /api/config`). Las tablas se generaron a partir del código fuente: `configToJson()` en
`src/config.cpp` (clave → campo del firmware) y `defaultConfig()` en `src/main.cpp` (valor de fábrica).

## Cómo leer las tablas

- **Clave**: clave JSON en `/default.cfg` y en la API. Algunas claves conservan grafías históricas
  (`inet2rfFiltger`, `vpnNetmark`); usalas exactamente como están escritas.
- **Campo del firmware**: miembro de `Configuration` en `include/config.h`.
- **Por defecto**: valor que escribe `defaultConfig()`, tal como aparece en el código (literales de C:
  `\>` es el símbolo de dos caracteres `\>`). Varios valores separados por `/` son los valores de
  distintas placas, en el orden en que aparecen en el código: ESP32-C3 / T-TWR / ESP32-S3 / ESP32 clásico
  (ver [Cableado del hardware](ES-Cableado-de-Hardware)). Un valor vacío significa que `defaultConfig()` no
  lo fija (cero, vacío, o un valor de respaldo aplicado al cargar).
- **(array)**: un arreglo JSON; por ejemplo `WiFiSTA` guarda `[habilitada, ssid, contraseña]` × 5 y
  `Sensor` guarda 11 valores × 10 sensores.
- Los secretos (`WiFiAP_PASS`, contraseñas de las redes cliente, `httpPass`, `vpnPriKey`, `msgAESKey`,
  `pppPin`) la API los devuelve como `********`. Si se reenvía la máscara, se conserva el valor guardado.

## Cambiar opciones desde un script

La API aplica un objeto JSON **parcial**: solo las claves que envíes. Las claves desconocidas y los valores
de tipo JSON incorrecto se ignoran.

```bash
# leer
curl -u admin:tucontraseña http://192.168.4.1/api/config -o config.json

# cambiar dos opciones (se aplican y se guardan; la respuesta dice si hace falta reiniciar)
curl -u admin:tucontraseña -H "Content-Type: application/json" \
     -d '{"digiEn":true,"digiDelay":0}' http://192.168.4.1/api/config
```

> [!TIP]
> En Windows, escribí el JSON en un archivo UTF-8 y envialo con `--data-binary @archivo.json`: algunas
> consolas alteran caracteres como `°` o `µ` usados en las unidades de los sensores.

## Almacenamiento

```mermaid
flowchart LR
    WEB["POST /api/config<br/>(JSON parcial)"] --> APPLY["configApplyPatch():<br/>claves conocidas, mismo tipo JSON,<br/>secretos enmascarados se conservan"]
    APPLY --> RAM["Configuración en RAM"]
    RAM --> SAVE["saveConfiguration()"]
    SAVE --> TMP["escribe /default.cfg.tmp"]
    TMP --> VER{"¿tamaño y JSON<br/>correctos?"}
    VER -- no --> FAIL["borra .tmp<br/>conserva el archivo anterior"]
    VER -- sí --> ROT["/default.cfg → /default.cfg.bak"]
    ROT --> REN["/default.cfg.tmp → /default.cfg"]
    BOOT["Arranque"] --> LOAD{"carga /default.cfg"}
    LOAD -- OK --> RAM
    LOAD -- "falta/corrupto" --> BAK{"carga .bak"}
    BAK -- OK --> RESTORE["reescribe /default.cfg"] --> RAM
    BAK -- no --> DEF["defaultConfig()"] --> RAM
```

Un corte de energía durante el guardado deja el archivo viejo o el nuevo, nunca uno truncado
(`src/config.cpp`). Otros datos pequeños viven en NVS (`Preferences`): el motivo del último reinicio del
supervisor y la causa de arranque antes de un reset completo.

## Todas las opciones

### iGate

| Clave | Campo del firmware | Por defecto |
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
| `igateStatus` | `igate_status` | `URL del proyecto` |
| `igateTlmAvg` | `(array)` |  |
| `igateTlmSen` | `(array)` |  |
| `igateTlmPrec` | `(array)` |  |
| `igateTlmOffset` | `(array)` |  |
| `igateTlmPARM` | `(array)` |  |
| `igateTlmUNIT` | `(array)` |  |
| `igateTlmEQNS` | `(array)` |  |
| `igateTlmInv` | `igate_tlm_interval` | `0` |

### Modules: cableado de la radio

| Clave | Campo del firmware | Por defecto |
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

### Radio y módem

| Clave | Campo del firmware | Por defecto |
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

| Clave | Campo del firmware | Por defecto |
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
| `digiFilter` | `digiFilter` | `todos los tipos APRS` |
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
| `digiStatus` | `digi_status` | `URL del proyecto` |
| `digiTlmAvg` | `(array)` |  |
| `digiTlmSen` | `(array)` |  |
| `digiTlmPrec` | `(array)` |  |
| `digiTlmOffset` | `(array)` |  |
| `digiTlmPARM` | `(array)` |  |
| `digiTlmUNIT` | `(array)` |  |
| `digiTlmEQNS` | `(array)` |  |
| `digiTlmInv` | `digi_tlm_interval` | `0` |

### Tracker

| Clave | Campo del firmware | Por defecto |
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
| `trkStatus` | `trk_status` | `URL del proyecto` |
| `trkTlmAvg` | `(array)` |  |
| `trkTlmSen` | `(array)` |  |
| `trkTlmPrec` | `(array)` |  |
| `trkTlmOffset` | `(array)` |  |
| `trkTlmPARM` | `(array)` |  |
| `trkTlmUNIT` | `(array)` |  |
| `trkTlmEQNS` | `(array)` |  |
| `trkMicEType` | `trk_mice_type` | `7` |
| `trkTlmInv` | `trk_tlm_interval` | `0` |

### Meteorología

| Clave | Campo del firmware | Por defecto |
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

### Telemetría del sistema

| Clave | Campo del firmware | Por defecto |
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

### Objetos

| Clave | Campo del firmware | Por defecto |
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

### Mensajes

| Clave | Campo del firmware | Por defecto |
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

### WiFi y Bluetooth

| Clave | Campo del firmware | Por defecto |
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

| Clave | Campo del firmware | Por defecto |
|---|---|---|
| `vpnEn` | `vpn` | `false` |
| `vpnPort` | `wg_port` | `51820` |
| `vpnPeer` | `wg_peer_address` |  |
| `vpnLocal` | `wg_local_address` | `"192.168.1.2"` |
| `vpnNetmark` | `wg_netmask_address` | `"255.255.255.0"` |
| `vpnGW` | `wg_gw_address` | `"192.168.1.1"` |
| `vpnPubKey` | `wg_public_key` | `""` |
| `vpnPriKey` | `wg_private_key` | `""` |

### Sensores

| Clave | Campo del firmware | Por defecto |
|---|---|---|
| `Sensor` | `(array)` |  |

### Modules (hardware)

| Clave | Campo del firmware | Por defecto |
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

### Sistema

| Clave | Campo del firmware | Por defecto |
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

## Páginas relacionadas

[Interfaz web](ES-Interfaz-Web) · [Configuración avanzada](ES-Configuracion-Avanzada) ·
[Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad)
