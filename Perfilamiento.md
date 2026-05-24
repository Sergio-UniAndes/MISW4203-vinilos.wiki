# Entrega segundo Sprint
[DASHBOARD-ANALISIS](https://perfilamiento-vinilos.netlify.app/)
# Entrega Sprint final
https://perfilamiento-vinilos-v2.netlify.app/

Descripción general

- Informe: `[DASHBOARD-ANALISIS](https://perfilamiento-vinilos.netlify.app/)` — Informe comparativo de rendimiento de la app `com.misw4203.vinilos` entre tres dispositivos (Samsung SM-G780F, Poco M6 Pro, Xiaomi 11 Lite 5G NE).
- Herramienta: Android Studio Profiler 2025.3
- Datos incluidos: Live View (telemetría), Track Memory (JAVA_KOTLIN_ALLOCATIONS), HPROF y capturas de sistema.

Resumen de hallazgos clave

- Samsung SM-G780F (Gama alta)
  - GC avg: 36.4 ms (bajo) — experiencia UI esperada sin jank perceptible.
  - Java Heap controlado (~21 MB en track, ~14 MB en telemetría).
  - Graphics memory alta (~73.8 MB) — buffers gráficos grandes (Mali‑G77 / panel 120Hz).
  - Native heap crece de 24,176 KB a 138,356 KB (+472%) — posible retención nativa.

- Poco M6 Pro (Gama media)
  - GC avg: 2,266.5 ms (promedio); máximos hasta 10,185.6 ms — pausas críticas que pueden provocar ANR/jank severo.
  - Native heap crece de 14,300 KB a 187,124 KB (+1,210%) — indicio fuerte de leak nativo (imágenes/medios/buffers).
  - Stack y Other Private elevados; Graphics memory baja (~17.9 MB).

- Xiaomi 11 Lite 5G NE (Gama baja, estimado)
  - Valores proyectados: GC avg ~450 ms; Native heap max ~160 MB; Graphics ~22 MB.
  - Influencia de MIUI 13 y LPDDR4X en latencias y gestión de memoria.

Interpretación

- La capa Java/Kotlin parece bien gestionada (Alloc/Free ~1:1, Java Heap controlado). Los problemas principales vienen de la memoria nativa y pausas del GC en dispositivos con memoria y arquitecturas menos favorecedoras.
- El Poco M6 Pro muestra un caso crítico: crecimiento nativo muy alto combinado con pausas GC muy largas, lo que sugiere fugas o buffers nativos no liberados (bibliotecas de imágenes, codecs, NDK). La interacción con LPDDR4X y el collector de ART puede agravar la latencia.
- Samsung exhibe mejor latencia GC y mayor asignación gráfica — buen rendimiento UI, pero con aumento notable en native heap que merece investigación.

Conclusiones y prioridades

1. Prioridad alta — investigar y corregir crecimiento nativo en Poco M6 Pro: revisar uso de Glide/Coil/Bitmap, liberación explícita de buffers multimedia y analizar con HPROF/Native heap snapshots para identificar los allocs nativos.
2. Prioridad media — reducir allocaciones en hot paths (onDraw/onScroll/main thread) y usar pooling para objetos temporales; activar StrictMode en desarrollo.
3. Prioridad media — adaptar calidad de imágenes y caching según memoria disponible en runtime (ActivityManager.getMemoryInfo()).
4. Prioridad baja — optimizar overdraw y draw calls en Samsung si se desea reducir consumo gráfico, aunque su latencia GC es buena.

Recomendaciones prácticas

- Capturas y análisis adicionales: abrir los archivos `capture_system_*.hprof` con Android Studio para buscar objetos retenidos nativos y la traza `capture_system_*.trace` para eventos de UI/threads.
- Implementar límites de LRU cache y reciclaje de bitmaps; usar Bitmap.recycle() y verificar configuraciones de las librerías de imágenes para liberar caches nativos.
- Evitar escrituras frecuentes en LPDDR4X: batch de accesos a DB/SharedPreferences; preferir DataStore y operaciones asíncronas.
- Instrumentar con Firebase Performance o similar en producción para validar comportamiento real por modelo de dispositivo.


Resumen breve
--------------
Comparé las nuevas capturas que están en la carpeta `PERFILAMIENTO` (Poco M6 Pro y Samsung SM) con el informe previo publicado en: https://perfilamiento-vinilos.netlify.app/ (ignorar datos del XIAOMI 11 LITE*). Las conclusiones principales indican que el comportamiento observado en el reporte anterior se mantiene: el dispositivo Poco M6 Pro sigue mostrando mayor presión de memoria y mayor churn (alloc/free y eventos GC) que el Samsung SM. No hay evidencia de mejora clara en Poco; las nuevas capturas incluso contienen más datos y eventos, lo que confirma y profundiza los hallazgos previos.

Evidencias extraídas (datos objetivos)
---------------------------------------
- Archivos analizados (carpeta `PERFILAMIENTO`):
  - Poco M6 Pro
    - `memory-20260523T195821.asdb` — tamaño: 147,243,008 bytes (~140.5 MB)
    - `cpu-perfetto-20260523T200632.trace` — tamaño: 161,085,146 bytes (~153.6 MB)
    - `live-view-20260523T200051.asdb` — ~188 KB
    - filas en `UnifiedEventsTable` (memory): 5,032
    - resumen de eventos por Kind (ejemplos): Kind 408=2,140; Kind 409=2,005; Kind 402=26; Kind 401=263; Kind 410=135; Kind 411=260
  - Samsung SM
    - `memory-20260523T032913.asdb` — tamaño: 98,177,024 bytes (~93.7 MB)
    - `cpu-perfetto-20260523T031956.trace` — tamaño: 102,725,491 bytes (~97.9 MB)
    - `live-view-20260523T032313.asdb` — ~193 KB
    - filas en `UnifiedEventsTable` (memory): 3,719
    - resumen de eventos por Kind (ejemplos): Kind 408=1,495; Kind 409=1,401; Kind 402=18; Kind 401=225; Kind 410=94; Kind 411=222

- Comparaciones directas
  - Snapshot de memoria (bytes): Poco ≈ 140.5 MB vs Samsung ≈ 93.7 MB → Poco ~+50% en tamaño.
  - Trazas CPU (.trace): Poco ~153.6 MB vs Samsung ~97.9 MB → traza de Poco mayor.
  - Eventos capturados: Poco 5,032 vs Samsung 3,719 → Poco ≈ +35% eventos totales.
  - Alloc/Free (kinds 408+409): Poco 4,145 vs Samsung 2,896 → Poco ≈ +43% churn de memoria.
  - Eventos GC aproximados (Kind 402): Poco 26 vs Samsung 18 → Poco tiene más eventos GC detectados.

Interpretación y comparación con el informe anterior
--------------------------------------------------
- El informe anterior (en el enlace) ya mostraba que el Poco M6 Pro presentaba mayor presión de memoria, crecimiento importante del native heap, pausas GC largas y una puntuación de rendimiento más baja (Poco 5.4 vs Samsung 8.1).
- Las capturas nuevas confirman la misma tendencia con datos más numerosos y pesados: Poco conserva un mayor volumen de datos de profiling, mayor número de eventos alloc/free y mayor número de eventos relacionados con GC.
- Por tanto, no hay indicios de mejora en Poco entre el reporte anterior y estas nuevas capturas; la situación se mantiene o incluso se muestra más claramente.

Conclusión principal
-------------------
- Estado relativo: Samsung SM mantiene un rendimiento y estabilidad superiores frente a Poco M6 Pro. Las nuevas capturas refuerzan la conclusión previa: Poco registra mayor churn de memoria y más actividad de GC, lo que provoca mayor overhead y potenciales pausas en la app.

Matices y observaciones
-----------------------
- La ratio alloc/free cercana a 1:1 en conteo no descarta problemas: el volumen absoluto de alloc/free en Poco es mucho mayor, de modo que el GC trabaja más (más pausas, mayor overhead), aunque no haya un leak evidente por conteo.
- Los archivos `.asdb` son bases SQLite usadas por Android Studio Profiler. Para extraer métricas como duraciones medias/ máximas de GC, native heap max por categoría o call stacks de asignación es necesario abrir esas capturas en Android Studio Profiler y en Perfetto (ui.perfetto.dev).
- Las BLOBs (campo `Data`) dentro de `UnifiedEventsTable` requieren decodificación para obtener información detallada (por ejemplo, tipos de objeto y tamaños reales). Puedo intentar un parseado automatizado, pero puede requerir mapear el formato interno usado por la versión del profiler (protobuf/serialización interna).
