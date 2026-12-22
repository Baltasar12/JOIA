# JOIA iOS — Salustiano

Aquí se creará la aplicación SwiftUI con ARKit y TrueDepth. Primera fase: captura real de pose de cabeza y guiño izquierdo, One Euro Filter y cliente WebSocket. Antes de integrar, leer `../AGENTS.md` y `../protocol/PROTOCOL.md`.

Checklist inicial:
- Confirmar compatibilidad de Xcode y iPhone 15 / 15 Pro.
- Permiso de cámara y uso de `ARFaceTrackingConfiguration`.
- Renderizar estado de tracking, ángulos de cabeza y blendshapes de los ojos.
- No capturar imágenes para almacenarlas por defecto.
