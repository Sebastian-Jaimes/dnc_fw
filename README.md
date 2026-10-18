# firmware

| Proyecto | MCU | Función | Configuración |
|---|---|---|---|
| `dnc_flight/` | STM32F405RGT7 | Vuelo: sensores, RC, motores, GPS, OSD, blackbox | `dnc_flight.ioc` |
| `dnc_mission/` | STM32G0B1RET6 | Supervisión y misión: watchdog, energía redundante, carga útil, LiDAR, expansión | `dnc_mission.ioc` |

Sin código todavía (Fase 7). Herramientas: STM32CubeMX (toolchain CMake) + VSCode con la extensión oficial de ST. Pines e interfaces: [../docs/](../docs/).
