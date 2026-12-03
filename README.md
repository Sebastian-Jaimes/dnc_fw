# dnc_fw

Firmware del DNC: dnc_flight (STM32F405, vuelo) y dnc_mission (STM32G0B1, supervisión y misión).

| | |
|---|---|
| Producto | dnc (`DNC`) |
| Disciplina | firmware |
| Revisión o versión | v0.1.0 |
| Compuerta del producto | Concepto |

## Contenido
- Código del firmware (generado con su herramienta y con el kit aplicado encima).
- `docs/tests.md`: pruebas por revisión de placa.

## Proyectos

| Proyecto | MCU | Función | Configuración |
|---|---|---|---|
| `dnc_flight/` | STM32F405RGT7 | Vuelo: sensores, RC, motores, GPS, OSD, blackbox | `dnc_flight.ioc` |
| `dnc_mission/` | STM32G0B1RET6 | Supervisión y misión: watchdog, energía redundante, carga útil, LiDAR, expansión | `dnc_mission.ioc` |

Sin código todavía (fase 7). Herramientas: STM32CubeMX (toolchain CMake) + VS Code con la extensión oficial de ST. Pines e interfaces: repo `dnc`, `docs/interfaces/`.

## Documentación
- `CHANGELOG.md`: revisiones y versiones liberadas.
- `docs/decisions.md`: decisiones de diseño.

## Licencia
MIT, ver [LICENSE](LICENSE).
