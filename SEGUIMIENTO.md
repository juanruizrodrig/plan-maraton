# Seguimiento del proyecto: entrenador de maratón con Claude + Garmin

**Objetivo:** Maratón de Badajoz (domingo 14 mar 2027) en 3h30, con Claude como entrenador. Lee mis datos de Garmin a través de Intervals.icu y sube los entrenamientos a mi fenix 7.

**Plan publicado:** [juanruizrodrig.github.io/plan-maraton](https://juanruizrodrig.github.io/plan-maraton/)

**Última actualización:** 4 dic 2026

```
Reloj Garmin ⇄ Garmin Connect ⇄ Intervals.icu ⇄ Servidor MCP (Cloudflare) ⇄ Claude (claude.ai)
```

---

## Estado general

| Pieza | Estado |
|---|---|
| Servidor MCP en Cloudflare | ✅ Funcionando |
| Conector "Garmin Coach" en claude.ai | ✅ Conectado |
| Leer actividades | ✅ Probado |
| Crear y borrar entrenamientos hasta el reloj | ✅ Probado de punta a punta |
| Datos de salud (HRV, sueño, FC en reposo) | ✅ Llegan desde el 16–17 nov 2026 (HRV, FC en reposo, sueño, VO2máx) |
| Conector usable también desde Claude Code | ✅ Comprobado el 17 nov |
| Página del plan en el móvil | ✅ Publicada y en la pantalla de inicio |
| App de Claude en el móvil | ✅ Instalada |
| Recordatorio de la revisión del domingo | ✅ Evento el 22 nov a las 13:00 en Google Calendar |
| Historial en Intervals.icu | ❌ Revisado el 23 nov: sigue sin llegar nada anterior al 8 nov (CTL = 0 el 9 nov). Seguir con E1 |
| Zonas de FC | ✅ Corregidas el 23 nov: FC máx 192, LTHR 169 (perfil Run de Intervals.icu) |
| Proyecto "Entrenador running" en claude.ai | ✅ Creado y configurado el 17 nov |

---

## Pendiente ahora (en orden)

### Intervals.icu
- [x] Activar la descarga de **wellness** (HRV, sueño, FC en reposo). Llega desde el 17 nov
- [x] Compartir los **datos históricos** de Garmin con Intervals.icu (17 nov)
- [x] Comprobar que llega el historial anterior al 8 nov → no ha llegado (23 nov). Seguir con E1
- [x] Settings → Sports → Run: **FC máx 192 y LTHR 169** (23 nov). Zonas: Z1 ≤142 · Z2 143–150 · Z3 151–159 · Z4 160–168 · Z5 ≥169
- [ ] Opcional: reprocesar los rodajes del 16–18 nov para que usen las zonas nuevas
- [ ] Dormir con el fenix puesto para que mida el HRV nocturno

### claude.ai
- [x] Crear el Proyecto **"Entrenador running"** y pegar las instrucciones (17 nov)
- [x] Subir al conocimiento del Proyecto el plan (`index.html`) y el documento **Bitácora**
- [x] Activar Garmin Coach en los chats del Proyecto y hacer el primer chat de prueba
- [x] Primera **revisión semanal** (hecha el lunes 23 nov)
- [ ] Actualizar las instrucciones del Proyecto: solo running, rodajes por FC, FC máx 192 / LTHR 169

### Móvil
- [x] Instalar la app **Claude** (Anthropic) e iniciar sesión (17 nov)
- [x] Añadir la página del plan a la pantalla de inicio (17 nov)

### Con Claude Code (recomendado antes de usarlo a fondo)
- [ ] **E3: reducir lo que devuelve `getRecentActivities`.** Con solo 12 actividades ya devuelve ~53.000 caracteres. Al pedir 8–12 semanas en una revisión puede saturar la conversación

---

## Evolutivos (mejoras futuras)

| # | Mejora | Por qué | Estado |
|---|---|---|---|
| E1 | **Cargar mi historial de Garmin en Intervals.icu** a partir de la exportación completa de datos de Garmin | Con meses de historial, la forma y la fatiga (CTL/ATL), las zonas y el volumen habitual pasan a ser reales, y el plan se calibra mejor | 🟡 Exportación solicitada el 17 nov 2026. Falta recibirla y subir los archivos de actividades (FIT) a Intervals.icu |
| E2 | Herramienta `getActivityIntervals` en el servidor | Ver cada serie por separado, no solo la media de la sesión, para ajustar bien los ritmos | ⏳ Propuesta |
| E3 | Filtrar los campos que devuelve `getRecentActivities` | Poder analizar muchos meses sin saturar la conversación. Hoy 12 actividades ocupan ~53.000 caracteres | ⚠️ Recomendado pronto |
| E4 | Seguridad de la página de login del conector: XSS en `state` y límite de intentos | Riesgo bajo, pero conviene cerrarlo | ⏳ Opcional |
| E5 | Actualizar dependencias con avisos de seguridad (`agents`, MCP SDK) | 4 avisos altos que requieren subir de versión mayor | ⏳ Opcional |
| E6 | Casillas de completado sincronizadas entre dispositivos, o marcadas solas a partir de Intervals.icu | Hoy solo se guardan en el navegador del móvil | ⏳ Idea |
| E7 | Duración estimada en el nombre de cada entreno (" · ~NN'"), para verla en el reloj | Saber de un vistazo cuánto dura la sesión | ✅ Hecho el 20 nov 2026: desplegado y comprobado en el fenix 7 |

### E1: pasos previstos
1. Esperar el correo de Garmin con el enlace de descarga. Puede tardar días.
2. Descomprimir la exportación y localizar los archivos de actividades (`.fit`).
3. Subirlos a Intervals.icu desde la opción de subir archivos de actividades. Admite varios a la vez.
4. Comprobar en Intervals.icu que aparecen los meses antiguos y que la forma (CTL) ya no está cerca de 0.
5. Recalibrar el plan con Claude: *"Inicio de bloque: analiza mis últimas 12 semanas…"*.

---

## Rutina en marcha

| Cuándo | Dónde | Qué |
|---|---|---|
| Cada día | Reloj y esta página | Entrenar y marcar la casilla |
| Si no puedo un día | Proyecto en claude.ai | "Hoy [día] no puedo por [motivo]. Reajusta la semana" |
| Domingo, 13:00 (evento en Google Calendar) | Proyecto en claude.ai | "Revisión semanal", pegar el bloque en la Bitácora y aprobar la semana siguiente |
| Si cambian semanas futuras | Claude Code | Actualizar `index.html` y la página |

---

## Historial

| Fecha | Hito |
|---|---|
| 8 nov 2026 | Servidor MCP desplegado en Cloudflare y revisión de seguridad hecha |
| 8 nov 2026 | Cuestionario de perfil e instrucciones del Proyecto escritas |
| 16 nov 2026 | Plan de 17 semanas publicado en GitHub Pages, con tiempos estimados y descanso el sábado |
| 16 nov 2026 | Reglas de reajuste semanal y bitácora añadidas a las instrucciones |
| 16 nov 2026 | Nueva `MCP_PASSWORD` y conector Garmin Coach añadido en claude.ai |
| 16 nov 2026 | Probado de punta a punta: lectura, creación y borrado de entrenamientos hasta el fenix 7 |
| 16 nov 2026 | Primer análisis real: rodajes suaves demasiado rápidos y wellness vacío |
| 17 nov 2026 | Solicitada la exportación completa de datos de Garmin (evolutivo E1) |
| 17 nov 2026 | Compartidos los datos históricos de Garmin con Intervals.icu. El wellness ya llega (HRV 85, FC en reposo 41, sueño 6h36). El historial antiguo todavía no |
| 17 nov 2026 | Creado en Google Calendar el evento del domingo 22 nov (montar el Proyecto + primera revisión semanal) |
| 17 nov 2026 | Repaso de estado: el historial sigue sin llegar y E3 pasa a ser recomendado pronto |
| 17 nov 2026 | Proyecto "Entrenador running" creado en claude.ai, con instrucciones, conocimiento (plan y Bitácora) y conector |
| 17 nov 2026 | App de Claude instalada en el móvil y plan añadido a la pantalla de inicio |
| 20 nov 2026 | E7: el servidor añade la duración estimada al nombre de los entrenos («Tirada larga 16 km · ~93'»). Desplegado, con 7 tests, y comprobado en Garmin Connect |
| 23 nov 2026 | Primera revisión semanal (semana 2: 40,3 km de ~47; tempo del jueves perdido por agenda). FC máx corregida a 192 y LTHR a 169: la tirada de 16,5 km a 5:14 queda en un 92 % en Z1–Z2 |
| 23 nov 2026 | Alcance del entrenador: solo carrera, sin fuerza. Plan publicado sin sesiones de fuerza; rodajes y tiradas por FC (≤150 ppm). Semana 3 subida al fenix, con la tirada de 18 km y los últimos 3 km a RM |
| 23 nov 2026 | Fecha oficial de la carrera: 14 mar 2027 (el plan estaba calculado para el 7 mar). El plan pasa de 17 a 18 semanas, sin mover las fechas ya entrenadas (semana 1 = 9 nov). Semana nueva: la 14, «Segunda de 30 km» (8–14 feb) |
| 23 nov 2026 | Instrucciones del Proyecto trasladadas a Notion («Reglas Entrenador Running»). El Proyecto solo lleva un prompt mínimo que apunta a esa página |
| 25 nov 2026 | Nueva estructura semanal desde la semana 4: descanso miércoles y sábado (nunca dos descansos seguidos), rodaje el viernes. Reglas de Notion y plan publicado actualizados |
| 25 nov 2026 | Semana 3 reajustada por el martes perdido (agenda): umbral el miércoles, rodaje el jueves, cuestas 10×45" el viernes. Mismos 53 km. Cambios aplicados en Intervals.icu → Garmin |
| 30 nov 2026 | Revisión de la semana 3: 5/5 sesiones, 53,2 de 53 km. Tirada de 18 km con el tramo a RM en Z5 tras dormir 3 h (HRV 45). 80/20 en 73 %. Semana 4 (descarga, ~40 km) subida al fenix y Bitácora de Notion actualizada |
| 4 dic 2026 | Semana 4 reajustada por el jueves perdido (agenda): progresivo de 6 km (4 suaves + 2 a RM) el viernes y rodaje de 6 km el sábado. Mismos km. Cambios aplicados en Intervals.icu → Garmin |
| 8 dic 2026 | Revisión de la semana 4: 4/5 sesiones, 26,1 de 40 km. Tirada del 6 dic perdida por el puente (logística). Los 2 km a RM del progresivo, a ~4:44 con 162 ppm (demasiado rápido). Tercer fin de semana seguido durmiendo menos de 3 h antes de una sesión clave |
| 8 dic 2026 | Semana 5 reajustada: lunes perdido por el puente; rodaje de recuperación de 5 km el miércoles, rodaje de 7 km el viernes y tirada de 18 km en vez de 20 (no sube tras perder una tirada). ~53 km. Subida a Intervals.icu → Garmin, con objetivo de ritmo comprobado en umbral y RM |
| 9 dic 2026 | Resuelto: el reloj no avisaba de ritmo porque el perfil Run de Intervals.icu no tenía ritmo umbral y los objetivos de ritmo se perdían al exportar a Garmin (solo llegaban los de FC). Ritmo umbral de carrera puesto en 4:34/km. Los eventos ya creados hay que borrarlos y crearlos de nuevo para que se reenvíen. Comprobado en el fenix: el paso a RM muestra 4:52–5:02/km |
