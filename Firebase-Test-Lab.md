# Pruebas de reconocimiento en Firebase Test Lab — Robo

> Reporte de la ejecución de una **Prueba Robo** sobre la app Vinilos en **Firebase Test Lab** como parte del cierre del Sprint 3. El objetivo es complementar el fuzzing local con Monkey (ver [[Monkey-Test|Monkey-Test]]) con un _crawl_ dirigido por modelo, ejecutado sobre un **dispositivo físico real** en la nube de Google, que ejercite la aplicación de forma automatizada y genere un sitemap, métricas de rendimiento, video de la sesión y un análisis automático de accesibilidad.

---

## 1. Objetivo

Las pruebas de _reconocimiento aleatorio_ buscan superficie de fallos que el conjunto scripted de pruebas (E2E con Espresso/Compose + unitarias JVM + instrumentadas de pantalla) no exhibe, porque éstas siguen rutas conocidas. Un crawler automático recorre la app sin guion:

- detecta **crashes y ANRs** bajo secuencias de eventos que un humano no produciría,
- evidencia **pantallas alcanzables pero no probadas** (sitemap),
- mide el **tiempo real de inicio en frío** y la **carga de CPU/memoria** durante el recorrido,
- aplica un **escaneo automático de accesibilidad** sobre cada pantalla visitada.

La diferencia con Monkey es importante:

- **Monkey** inyecta eventos puramente aleatorios (taps, swipes, key presses) — útil para destapar race conditions y mutaciones concurrentes, pero ineficiente al recorrer pantallas profundas porque no entiende la UI.
- **Robo** explora la app guiado por un modelo del árbol de vistas: ve los controles, los identifica, decide a dónde ir, ingresa texto sintético en campos, retrocede para cubrir caminos alternos. Es más cercano a un usuario exploratorio automatizado.

Las dos se complementan y por eso ambas integran la sección 3 de la [[Estrategia-de-Pruebas|Estrategia de Pruebas]] como "pruebas de reconocimiento aleatorio".

---

## 2. Configuración del test

| Parámetro              | Valor                                              |
| ---------------------- | -------------------------------------------------- |
| Tipo de prueba         | **Prueba Robo** (Robo test, ejecución automática)  |
| Proyecto Firebase      | `MISO-mobile-apps`                                 |
| Matriz de ejecución    | `matrix-1pm8vjafe6u29`                             |
| Artefacto bajo prueba  | APK debug de Vinilos (`com.misw4203.vinilos`)      |
| Dispositivo            | **Pixel 5** (modelo `redfin`, fabricante `google`) |
| Nivel de API           | **30** (Android 11, build `RQ3A.211001.001`)       |
| Orientación            | Vertical (Portrait)                                |
| Configuración regional | `en_US` (inglés Estados Unidos)                    |
| Play Services          | `26.13.32 (150400-895912391)`                      |
| Fecha de ejecución     | 23 de mayo de 2026, 12:13 p.m. (hora local)        |

### 2.1. Justificación del dispositivo

Pixel 5 / API 30 es el equipo de referencia recomendado en el codelab del curso ([Monkey + Rip tests — paso 3](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#3)). API 30 cubre Android 11, una versión de mediano-bajo riesgo de incompatibilidades respecto al objetivo del proyecto (`minSdk = 24`, target reciente) y es una de las imágenes "free tier" de Test Lab, lo que permite ejecutar la prueba sin costos adicionales para el curso.

### 2.2. Estrategia de crawl

Se usó el modo Robo **por defecto**, sin script de Robo (`robo_directives`, `robo_script.json`) ni credenciales pre-cargadas. Esto se eligió a propósito:

- el flujo de _login_ de Vinilos es por selección de rol en pantalla (no requiere credenciales), por lo que el crawler puede atravesar la auth sin guía,
- mantener el test sin parámetros adicionales evidencia el comportamiento "tal cual" frente a un usuario que abre la app por primera vez y la explora,
- los eventos de texto se generan automáticamente por Robo cuando aterriza en un `TextField` (campos de _Create Album_, búsqueda, comentarios).

---

## 3. Ejecución

La prueba se subió desde la consola web de Firebase siguiendo el tutorial [Monkey + Rip tests — paso 3](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#3), seleccionando:

1. **Test Lab → Probar una APK**.
2. APK debug recién compilada de Vinilos.
3. Tipo de prueba: **Robo**.
4. Matriz: **Pixel 5, nivel de API 30, vertical, `en_US`**.
5. Sin script Robo, sin credenciales, sin _deep links_.

Mientras el job estaba en cola, la consola mostró el estado `Pendiente`:

![Test Lab — job en estado Pendiente](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-overview-pendiente.png)

Tras la cola y el aprovisionamiento del dispositivo físico real, el job pasó a **Correcta** con `0` errores, `1` corrida exitosa y `1` dispositivo:

![Test Lab — job en estado Correcta](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-overview-correcta.png)

**Duración total:** `5 min 13 s`. **Tiempo efectivo de crawl:** `4 min 57 s` (el resto corresponde al aprovisionamiento del dispositivo y al teardown).

---

## 4. Resumen ejecutivo

| Métrica                     | Valor                                        |
| --------------------------- | -------------------------------------------- |
| Resultado global            | ✅ **Correcta**                              |
| Crashes detectados          | **0**                                        |
| ANRs detectados             | **0**                                        |
| Acciones ejecutadas         | **103**                                      |
| Actividades alcanzadas      | **2**                                        |
| Pantallas (estados) únicos  | **29**                                       |
| Tiempo de inicio (Activity) | **1 s 809 ms**                               |
| Problemas de accesibilidad  | **5** (1 menor + 4 sugerencias)              |
| Cobertura de roles          | _Visitor_ (login automático Robo)            |
| Profundidad máxima          | Detalle de álbum (HU02), con scroll y vuelta |

**Conclusión rápida:** la app es estable bajo exploración no guiada en un dispositivo físico real Pixel 5 API 30. No se observaron crashes, ANRs ni regresiones en los caminos explorados por Robo. Los hallazgos de accesibilidad detectados coinciden con la auditoría manual y ya están clasificados en [[Accesibilidad|Accesibilidad]] como no remediables o ya remediados.

---

## 5. Resultados del crawl

### 5.1. Estadísticas de exploración

La pestaña **Robo** de la consola muestra:

| Estadística              | Valor        |
| ------------------------ | ------------ |
| Tiempo de espera agotado | `4 min 57 s` |
| Acciones                 | `103`        |
| Actividades              | `2`          |
| Pantallas                | `29`         |

![Resumen del crawl Robo en la consola](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-overview.png)

> Las **2 actividades** detectadas son la `MainActivity` de la app (todos los flujos viven en una sola Activity con navegación Compose) y la pantalla auxiliar `Device Details` que Robo coloca como _Identify Yourself_ al inicio del crawl. Las **29 pantallas** corresponden a estados semánticos distintos del grafo de navegación de Compose (no a Activities), por eso son muchos más que actividades — esto es consistente con la arquitectura single-Activity + Navigation Compose del proyecto.

### 5.2. Distribución de acciones

Desglose de los 103 eventos inyectados (extraído de `actions.json`):

| Tipo de acción       | Cantidad |
| -------------------- | -------- |
| `TAP`                | 73       |
| `SWIPE`              | 14       |
| `TYPE_TEXT`          | 8        |
| `BACK`               | 6        |
| `LAUNCH` (implícito) | 1        |

**Todas las acciones reportan `executionResult: SUCCESS`** — Robo no encontró pantallas en las que se quedara atascado ni acciones que reventaran al ejecutarse.

### 5.3. Sitemap del crawl

El crawler generó un grafo dirigido con las transiciones entre estados visitados. Las pantallas más densas corresponden al **catálogo de Albums** (HU01) y al **detalle de un álbum** (HU02 / HU09), pero el grafo también alcanza Artists (HU03), Collectors (HU05) y la pantalla de _Create Album_ (HU07):

![Sitemap del crawl Robo](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-sitemap.png)

> El sitemap completo en alta resolución se versiona en `firebase-testlab-robo-artifacts/artifacts/output/sitemap.png`. La ramificación amplia de la zona inferior izquierda corresponde al detalle de álbumes y a la sección de _Collectors_ — Robo encontró que ambos caminos son productivos y los recorrió en profundidad. La zona superior con menos ramas es el bootstrap + selección de rol.

### 5.4. Capturas de pantalla del crawl

Robo guardó capturas de cada estado visitado. La grilla muestra el recorrido por las pantallas principales — _Select Your Profile_ (auth), _Albums_ con filtros (HU01), _Artists_ (HU03), _Collectors_ (HU05) y detalle de álbumes (HU02):

![Galería de capturas de pantallas visitadas](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-screenshots-grid.png)

---

## 6. Métricas de rendimiento

La pestaña **Rendimiento** consolida el perfil del dispositivo durante la corrida:

![Métricas de rendimiento del crawl](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-performance.png)

### 6.1. Tiempo de inicio

| Indicador                             | Valor          |
| ------------------------------------- | -------------- |
| Tiempo para la visualización inicial  | **1 s 809 ms** |
| Tiempo para la visualización completa | —              |

`1.8 s` para la primera pantalla en cold start sobre Pixel 5 API 30 es saludable. El valor _completa_ aparece sin dato porque Compose no reporta el _fully drawn_ explícito hasta que se invoca `reportFullyDrawn()`, lo cual es un punto de mejora opcional para próximas iteraciones, no un defecto.

### 6.2. Carga de CPU

- **Pico:** ~20% durante la composición inicial y el primer scroll del catálogo.
- **Promedio:** ~5–10% durante la navegación.
- **Picos secundarios:** coinciden con cargas de imágenes (covers) y con re-composiciones tras filtros.

### 6.3. Memoria

- **Banda observada:** 100 KiB – 200 KiB de RAM neta atribuida a la app (la consola reporta en KiB para no incluir el heap reservado pero no usado).
- **Tendencia:** estable, con escalones suaves al alcanzar nuevas pantallas. **Sin leaks visibles** en los 5 minutos de crawl.

### 6.4. Red

La gráfica de red queda en cero porque la corrida usó la versión **debug de Railway**, pero al momento de la prueba el backend estaba caído (ver [[Sprint-3]] y `Estrategia de Pruebas` §5.2 sobre backend local). El crawler trabajó con los estados de la app que no dependen del backend (auth, navegación, formulario _Create Album_ con validación local, etc.). Esto es esperado y no invalida los hallazgos de estabilidad.

---

## 7. Hallazgos de accesibilidad

La pestaña **Accesibilidad** de Test Lab ejecuta el mismo motor que Google Accessibility Scanner sobre las capturas generadas por Robo:

![Resumen de accesibilidad — categorías y conteo](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-overview.png)

| Categoría                    | Advertencias | Problemas menores | Sugerencias |
| ---------------------------- | ------------ | ----------------- | ----------- |
| Tamaño de objetivos táctiles | 0            | 0                 | 0           |
| Contraste bajo               | 0            | **1**             | 0           |
| Etiquetas de contenido       | 0            | 0                 | **4**       |
| Implementación               | 0            | 0                 | 0           |
| **Total**                    | **0**        | **1**             | **4**       |

### 7.1. Contraste bajo (1)

![Detalle de contraste bajo en una portada del backend](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-contrast.png)

La única advertencia de **contraste bajo** la reporta la portada del álbum _"Rubén Blades — Bellido de Luna"_, que es una imagen **devuelta por el backend** (no un asset propio). El texto que el scanner detecta dentro de la portada está pintado sobre un fondo oscuro con poca diferencia luminosa, pero **no es un widget de la app** sino un bitmap externo. Este hallazgo ya está clasificado en [[Accesibilidad|Accesibilidad]] como **no remediable en código** (categoría "contraste bajo de portadas oscuras del backend").

### 7.2. Etiquetas de contenido (4)

![Detalle de etiquetas de contenido duplicadas](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-albums.png)
![Detalle de etiquetas duplicadas en pantalla de detalle](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-cartagena.png)
![Detalle de etiquetas duplicadas — EMI](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-emi.png)
![Detalle de etiquetas duplicadas — fecha](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-date.png)

Las 4 sugerencias son del mismo patrón: **descripciones de elementos no únicas dentro de la misma pantalla**.

| #   | Texto duplicado      | Ejemplos | Contexto                                                                                                                                                                                                                                                                                                                                                                  |
| --- | -------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `"Albums"`           | 21       | Cada `AlbumTileCard` del grid expone el texto _Albums_ cuando se aplana en el árbol de accesibilidad porque comparten estilo y rol semántico. Se conserva por intencionalidad UX (todas las tarjetas se anuncian como "álbum"), y el detalle se diferencia con `onClickLabel` ("Open album: {title} by {artist}") ya introducido en la auditoría manual de accesibilidad. |
| 2   | `"Cartagena Nights"` | 3        | Título del álbum + título del header + alt de la portada apilados. Es la misma información presentada en tres formas; el scanner las cuenta como duplicadas.                                                                                                                                                                                                              |
| 3   | `"EMI"`              | 2        | Sello discográfico aparece como chip y como campo en el detalle.                                                                                                                                                                                                                                                                                                          |
| 4   | `"Nov 24, 2019"`     | 2        | Fecha de release aparece como chip y como campo en el detalle.                                                                                                                                                                                                                                                                                                            |

> **Análisis:** los 4 casos corresponden a información **deliberadamente repetida** en distintas zonas visuales de la pantalla por diseño (header + ficha técnica), y los _clickables_ ya están marcados con `Role.Button` + `onClickLabel` contextual desde la auditoría manual del Accessibility Scanner. El scanner automático de Test Lab no distingue intencionalidad — por eso son **sugerencias**, no problemas — y no implican acción adicional. Quedan documentadas por completitud y trazabilidad en [[Accesibilidad|Accesibilidad]].

### 7.3. Diferencia con la auditoría manual (Sprint 3)

La auditoría manual con **Accessibility Scanner + TalkBack** ejecutada en el mismo sprint cubrió **64 capturas** sobre los dos roles (Visitor + Collector) y consolidó **7 categorías únicas** de hallazgos. Robo, al ejecutarse con un solo rol implícito (sin login de Collector) y con 5 min de crawl, **vio menos pantallas accionables** que la auditoría manual y por eso reportó menos categorías. Ambos análisis son consistentes: lo que Robo encontró está incluido en lo que la auditoría manual ya documentó.

---

## 8. Hallazgos de estabilidad

**No se detectaron crashes ni ANRs durante el crawl.** Esto es coherente con:

- El cierre de los **2 crashes reales** que Monkey había evidenciado en este mismo sprint (concurrent change en `LazyVerticalGrid` y back stack desincronizado al volver de _Create Album_, ambos resueltos — ver [[Monkey-Test|Monkey-Test]] §3).
- La ejecución de Robo sobre la rama con esos fixes integrados.

Las **103 acciones** ejecutadas incluyeron:

- 73 taps sobre tarjetas de álbum, chips de filtro, tabs de navegación, botones de favorito, FAB de creación y campos de texto;
- 14 swipes (scroll vertical y horizontal en grids/listas);
- 8 entradas de texto sintético en campos de formulario (incluyendo el formulario _Create Album_);
- 6 _back press_ (cierre de detalles, retorno desde formularios).

Todas se ejecutaron sin error reportado y sin que el crawler quedara atrapado en un loop.

---

## 9. Conclusiones

1. **Estabilidad confirmada.** Tras los fixes aplicados en Sprint 3 a raíz de los hallazgos de Monkey, Robo no encuentra crashes en un dispositivo físico real con 103 acciones y 29 pantallas exploradas.
2. **Cobertura adicional.** Robo alcanzó 29 estados de navegación distintos sin guion, lo que confirma que el grafo de Compose es _crawleable_ y no presenta dead-ends inesperados.
3. **Rendimiento sano.** `1.8 s` de cold start, CPU promedio de un dígito y memoria estable en 5 minutos de exploración continua — la app no presenta degradación bajo uso prolongado en el dispositivo de referencia.
4. **Accesibilidad alineada.** Los 5 hallazgos del scanner automático están **subsumidos** por la auditoría manual con Accessibility Scanner + TalkBack documentada en [[Accesibilidad|Accesibilidad]]: 1 contraste no remediable (portadas del backend) + 4 sugerencias de etiquetas duplicadas por diseño.
5. **Complementariedad con Monkey.** Las dos pruebas se complementan: Monkey destapó los crashes de race condition (fuzzing crudo), Robo verificó la exploración guiada por modelo sobre dispositivo físico tras los fixes. Ninguna por sí sola hubiera dado este nivel de evidencia.

**Resultado final:** la prueba Robo en Firebase Test Lab queda como cierre de la línea de _pruebas de reconocimiento aleatorio_ del Sprint 3, con la app en estado verde y trazabilidad completa.

---

## 10. Artefactos de prueba

Todos los artefactos descargados desde la consola de Firebase Test Lab (botón _Ver artefactos de prueba_) están versionados en el repositorio bajo `firebase-testlab-robo-artifacts/`:

| Archivo                                | Tamaño      | Descripción                                                                                          |
| -------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------- |
| `actions.json`                         | 38 KB       | Secuencia completa de las 103 acciones ejecutadas (tipo, timestamps, screen origen/destino, target). |
| `crawlscript.json`                     | —           | Script reconstruido del crawl, útil para replay determinístico en futuras corridas.                  |
| `logcat`                               | 12 MB       | Logcat completo del dispositivo durante la corrida.                                                  |
| `robo_results.pb`                      | —           | Protobuf con el resultado consolidado de Robo (estados, transiciones, screenshots, métricas).        |
| `video.mp4`                            | —           | Video MP4 de toda la sesión de crawl (5 min 13 s).                                                   |
| `artifacts/0.png` … `artifacts/28.png` | 29 archivos | Capturas individuales de cada pantalla única visitada por Robo.                                      |
| `artifacts/output/sitemap.png`         | —           | Grafo dirigido del crawl (la imagen embebida en §5.3 de este reporte).                               |

> Descargar artefactos: [`firebase-test-lab-robo-artifacts.zip`](https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/download/v3.0.0-sprint3/firebase-test-lab-robo-artifacts.zip).

---

## 11. Capturas de la consola web de Firebase

Esta sección consolida las capturas tomadas directamente de la consola web `console.firebase.google.com` para evidenciar la ejecución y los resultados, como se solicita en la guía del codelab del curso.

### 11.1. Estado del job en cola

![Job en cola — estado Pendiente](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-overview-pendiente.png)

### 11.2. Job finalizado

![Job finalizado — estado Correcta](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-overview-correcta.png)

### 11.3. Pestaña Robo — estadísticas y sitemap

![Pestaña Robo con estadísticas y grafo](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-overview.png)

### 11.4. Pestaña Registros (logcat resumido)

![Pestaña Registros del crawl](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-logs.png)

### 11.5. Pestaña Capturas de pantalla

![Pestaña Capturas con la grilla de los 29 estados](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-screenshots-grid.png)

### 11.6. Pestaña Videos

![Pestaña Videos del crawl](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-video.png)

### 11.7. Pestaña Rendimiento

![Pestaña Rendimiento — CPU, memoria, red](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-performance.png)

### 11.8. Pestaña Accesibilidad — resumen

![Pestaña Accesibilidad — desglose por categoría](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-overview.png)

### 11.9. Pestaña Accesibilidad — desglose por hallazgo

![Detalle de contraste bajo en portada](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-contrast.png)

![Detalle de etiquetas duplicadas — Albums](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-albums.png)

![Detalle de etiquetas duplicadas — Cartagena Nights](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-cartagena.png)

![Detalle de etiquetas duplicadas — EMI](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-emi.png)

![Detalle de etiquetas duplicadas — fecha de release](https://github.com/sergio-uniandes/misw4203-vinilos/wiki/images//firebase-testlab-robo-a11y-labels-date.png)

---

## 12. Referencias

- Codelab del curso, paso 3: [Pruebas Robo en Firebase Test Lab](https://thesoftwaredesignlab.github.io/SE4MACodelabs/monkey-rip-tests/index.html#3).
- Documentación oficial: [Firebase Test Lab — Robo test](https://firebase.google.com/docs/test-lab/android/robo-ux-test).
- Reporte complementario de Monkey: [[Monkey-Test|Monkey-Test]].
- Auditoría manual de accesibilidad: [[Accesibilidad|Accesibilidad]].
- Estrategia general del sprint: [[Sprint-3|Sprint-3]].
- Estrategia general de pruebas: [[Estrategia-de-Pruebas|Estrategia de Pruebas]].
