[English](Home) | **Español**

# Wiki de ESP32APRS_Audio

ESP32APRS_Audio es una estación APRS para chips Espressif ESP32 con **módem por software**: el propio ESP32
genera y decodifica el audio AFSK, así que la única interfaz con la radio es audio de parlante hacia el
ESP32, audio de micrófono hacia la radio y una línea de PTT. Una misma placa puede funcionar como
**iGate**, **digipeater**, **tracker**, **estación meteorológica** y fuente de **telemetría**, y se configura
desde un navegador web.

Esta wiki documenta el fork mantenido por Jonatan, LU6EWB:
[ltiisidii/ESP32APRS_Audio](https://github.com/ltiisidii/ESP32APRS_Audio). El firmware fue creado por
Somkiat Nakhonthai, HS5TQA ([nakhonthai/ESP32APRS_Audio](https://github.com/nakhonthai/ESP32APRS_Audio)).
El objetivo del fork son estaciones que funcionan solas durante mucho tiempo (por ejemplo un digipeater o
un iGate en un cerro).

> [!NOTE]
> Todo en esta wiki se escribió a partir del código fuente del firmware (`master`, versión 1.8d más los
> cambios incorporados después). Cuando algo no se confirmó en hardware real, la página lo dice. La lista
> completa está en [Estado de la documentación](ES-Estado-de-la-Documentacion).

## Por dónde empezar

| Quiero... | Leer |
|---|---|
| Saber qué hace el firmware | [Descripción general](ES-Descripcion-General), [Funciones](ES-Funciones) |
| Saber si mi placa está soportada | [Hardware soportado](ES-Hardware-Soportado) |
| Conectar una radio | [Cableado del hardware](ES-Cableado-de-Hardware), [Radio y módem](ES-Radio-y-Modem) |
| Instalar el firmware | [Instalación](ES-Instalacion) |
| Configurar una estación nueva | [Configuración inicial](ES-Configuracion-Inicial) |
| Armar un iGate | [iGate APRS](ES-APRS-iGate), [Conectividad APRS-IS](ES-Conectividad-APRS-IS) |
| Armar un digipeater | [Digipeater APRS](ES-APRS-Digipeater) |
| Resolver un problema | [Solución de problemas](ES-Solucion-de-Problemas), [Preguntas frecuentes](ES-Preguntas-Frecuentes) |
| Modificar el código | [Compilar desde el código](ES-Compilar-desde-el-Codigo), [Arquitectura](ES-Arquitectura), [Desarrollo](ES-Desarrollo) |

## Todas las páginas

**Primeros pasos**
[Descripción general](ES-Descripcion-General) ·
[Funciones](ES-Funciones) ·
[Hardware soportado](ES-Hardware-Soportado) ·
[Cableado del hardware](ES-Cableado-de-Hardware) ·
[Instalación](ES-Instalacion) ·
[Compilar desde el código](ES-Compilar-desde-el-Codigo) ·
[Configuración inicial](ES-Configuracion-Inicial) ·
[Interfaz web](ES-Interfaz-Web)

**APRS**
[Fundamentos de APRS](ES-Fundamentos-de-APRS) ·
[Radio y módem](ES-Radio-y-Modem) ·
[iGate APRS](ES-APRS-iGate) ·
[Digipeater APRS](ES-APRS-Digipeater) ·
[Tracker y GPS](ES-Tracker-y-GPS) ·
[Meteorología y sensores](ES-Meteorologia-y-Sensores) ·
[Telemetría](ES-Telemetria) ·
[Objetos APRS](ES-Objetos-APRS) ·
[Conectividad APRS-IS](ES-Conectividad-APRS-IS)

**Avanzado y mantenimiento**
[Configuración avanzada](ES-Configuracion-Avanzada) ·
[Referencia de configuración](ES-Referencia-de-Configuracion) ·
[Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) ·
[Actualizaciones OTA](ES-Actualizaciones-OTA) ·
[Arquitectura](ES-Arquitectura) ·
[Solución de problemas](ES-Solucion-de-Problemas) ·
[Preguntas frecuentes](ES-Preguntas-Frecuentes)

**Proyecto**
[Desarrollo](ES-Desarrollo) ·
[Cambios y atribución](ES-Cambios-y-Atribucion) ·
[Estado de la documentación](ES-Estado-de-la-Documentacion)

## Licencia y créditos

El firmware es software libre bajo la **GNU General Public License v3**
([LICENSE](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/LICENSE)). El firmware original y los
diseños de hardware ESP32DR son obra de
[HS5TQA](https://github.com/nakhonthai/ESP32APRS_Audio). El módem deriva de
[vp-digi](https://github.com/sq8vps/vp-digi) (SQ8VPS); el resto de los créditos está en
[Cambios y atribución](ES-Cambios-y-Atribucion).

## Nota sobre los términos

La interfaz web del firmware está en inglés. En estas páginas los nombres de menús, campos y botones se
dejan como aparecen en pantalla (por ejemplo **Modules → Radio wiring**) para que se puedan encontrar.
