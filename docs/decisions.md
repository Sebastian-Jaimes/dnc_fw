# Decisiones

Decisiones de firmware (nombres, reloj, DMA y periféricos validados en CubeMX).
Una línea por decisión; la más reciente arriba. Decisiones anteriores al 2026-11-30 vienen del repo único `DroneNavigationController` (etiqueta `monorepo-final`). Las de arquitectura del sistema están en el repo `dnc`.
"6–11 oct" = sesión de revisión del 6 al 11 de octubre de 2026.

| Fecha | Decisión | Por qué |
|---|---|---|
| 2026-10-18 | Firmware nombrado por función: `dnc_flight` (MCU de vuelo, hoy STM32F405) y `dnc_mission` (supervisión y misión, hoy STM32G0B1), en `firmware/<nombre>/<nombre>.ioc`; snake_case, prefijo `dnc_`, nombres de código en inglés; versión por etiquetas de git | El nombre sobrevive a un cambio de MCU y refleja la arquitectura vuelo / misión |
| 2026-10-18 | Pinout y DMA del F405 validados en CubeMX: 11 peticiones de DMA sin conflicto; DShot con un solo stream (`TIM5_UP` en burst); TX de las USART por interrupción | Libera el DMA1 y evita el choque de `USART3_TX` con SPI2 |
| 2026-10-18 | Reloj del F405: HSE 8 MHz, PLL M=4 / N=168 / P=2 / Q=7 → 168 MHz y 48 MHz exactos; APB1 42 MHz, APB2 84 MHz | VCO de 336 MHz (múltiplo común de 168 y 48), entrada del PLL a 2 MHz para menor jitter; divisiones exactas para DShot y CRSF |
