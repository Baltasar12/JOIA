# JOIA

**JOIA** es un proyecto de tesis sobre accesibilidad motriz: un iPhone con cámara TrueDepth interpreta movimientos de cabeza y gestos faciales para permitir el control alternativo de una computadora Windows.

## Equipo
- **Baltasar** — receptor Windows (C#, .NET 10, WPF).
- **Salustiano** — aplicación iOS (Swift, SwiftUI, ARKit).
- Ambos — protocolo, calibración, experimentos y evaluación.

## Alcance acordado: fase 1
- Un solo repositorio para ambas plataformas.
- iPhone 15 o 15 Pro, sujeto a prueba de compatibilidad ARKit en dispositivo real.
- iPhone en soporte fijo centrado debajo del monitor.
- Captura **real** de ARKit desde el primer prototipo.
- Orientación de **cabeza para mover el cursor** y **guiño izquierdo para clic izquierdo**.
- Calibración multipunto mostrada por Windows; el procesamiento, filtros y perfiles se mantienen en iPhone.
- One Euro Filter desde el inicio, con opción diagnóstica sin filtrar.
- Control del escritorio real de Windows (ejemplo: abrir Inicio), después de validar un modo seguro.
- Comunicación WebSocket por Wi-Fi local, con IP ingresada manualmente.
- Pérdida de cara, conexión o datos frescos: bloquear movimientos y clics.
- Ambos ojos cerrados cinco segundos: pausa/reanudación voluntaria; exigir reapertura antes de reconocer nuevamente el gesto.

## Etapas posteriores
Seguimiento ocular, gestos configurables, aprendizaje local adaptativo, posiciones alternativas del iPhone, escritura asistida y comunicación autónoma en iOS. **No son criterios de aceptación de la fase 1.**

## Primeros pasos
1. Leer [AGENTS.md](AGENTS.md) (Codex y reglas comunes), [CLAUDE.md](CLAUDE.md) (Claude Code) y [protocol/PROTOCOL.md](protocol/PROTOCOL.md).
2. Trabajar en las carpetas `ios/` y `windows/` respectivamente.
3. Crear clientes/servidores de prueba y verificar conexión local antes de inyectar entradas reales.
4. Registrar las mediciones, limitaciones y resultados de pruebas de cada dispositivo.

> **Importante:** si se utiliza un equipo corporativo, cumplir las políticas de la organización; no desactivar firewall, VPN ni controles para facilitar la conexión.

La denominación **JOIA** también es un homenaje personal a Joaquín.
