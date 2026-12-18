# not_ghost_system

Graba y reproduce sesiones con jugadores y vehículos fantasma. La guía explica cómo elegir participantes, registrar eventos y reproducir intervalos privados.

## Documentación

- [Instalación y ejemplos en Pawn](https://github.com/by-not/not_ghost_system/wiki/Guia)
- [Cambios, migración y pruebas](https://github.com/by-not/not_ghost_system/wiki/Cambios)
- [Referencia en español](https://github.com/by-not/not_ghost_system/blob/main/README.es.md) · [English README](https://github.com/by-not/not_ghost_system/blob/main/README.md)

## Mejoras de esta versión

- NGR6 sustituye el límite acumulado de 10,000 frames por entidad por un diario de páginas en disco. Los segmentos rotan aproximadamente cada 512 MiB.
- El reproductor admite sesiones con participantes explícitos, intervalos y vistas recientes durante la captura. Se añadieron validación por lotes, recuperación parcial y estadísticas de escritura.
- Los archivos v5 se importan en RAM. Conserva copias antes de migrar.
