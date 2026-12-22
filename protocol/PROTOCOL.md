# JOIA — Contrato de comunicación (borrador 0.2)

**Estado:** propuesta. Debe aprobarse entre Baltasar y Salustiano antes de congelar la API.

**Cambios respecto de 0.1**
- Nuevos mensajes: `hello`, `welcome`, `heartbeat`, `error`, `calibration_start`, `calibration_done`, `calibration_cancel`.
- `calibration_ack` suma los estados `captured` y `retry` (con `reason`).
- `calibration_target` y `calibration_ack` suman `calibrationId` obligatorio.
- La lista de puntos de calibración la define el iPhone en `calibration_start`; Windows los muestra.
- `head_pose` pasa a ser opcional (diagnóstico).
- Nuevas reglas: tipos, ids por conexión, vencimiento de movimientos y acciones, transiciones de estado y fallo seguro ante mensajes de seguridad inválidos.
- `version` sigue en `1`: la versión 1 del envelope corresponde a este documento.
- No se renombra, quita ni invierte de dirección ningún mensaje de 0.1.

## Transporte y roles
- Windows: servidor WebSocket local, puerto configurable con valor por defecto `8765`.
- iPhone: cliente WebSocket. Usuario escribe la IP local de Windows (ejemplo `192.168.1.20`).
- Ruta: `/ws`. No exponer a Internet. Wi-Fi local y autorizada.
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
- `id`: único **por conexión** (se recomienda UUID). El receptor recuerda los últimos ids de la conexión (al menos 256) y descarta repetidos.
- `timestampMs`: tiempo monotónico local del emisor, solo para ordenar/diagnosticar; **no** comparar relojes de dispositivos sin sincronización. Para `pointer`, el receptor descarta un mensaje cuyo `timestampMs` sea menor o igual al del último `pointer` aceptado en la conexión.
- Rechazar versiones incompatibles, tipos no definidos, campos faltantes y datos fuera de rango, salvo lo indicado en *Fallo seguro*. Un mensaje rechazado no cuenta como señal de vida.

### Tipos
- Todos los campos documentados son **obligatorios** salvo que se indique lo contrario. Nunca se envía `null`; un campo opcional se omite. En C#, declarar los obligatorios con `required` (System.Text.Json no falla por sí solo si falta un campo).
- Enums como string con mayúsculas exactas (`ACTIVE`, `left_click`); no se aceptan números ni otra capitalización. En C#: `JsonStringEnumConverter(allowIntegerValues: false)` y `[JsonStringEnumMemberName]` por valor.
- `timestampMs`: entero de 64 bits (`long`). `id`: string de 1 a 64 caracteres. Coordenadas y ángulos: número de punto flotante.

### Fallo seguro
- Un `control_state` o `tracking_lost` inválido (campo faltante, estado desconocido) lleva a Windows a `PAUSED` o `TRACKING_LOST` respectivamente; nunca se ignora dejando el estado anterior.
- `reason` es informativa en todos los mensajes: un valor desconocido se acepta.

## Conexión y vencimiento
1. El iPhone conecta y manda `hello`. Hasta responder `welcome`, Windows ignora cualquier otro mensaje (responde `error` `not_ready` como máximo una vez por conexión). Sin `hello` válido en 3 s, Windows cierra la conexión. Un segundo `hello` en la misma conexión es `invalid_message`.
2. Una sola conexión activa: cuando una conexión nueva manda un `hello` válido, Windows cierra la anterior (no antes, para que un escaneo de puertos no corte al iPhone en uso).
3. Windows responde `welcome`. Si el `version` del `hello` no es soportado, manda `error` `unsupported_version` y cierra.
4. Tras `welcome`, ambos lados quedan en `PAUSED` (ver *Estados*).
5. Ambos lados mandan `heartbeat` cada 1 s. Si un lado pasa **3 s** sin recibir un mensaje válido, trata la conexión como caída: congela el cursor, bloquea clics y cierra el WebSocket.
6. **Movimiento vencido:** en `ACTIVE`, si Windows pasa más de **300 ms** sin un `pointer` válido, suspende movimientos y clics hasta recibir `pointer` nuevos. Mientras está `ACTIVE`, el iPhone manda `pointer` en cada cuadro de seguimiento (hasta 60 Hz) aunque la cabeza esté quieta.
7. **Acción vencida:** Windows estima el atraso de cada mensaje como `(recepción − timestampMs) − mínimo visto en la conexión` usando su reloj monotónico (no requiere relojes sincronizados). Descarta un `gesture` con atraso mayor a **150 ms** o recibido durante una suspensión por movimiento vencido.
8. Al desconectarse, el iPhone descarta los `gesture` pendientes y nunca los reenvía. La reconexión repite el handshake y vuelve a `PAUSED`; por sí sola nunca reactiva el control.

Los valores de 3 s, 300 ms y 150 ms son iniciales y deben medirse.

**iPhone → Windows, saludo:**
```json
{"version":1,"id":"6f1c2a9e-hello","type":"hello","timestampMs":10,"payload":{"app":"JOIA iOS 0.1.0","device":"iPhone15,4"}}
```

**Windows → iPhone, bienvenida:**
```json
{"version":1,"id":"b7d40c11-welcome","type":"welcome","timestampMs":20,"payload":{"receiver":"JOIA Windows 0.1.0","screen":{"width":1920,"height":1080}}}
```
`screen` es informativo: tamaño en píxeles del monitor elegido, para que el iPhone informe el error de calibración en píxeles. La selección de monitor y DPI sigue pendiente (tarea 5).

**Ambos sentidos, señal de vida:**
```json
{"version":1,"id":"6f1c2a9e-hb-1","type":"heartbeat","timestampMs":1000,"payload":{}}
```

**Ambos sentidos, error:**
```json
{"version":1,"id":"b7d40c11-err-1","type":"error","timestampMs":30,"payload":{"code":"invalid_message","message":"falta payload.x"}}
```
Códigos: `unsupported_version`, `invalid_message`, `not_ready`. Solo `unsupported_version` cierra la conexión.

## Estados
Estados: `ACTIVE`, `PAUSED`, `TRACKING_LOST`, `DISCONNECTED`. **Solo ACTIVE permite inyección de entradas.** `DISCONNECTED` es un estado local de cada lado; si llega por la red se trata como no-ACTIVE.

| Desde | Evento | Hacia |
|---|---|---|
| (conexión nueva) | `welcome` | `PAUSED` |
| `PAUSED` | ambos ojos cerrados 5 s (`both_eyes_5s`) o pedido explícito en la app (`user`), con seguimiento válido y sin calibración en curso | `ACTIVE` |
| `ACTIVE` | ambos ojos cerrados 5 s o pedido explícito en la app | `PAUSED` |
| `ACTIVE` / `PAUSED` | `calibration_start` | `PAUSED` (`calibrating`) |
| cualquiera | `tracking_lost` | `TRACKING_LOST` |
| `TRACKING_LOST` | seguimiento recuperado | `PAUSED` |
| cualquiera | conexión caída | `DISCONNECTED` |

Reglas para Windows:
- Acepta `ACTIVE` solo con `reason` `both_eyes_5s` o `user`, fuera de calibración, y nunca como primer `control_state` después de `welcome`. Un `ACTIVE` rechazado deja el control en `PAUSED`.
- `head_pose` (incluido `tracking:false`) no cambia el estado.

**iPhone → Windows, estado del control:**
```json
{"version":1,"id":"6f1c2a9e-st-1","type":"control_state","timestampMs":1500,"payload":{"state":"PAUSED","reason":"both_eyes_5s"}}
```
El iPhone lo manda tras recibir `welcome` (`PAUSED`, `connected`) y en cada cambio. Razones: `connected`, `both_eyes_5s`, `user`, `calibrating`, `face_not_detected`.

**iPhone → Windows, pérdida de seguimiento:**
```json
{"version":1,"id":"6f1c2a9e-lost-1","type":"tracking_lost","timestampMs":1400,"payload":{"reason":"face_not_detected"}}
```
Windows congela el cursor y bloquea clics de inmediato. Al recuperar seguimiento, el iPhone manda `control_state` `PAUSED`; reanudar requiere el gesto de cinco segundos o el pedido explícito.

## Mensajes de control
**iPhone → Windows, pose de cabeza** (diagnóstico, opcional):
```json
{"version":1,"id":"6f1c2a9e-pose-1","type":"head_pose","timestampMs":1000,"payload":{"yaw":0.1,"pitch":-0.04,"roll":0.0,"tracking":true}}
```
Yaw/pitch/roll en radianes, derivados de ARKit. Convención propuesta, vista desde la persona frente al monitor: 0 = mirando de frente al iPhone; `yaw` positivo = gira hacia su izquierda; `pitch` positivo = levanta la cabeza; `roll` positivo = inclina hacia su hombro izquierdo. A confirmar con pruebas en dispositivo.

**iPhone → Windows, cursor calibrado:**
```json
{"version":1,"id":"6f1c2a9e-ptr-1","type":"pointer","timestampMs":1010,"payload":{"x":0.5,"y":0.5,"filtered":true}}
```
X/Y están en [0,1]; (0,0) es esquina superior izquierda del monitor elegido y (1,1) inferior derecha. El iPhone calcula la proyección/filtro; Windows convierte a píxeles y hace clipping. `filtered:false` indica el modo diagnóstico sin filtro. Solo mueve el cursor en `ACTIVE`.

**iPhone → Windows, gesto reconocido:**
```json
{"version":1,"id":"6f1c2a9e-g-1","type":"gesture","timestampMs":1200,"payload":{"action":"left_click","source":"left_wink"}}
```
Una acción de clic por evento/flanco. No repetir acciones por reintentos/reconexión. Solo se ejecuta en `ACTIVE` y si no está vencida.

## Gestos de fase 1
- Guiño unilateral izquierdo (ojo izquierdo cerrado, derecho abierto y tracking válido): un `left_click`.
- Parpadeo bilateral habitual: no emitir clic.
- Ambos ojos cerrados: congelar movimiento/clic inmediatamente (el iPhone deja de mandar `pointer` y `gesture`); tras cinco segundos consecutivos alternar pausa/reanudación voluntaria.
- Exigir apertura de ojos antes de armar el gesto siguiente; reiniciar acumulación si se pierde tracking.
- Pérdida de tracking, desconexión o datos caducados: no ejecutar entradas. No reanudar de manera insegura por reconexión.
- Sensibilidad, duración mínima de guiño, cooldown y filtros configurables, con límites y valores medidos.

## Calibración
Windows muestra puntos (primero nueve). iPhone registra pose, estima correspondencia con el monitor y almacena perfil local. La opción de algoritmo absoluto/relativo/híbrido debe evaluarse con datos; no asumir precisión.
Montaje inicial: iPhone fijo y centrado bajo monitor; cambiar montaje obliga a recalibrar.

La lista de puntos la define el iPhone, así la cuadrícula de calibración y los puntos de validación (que no se usan para entrenar) viven en un solo lugar. Windows solo los muestra en orden.

```mermaid
sequenceDiagram
    participant I as iPhone
    participant W as Windows
    I->>W: calibration_start (calibrationId, phase, targets)
    Note over W: pasa a PAUSED
    loop por cada objetivo
        W->>I: calibration_target (objetivo visible)
        I->>W: calibration_ack status=ready
        Note over I: espera pose estable y captura
        alt captura completa
            I->>W: calibration_ack status=captured
        else rostro perdido o inestable
            I->>W: calibration_ack status=retry (reason)
            W->>I: calibration_target (mismo objetivo)
        end
    end
    W->>I: calibration_done
    Note over I,W: siguen en PAUSED
```

Reglas:
- `calibration_start` pone a Windows en `PAUSED` y rechaza `ACTIVE` hasta `calibration_done` o `calibration_cancel`; después sigue en `PAUSED`.
- Un `calibration_start` nuevo reemplaza al anterior. Windows ignora los `calibration_ack` cuyo `calibrationId` o `targetId` no sean los actuales.
- `targets`: entre 1 y 32 elementos, `targetId` únicos, x/y en [0,1]. Si no cumple, `error` `invalid_message` y no se inicia.
- Los reintentos no tienen tope del lado Windows: el iPhone decide cuándo cancelar.
- La calibración no sobrevive a una reconexión: al cortarse, Windows oculta el objetivo y la descarta.

**iPhone → Windows, inicio:**
```json
{"version":1,"id":"6f1c2a9e-cal-1","type":"calibration_start","timestampMs":1250,"payload":{"calibrationId":"cal-1","phase":"calibration","targets":[{"targetId":"point-1","x":0.1,"y":0.1},{"targetId":"point-2","x":0.5,"y":0.1}]}}
```
`phase`: `calibration` (ajusta el modelo) o `validation` (objetivos nuevos, solo para medir error). Windows puede mostrar distinto cada fase.

**Windows → iPhone, objetivo visible:**
```json
{"version":1,"id":"b7d40c11-tgt-1","type":"calibration_target","timestampMs":1300,"payload":{"calibrationId":"cal-1","targetId":"point-1","x":0.1,"y":0.1}}
```
Se manda cuando el objetivo ya está dibujado en pantalla. `x`/`y` se mantienen por compatibilidad con 0.1.

**iPhone → Windows, confirmación:**
```json
{"version":1,"id":"6f1c2a9e-ack-1","type":"calibration_ack","timestampMs":1350,"payload":{"calibrationId":"cal-1","targetId":"point-1","status":"ready"}}
```
- `ready`: reconoce el objetivo; **no** indica fin de la muestra.
- `captured`: muestra completa; Windows pasa al siguiente objetivo o manda `calibration_done`.
- `retry`: repetir el mismo objetivo; incluye `reason` (`face_not_detected` o `unstable`). Windows vuelve a mandar `calibration_target` del mismo objetivo.

**Windows → iPhone, fin:**
```json
{"version":1,"id":"b7d40c11-done-1","type":"calibration_done","timestampMs":9000,"payload":{"calibrationId":"cal-1"}}
```

**iPhone → Windows, cancelación:**
```json
{"version":1,"id":"6f1c2a9e-cancel-1","type":"calibration_cancel","timestampMs":5000,"payload":{"calibrationId":"cal-1"}}
```
Windows oculta el objetivo y sigue en `PAUSED`.

## Tareas para fijar el protocolo 1.0
1. Mecanismo de autenticación y transporte seguro. (Handshake y versión: propuestos en 0.2.)
2. Medir los umbrales de vencimiento (3 s, 300 ms, 150 ms) y límites de frecuencia.
3. Convención exacta de ejes ARKit y su transformación (propuesta en 0.2, a confirmar en dispositivo).
4. Selección de monitor, DPI y monitor múltiple; aviso si cambia la resolución.
5. Recuperación tras pérdida de seguimiento: hoy vuelve siempre a `PAUSED`; evaluar con usuarios si conviene volver a `ACTIVE` tras una pérdida breve.
6. Pausa manual desde Windows y doble clic.
7. Tests de contrato compartidos: los ejemplos de [`examples/`](examples/) se validan desde los tests de iOS; falta el lado Windows.
