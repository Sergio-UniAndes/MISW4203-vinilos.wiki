# Informe de Perfilamiento — Resumen

[DASHBOARD-ANALISIS](https://perfilamiento-vinilos.netlify.app/)

Descripción general
- Informe: `perfilamiento.html` — Informe comparativo de rendimiento de la app `com.misw4203.vinilos` entre tres dispositivos (Samsung SM-G780F, Poco M6 Pro, Xiaomi 11 Lite 5G NE).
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

Cómo reproducir / pasos siguientes recomendados
1. Reproducir la sesión en el Poco M6 Pro con Android Studio Profiler, capturar HPROF y traza completa.
2. Usar el visualizador de heap nativo y snapshots para comparar diferencias entre tiempos t0, tX y tFinal.
3. Identificar las clases y stacks que provocan las mayores asignaciones nativas y corregir liberación/uso de recursos.




