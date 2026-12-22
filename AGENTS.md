# JOIA — instrucciones compartidas para Codex y Claude Code

Este archivo es la **fuente de verdad común** para los agentes de ambas plataformas. Claude Code lee también `CLAUDE.md`, que remite a este documento. Todo cambio de contrato debe quedar versionado en `protocol/PROTOCOL.md`.

## Misión y usuarios
Investigar y construir una vía de interacción alternativa para personas con limitaciones motrices en miembros superiores que conservan algún movimiento voluntario de cabeza, rostro u ojos. Priorizar autonomía, seguridad, facilidad de calibración y medición objetiva. No prometer eficacia clínica.

## Distribución y lenguajes
| Área | Responsable principal | Stack |
|---|---|---|
| `ios/` | Salustiano | Swift, SwiftUI, ARKit/TrueDepth, Accelerate, filtros, datos locales; Core ML después de justificarlo |
| `windows/` | Baltasar | C#, .NET 10, WPF, ASP.NET Core WebSocket, Win32 SendInput, NUnit |
| `protocol/`, `docs/`, `machine-learning/`, `tests/` | Ambos | JSON, documentación y pruebas |
Windows debe poder desarrollarse con **VS Code y dotnet CLI**, sin exigir Visual Studio ni privilegios de administrador.

## Decisiones firmes de fase 1
1. Un monorepositorio y Windows como primer receptor. macOS no es receptor del MVP.
2. Captura ARKit real desde el principio (no limitar el hito a datos simulados).
3. iPhone fijo, inicialmente centrado debajo del monitor. Recalibrar si cambia el montaje.
4. Cursor con movimientos de cabeza; guiño **izquierdo unilateral** como clic izquierdo. Ignorar parpadeos bilaterales naturales y evitar clics duplicados. No presuponer que intensidad equivale a intención.
5. Mostrar puntos de calibración en Windows; procesar, filtrar y guardar perfiles de calibración en iPhone. Comenzar con cuadrícula de nueve puntos; la mezcla absoluta/relativa es una hipótesis técnica que deberá medirse, no una solución ya probada.
6. One Euro Filter desde la primera fase, con modo diagnóstico sin filtro para comparación.
7. IP local manual por Wi-Fi; Windows servidor WebSocket, iPhone cliente.
8. Permitir finalmente mover el cursor real y abrir Inicio y una aplicación con el clic; antes de habilitar SendInput, probar y validar un modo diagnóstico.
9. Pérdida de rostro, desconexión o datos vencidos: **suspensión inmediata de movimientos y clics** y posición de cursor inmóvil.
10. Cerrar **ambos ojos durante cinco segundos** alterna pausa y reanudación voluntaria. Durante cualquier cierre bilateral bloquear clics/movimientos; para reanudar debe seguir disponible el detector de gestos. Exigir reapertura antes de aceptar otra transición, evitando rebotes.
11. Clic derecho, scroll, escritura, seguimiento ocular, posiciones de montaje flexibles e IA entrenable quedan para fases siguientes.

## Regla central de desarrollo
- Leer `AGENTS.md` y `protocol/PROTOCOL.md` antes de diseñar mensajes o cambiar API.
- No cambiar nombres, tipos, semántica, versión ni dirección de mensajes sin una PR acordada por **ambos**.
- No tocar código de la otra plataforma salvo necesidad explícita y coordinada.
- Preferir tareas pequeñas, verificables y PRs acotadas. No reescribir archivos ajenos ni forzar pushes.
- No introducir dependencias sin justificar su necesidad. Nunca instalar herramientas del sistema sin consentimiento.
- Mantener comportamiento determinista para las mismas entradas, salvo algoritmos documentados.
- Separar claramente datos originales, datos filtrados, intención reconocida y acciones transmitidas.
- Toda configuración compartida necesita valores por defecto, validación y manejo de error.
- No subir claves, tokens, imágenes faciales, perfiles biométricos reales ni datasets identificables.
- No enviar vídeo ni fotogramas por red; solo señales/estimaciones y comandos imprescindibles.
- Si el equipo es corporativo, respetar sus políticas; no desactivar seguridad, abrir puertos públicos ni eludir restricciones.
- No afirmar que una función está implementada o validada si no fue probada.

## Estado y seguridad
Máquina de estados sugerida: `DISCONNECTED`, `TRACKING_LOST`, `PAUSED`, `ACTIVE`. Fallar de forma segura: **ningún estado distinto de ACTIVE puede ejecutar acciones**. La reconexión por sí sola no debe inyectar clics ni reactivar el cursor hasta recuperar seguimiento válido y autorización del estado. Los cinco segundos solo cambian la pausa voluntaria cuando existe seguimiento válido.
El guiño izquierdo para clic necesita detector de flanco, duración mínima configurable, distinción de cierre bilateral, cooldown y reinicio tras recuperación de seguimiento. No implementar un clic continuo por mantener el ojo cerrado.
La detección de cinco segundos debe medir tiempo monotónico y reiniciarse si se abre cualquiera de los ojos o se pierde tracking.

## Arquitectura y calibración
- Modelo de calibración asociado a tamaño del monitor, montaje y sesión.
- Windows muestra un objetivo, avisa cuándo está visible y recibe confirmación de captura; sincronizar mensajes antes de recolectar muestras.
- Las coordenadas de salida son normalizadas [0,1] y Windows las traduce al monitor activo, considerando DPI/escalado.
- No asumir que la orientación 3D de cabeza equivale directamente a coordenadas de pantalla: calibrar y evaluar.
- Filtrado adaptativo (One Euro) sobre señal/movimiento pertinente; registrar retardo y deriva. Comparar modo filtrado contra crudo.
- La corrección de movimientos involuntarios mediante ML se considera **investigación futura** hasta contar con datos de usuario.

## Pruebas
Windows: `dotnet build`, `dotnet test` cuando existan proyectos. iOS: pruebas unitarias y ensayos en iPhone físico con `ARFaceTrackingConfiguration.isSupported`.
Integración: validar handshake, versiones, mensajes inválidos, datos obsoletos, duplicados, desconexión y retorno del tracking; probar cierre bilateral y guiño izquierdo.
Experimentos: error espacial en puntos de validación (no usados para entrenar), estabilidad, latencia, aciertos, clics accidentales y acciones perdidas. Separar evaluaciones de entrenamiento. Nunca inventar mediciones.

## Comunicación y reporte
Cada PR debe incluir propósito, archivos modificados, capturas/resultados de tests realmente ejecutados, limitaciones y cambios de contrato. Si una plataforma no está disponible, indicar los tests pendientes y no afirmar integración completada. Mantener las decisiones permanentes en el repositorio, no solo en conversaciones con agentes.
