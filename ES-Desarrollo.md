[English](EN-Development) | **Español**

# Desarrollo y contribuciones

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `src/` | Firmware de la estación (tareas, iGate, digi, API web, configuración, supervisor, ...) |
| `include/` | Headers; `web_assets.h` es generado |
| `lib/LibAPRS_ESP32/` | Módem, AX.25, FX.25, KISS |
| `lib/` (otras) | Librerías incluidas en el repo (AsyncTCP, ESPAsyncWebServer, drivers de pantalla, LittleFS, WireGuard, lwfec, ...) |
| `lib_extra/` | NuS-NimBLE-Serial (compilaciones con BLE) |
| `web/` | Código de la app web (HTML, CSS, JS sin frameworks) |
| `tools/embed_web.py` | Empaqueta `web/` dentro del firmware |
| `test/host/` | Tests de host, decodificador WAV, scripts de interoperabilidad con Dire Wolf |
| `docs/` | Plan de pruebas, tabla de migración de la interfaz web, imágenes del README |
| `doc/`, `image/` | Diseños de hardware e imágenes originales |
| `.github/workflows/build.yml` | CI: 13 compilaciones, tests de host, release en borrador con los tags |

Arquitectura: [Arquitectura](ES-Arquitectura). Compilación: [Compilar desde el código](ES-Compilar-desde-el-Codigo).

## Tests

### Tests de host (sin hardware)

`test/host/` compila el código **real** del firmware para una PC con AddressSanitizer y
UndefinedBehaviorSanitizer:

| Test | Cubre |
|---|---|
| `test_modem.cpp` | Lazo cerrado por el modulador y el demodulador reales: 1200, 300, 9600 bd, V.23, FX.25, TX de varias tramas, info larga, path de 8 saltos, tiempo máximo y aborto de TX, desborde de `millis()` |
| `test_noise.cpp` | Tasa de decodificación frente a ruido blanco |
| `test_config.cpp`, `test_config_api.cpp` | Guardado atómico con cortes de energía simulados; reglas de los parches de la API |
| `test_digi.cpp` | Reglas de path del digipeater |
| `test_supervisor.cpp` | Tiempos del supervisor (`svStalled()`) |
| `test_beacon_gap.cpp` | Separación estado/posición |
| `test_rfecho.cpp` | Detección del eco RF propio |

Cómo correrlos:

```bash
make -C test/host                 # Linux/macOS con gcc
make -C test/host T=config        # solo los tests cuyo nombre contiene "config"
```

```powershell
powershell -File test\host\run.ps1    # Windows, usa Docker (imagen gcc:13)
```

CI corre `make -C test/host` en cada push y pull request.

### Interoperabilidad y grabaciones

- `interop.sh` / `interop.ps1`: cada modo del módem contra Dire Wolf 1.6, en los dos sentidos.
- `wav_decode`: pasa grabaciones (p. ej. el WA8LMF TNC Test CD) por el demodulador del firmware.

Resultados publicados (de `test/host/README.md`, solo el demodulador, no la etapa de ADC del ESP32):

| Prueba | Este firmware | Dire Wolf 1.6 |
|---|---|---|
| 100 tramas con ruido creciente, AFSK 1200 | 75 | 67 |
| AFSK 300 | 66 | 68 |
| G3RUH 9600 | 44 | 61 |
| V.23 | 80 | 77 |
| FX.25 1200 | 97 | 76 |
| WA8LMF TNC Test CD pista 1 / pista 2 | 1006 / 997 | 993 / 988 |

### Plan de pruebas en hardware

[`docs/test-plan.md`](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/docs/test-plan.md):
decodificación con el CD de WA8LMF en la unidad real, funcionamiento prolongado, estrés y recuperación,
entorno físico, y una comparación lado a lado en el campo con un TNC dedicado (Kantronics KPC-3+).

## Cómo se hacen los cambios en este fork

- Un tema por rama y pull request, contra `master` de **ltiisidii/ESP32APRS_Audio** (revisá el *base
  repository* al abrir un pull request: en un fork, el valor por defecto es el proyecto original).
- Los 13 entornos tienen que compilar (CI lo verifica) y los tests de host tienen que pasar.
- Comentarios del código y documentación del repositorio en inglés.
- La interfaz web es HTML/CSS/JS plano sin recursos externos; nunca se quita una opción de la web sin un
  reemplazo (`docs/web-ui-migration.md` relaciona cada elemento viejo con su nuevo lugar).
- Las reglas del firmware que lo mantienen estable están en
  [Arquitectura](ES-Arquitectura#reglas-que-lo-mantienen-estable).

## Releases

1. Subir `VERSION_BUILD` en `platformio.ini`.
2. Crear el tag `v<versión><build>` (por ejemplo `v1.8e`) y subirlo.
3. CI compila todos los entornos y crea una release en **borrador** con `<env>-full.bin`,
   `<env>-update.bin` y `SHA256SUMS.txt`.
4. Revisar el borrador y publicarlo a mano.

## Mantener esta wiki

La wiki es un repositorio Git aparte: `https://github.com/ltiisidii/ESP32APRS_Audio.wiki.git`.

- Los nombres de página son planos: `EN-<Topic>.md` y `ES-<Tema>.md`; `Home.md` (inglés) y `ES-Inicio.md`
  (español) son las portadas; `_Sidebar.md` y `_Footer.md` son comunes.
- Cada página empieza con un selector de idioma hacia su par. Mantené los dos idiomas al día: cambiá la
  página en inglés y su par en español en el mismo commit.
- Escribí a partir del código fuente; marcá lo que no esté confirmado en hardware y actualizá
  [Estado de la documentación](ES-Estado-de-la-Documentacion).

## Páginas relacionadas

[Compilar desde el código](ES-Compilar-desde-el-Codigo) · [Arquitectura](ES-Arquitectura) ·
[Cambios y atribución](ES-Cambios-y-Atribucion)
