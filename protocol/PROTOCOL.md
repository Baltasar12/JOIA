# JOIA — Contrato de comunicación (borrador 0.1)

**Estado:** propuesta inicial. Debe aprobarse entre Baltasar y Salustiano antes de congelar la API.

## Transporte y roles
- Windows: servidor WebSocket local, puerto configurable con valor de ejemplo `8765`.
- iPhone: cliente WebSocket. Usuario escribe la IP local de Windows (ejemplo `192.168.1.20`).
- Ruta inicial: `/ws`. No exponer a Internet. Wi-Fi local y autorizada.
- Inicialmente mantener **SendInput deshabilitado** hasta validar autorización de conexión, protección de transporte y seguridad; no tratar `ws://` sin autenticación como implementación lista para uso real.
- Usar una clave de sesión o emparejamiento y transporte protegido al habilitar control real. Elegir mecanismo tras validar compatibilidad iOS/Windows y certificado local.
- El protocolo usa JSON UTF-8 y números normalizados.

## Envelope común
```json
{
  "version": 1,
  "id": "unique-id-123",
  "type": "head_pose",
  "timestampMs": 123456789,
  "payload": {}
}
```
- `id`: identificador único por mensaje para evitar acciones duplicadas.
- `timestampMs`: tiempo monotónico local solo para ordenar/diagnosticar en el emisor; **no** comparar relojes de dispositivos sin sincronización.
- Rechazar versiones incompatibles, tipos no definidos, campos faltantes y datos fuera de rango.
- Usar temporizador local del receptor para declarar datos vencidos; valor a medir y fijar posteriormente.

## Mensajes iniciales propuestos
**iPhone → Windows, pose de cabeza:**
```json
{"version":1,"id":"p1","type":"head_pose","timestampMs":1000,"payload":{"yaw":0.1,"pitch":-0.04,"roll":0.0,"tracking":true}}
```
Yaw/pitch/roll son valores de orientación derivados de ARKit, en radianes; definir e implementar una convención de signos y ejes con pruebas.

**iPhone → Windows, cursor calibrado:**
```json
{"version":1,"id":"m1","type":"pointer","timestampMs":1010,"payload":{"x":0.5,"y":0.5,"filtered":true}}
```
X/Y están en [0,1]; (0,0) es esquina superior izquierda del monitor elegido y (1,1) inferior derecha. El iPhone calcula la proyección/filtro; Windows convierte a píxeles y hace clipping.

**iPhone → Windows, gesto reconocido:**
```json
{"version":1,"id":"c1","type":"gesture","timestampMs":1200,"payload":{"action":"left_click","source":"left_wink"}}
```
Una acción de clic por evento/flanco. No repetir acciones por reintentos/reconexión.

**Windows → iPhone, objetivo visible:**
```json
{"version":1,"id":"t1","type":"calibration_target","timestampMs":1300,"payload":{"targetId":"point-1","x":0.1,"y":0.1}}
```

**iPhone → Windows, confirmación:**
```json
{"version":1,"id":"a1","type":"calibration_ack","timestampMs":1350,"payload":{"targetId":"point-1","status":"ready"}}
```
`ready` confirma reconocimiento del objetivo, **no** finalización de la muestra. La secuencia completa y el mensaje de finalización se deben diseñar antes de implementar la captura.

**iPhone → Windows, pérdida de seguimiento:**
```json
{"version":1,"id":"l1","type":"tracking_lost","timestampMs":1400,"payload":{"reason":"face_not_detected"}}
```

**iPhone → Windows, estado del control:**
```json
{"version":1,"id":"s1","type":"control_state","timestampMs":1500,"payload":{"state":"PAUSED","reason":"both_eyes_5s"}}
```
Estado propuesto: `ACTIVE`, `PAUSED`, `TRACKING_LOST`, `DISCONNECTED`. Solo ACTIVE permite inyección de entradas.

## Gestos de fase 1
- Guiño unilateral izquierdo (ojo izquierdo cerrado, derecho abierto y tracking válido): un `left_click`.
- Parpadeo bilateral habitual: no emitir clic.
- Ambos ojos cerrados: congelar movimiento/clic inmediatamente; tras cinco segundos consecutivos alternar pausa/reanudación voluntaria.
- Exigir apertura de ojos antes de armar el gesto siguiente; reiniciar acumulación si se pierde tracking.
- Pérdida de tracking, desconexión o datos caducados: no ejecutar entradas. No reanudar de manera insegura por reconexión.
- Sensibilidad, duración mínima de guiño, cooldown y filtros configurables, con límites y valores medidos.

## Calibración
Windows muestra puntos (primero nueve). iPhone registra pose, estima correspondencia con el monitor y almacena perfil local. La opción de algoritmo absoluto/relativo/híbrido debe evaluarse con datos; no asumir precisión.
Montaje inicial: iPhone fijo y centrado bajo monitor; cambiar montaje obliga a recalibrar.

## Tareas para fijar el protocolo 1.0
1. Handshake y versión negociada; mecanismo de autenticación y transporte seguro.
2. Captura sincronizada de cada objetivo, confirmación de finalización y errores.
3. Umbral temporal de pérdida de datos, límites de frecuencia y retry.
4. Convención exacta de ejes ARKit y su transformación.
5. Selección de monitor, DPI y monitor múltiple.
6. State machine, recuperación tras caída, pausa manual y doble clic.
7. Esquema JSON y tests de contrato compartidos.
