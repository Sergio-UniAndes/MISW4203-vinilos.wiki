# Estrategia de Pruebas

> **Documento vivo.** Esta estrategia evoluciona a lo largo de las 3 iteraciones del proyecto. La sección [Alcance por iteración](#6-alcance-por-iteración) se actualiza al inicio de cada sprint; el resto del documento se ajusta solo cuando cambia una decisión estructural (herramienta, framework, criterio).

---

## 1. Propósito

Definir cómo el equipo asegura la calidad funcional de la aplicación móvil **Vinilos** a lo largo de las 3 iteraciones de desarrollo. El documento establece los tipos de prueba que se aplicarán, las herramientas, los criterios de entrada y salida, el manejo de defectos y la responsabilidad de cada miembro del equipo, de forma que cualquier historia de usuario incorporada al proyecto tenga un camino claro de validación.

## 2. Alcance general

### 2.1. En alcance

- Validación funcional de cada historia de usuario (HU) seleccionada por iteración.
- Pruebas end-to-end (E2E) sobre la UI de la aplicación Android.
- Pruebas unitarias de la capa de dominio y presentación (`ViewModel`, casos de uso, políticas).
- Pruebas de integración sobre la capa de datos cuando la HU lo amerite (mapeos, repositorios).
- Verificación visual y de comportamiento sobre el flujo de navegación entre módulos (`feature-auth`, `feature-home`, y posteriores).
- Ejecución de las pruebas automatizadas como parte del ciclo local de desarrollo (pre-merge).

### 2.2. Fuera de alcance

- Pruebas de rendimiento, carga o estrés sobre el backend provisto por el curso (no se gestiona ni se aloja por el equipo).
- Pruebas de seguridad (pentesting, OWASP Mobile).
- Pruebas de accesibilidad automatizadas (se revisan manualmente en UX, no se miden como criterio de aceptación).
- Pruebas sobre versiones de Android inferiores a la 5.0 (API 21, Lollipop). El proyecto fija `minSdk = 24` (Android 7.0).
- Pruebas sobre dispositivos iOS.

## 3. Niveles y tipos de prueba

La estrategia sigue una pirámide de pruebas adaptada al contexto Android + Compose:

| Nivel          | Tipo                                          | Objetivo                                                                                                                                                                                                                                                          | Herramienta                                                                                                                            |
| -------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Base           | Pruebas unitarias (JVM)                       | Validar lógica de `ViewModel`, casos de uso y políticas de permisos sin depender de Android.                                                                                                                                                                      | JUnit 4 + `kotlinx-coroutines-test`                                                                                                    |
| Intermedio     | Pruebas de mapeo y repositorio                | Validar `AlbumMapper` (DTO → dominio) y `RemoteHomeRepository` contra un fake del `HomeService` (sin red).                                                                                                                                                        | JUnit 4 + fakes en memoria                                                                                                             |
| Intermedio     | Pruebas del Service Adapter (HTTP)            | Validar `HttpHomeService` (transporte + parseo JSON) contra respuestas simuladas, incluidos códigos de error y payloads malformados.                                                                                                                              | JUnit 4 + `okhttp3:mockwebserver` + `org.json:json` real                                                                               |
| Superior       | Pruebas E2E automatizadas (UI instrumentadas) | Validar flujos completos de la aplicación ejecutándose sobre un dispositivo/emulador Android.                                                                                                                                                                     | **Espresso** + **Compose UI Test** (`createAndroidComposeRule`)                                                                        |
| Complementario | Pruebas E2E manuales                          | Cubrir escenarios exploratorios, visuales y de experiencia difíciles de automatizar.                                                                                                                                                                              | Plan de casos de prueba + dispositivos físicos/emuladores                                                                              |
| Complementario | Pruebas basadas en APIs                       | Validar contratos del microservicio de álbumes, artistas, tracks y coleccionistas desde fuera de la app.                                                                                                                                                          | Postman / `curl` documentados en la wiki                                                                                               |
| Complementario | Pruebas de accesibilidad                      | Detectar elementos sin contentDescription, contrastes insuficientes, touch targets < 48dp y verificar el anuncio de TalkBack.                                                                                                                                     | **Google Accessibility Scanner** (modo _Record_) + **Google TalkBack** sobre emulador/dispositivo                                      |
| Complementario | Pruebas de reconocimiento aleatorio           | Estresar la app con secuencias aleatorias de eventos (taps, swipes, rotaciones, IME) para detectar crashes, ANRs e inestabilidad de Compose que el test scripted no provoca; complementadas con un crawl dirigido por modelo sobre dispositivo físico en la nube. | **Android `Monkey`** (UI/Application Exerciser, vía `adb shell monkey`) + **Firebase Test Lab** con **Robo test** sobre Pixel 5 API 30 |

**Nota sobre Espresso + Compose.** Dado que la UI de Vinilos está construida 100% en Jetpack Compose (no hay XML), las pruebas E2E automatizadas se implementan combinando:

- `androidx.test.espresso:espresso-core` para navegación, lanzamiento de actividad e interacciones de sistema.
- `androidx.compose.ui:ui-test-junit4` (`createAndroidComposeRule`, `onNodeWithText`, `performClick`, `waitUntil`, etc.) para localización e interacción con nodos Compose.

Ambas bibliotecas conviven en el mismo test y se consideran parte del stack "Espresso" a efectos de esta estrategia, siguiendo la práctica oficial de Android para apps Compose.

## 4. Principios y prácticas

1. **Pruebas continuas.** Cada historia de usuario entra a la rama de desarrollo con sus pruebas automatizadas asociadas. Un PR sin pruebas para la HU que implementa no se aprueba.
2. **Una HU, un conjunto de escenarios.** Por cada HU seleccionada en la iteración existirá al menos un escenario E2E automatizado que recorra su camino feliz y, cuando aplique, un escenario alterno (error, permisos insuficientes, red caída).
3. **Aislamiento de dependencias externas.** Las pruebas unitarias de `ViewModel` y casos de uso no deben depender de la red, del almacenamiento ni del dispatcher principal. Se usan `FakeRepository`, `MainDispatcherRule` y `StandardTestDispatcher`.
4. **Determinismo.** Las pruebas E2E usan `waitUntil` sobre estados semánticos observables (por ejemplo, presencia de un texto) y no `Thread.sleep`. Ver `AuthHomeFlowTest` como referencia.
5. **Trazabilidad.** Cada escenario automatizado referencia en su nombre o comentario la HU que cubre (ej. `selectingVisitor_navigatesToHome` ↔ flujo de autenticación previo a HU01).
6. **Defectos como issues.** Cualquier defecto encontrado durante la ejecución (manual o automatizada) se reporta como _issue_ en el repositorio con la etiqueta `bug`, la HU afectada y los pasos para reproducirlo.

## 5. Entornos y datos de prueba

### 5.1. Dispositivos y versiones

- **Objetivo de soporte declarado por el curso:** Android Lollipop (API 21) y superior.
- **Objetivo real del proyecto:** Android 7.0 (API 24) y superior, por dependencias del stack Compose utilizado.
- **Emuladores de referencia:** Medium Phone (Pixel) con Android 14 (API 34) para ejecución diaria; emuladores con API 24 y API 28 para verificación de compatibilidad antes de cada release.
- **JDK de ejecución:** 21, alineado con la configuración del proyecto (`sourceCompatibility = VERSION_21`).

### 5.2. Backend y datos

- La aplicación consume el microservicio REST del curso (`GET /albums`, `GET /albums/{id}` para HU01 y HU02).
- Durante el desarrollo local, el servicio se expone en `http://localhost:3000/`, accedido desde el emulador Android como `http://10.0.2.2:3000/`.
- En pruebas del adapter HTTP (`HttpHomeServiceTest`) se levanta un `MockWebServer` por test que sirve payloads canónicos para validar parseo, códigos de error (404, 500), payloads malformados, arrays vacíos y entradas no-objeto. Esto cubre HU01 (`getAlbums`) y HU02 (`getAlbum`) sin tocar el backend real.
- En pruebas del repositorio (`RemoteHomeRepositoryTest`) se usa un `FakeHomeService` para aislar el mapeo DTO → dominio del transporte.
- Las pruebas unitarias usan la implementación real de `org.json` (vía `testImplementation("org.json:json:20240303")`) en vez de los stubs de Android, que no implementan métodos como `JSONArray.length()`.
- En pruebas E2E automatizadas que dependen del backend, se asume el servicio arriba; si no es posible garantizarlo en CI local, el escenario se marca como manual en el inventario de casos.

### 5.3. Sesión y roles

La aplicación maneja dos roles (`Visitor`, `Collector`) almacenados en memoria. Los escenarios de prueba deben cubrir ambas perspectivas cuando la HU implica permisos diferenciados (p. ej., HU07 solo aplica a `Collector`).

## 6. Alcance por iteración

La distribución de historias de usuario a lo largo de los 3 sprints es la siguiente:

| Id   | Nombre                              | Rol           | Puntos | Sprint   |
| ---- | ----------------------------------- | ------------- | ------ | -------- |
| HU01 | Consultar catálogo de álbumes       | Visitante     | 2      | Sprint 1 |
| HU02 | Consultar detalle de un álbum       | Visitante     | 3      | Sprint 1 |
| HU03 | Consultar listado de artistas       | Visitante     | 2      | Sprint 2 |
| HU04 | Consultar detalle de un artista     | Visitante     | 3      | Sprint 2 |
| HU07 | Crear un álbum                      | Coleccionista | 5      | Sprint 2 |
| HU05 | Consultar listado de coleccionistas | Visitante     | 2      | Sprint 3 |
| HU08 | Asociar tracks con un álbum         | Coleccionista | 3      | Sprint 3 |
| HU09 | Comentar un álbum                   | Coleccionista | 2      | Sprint 3 |

### Iteración 1

- **Foco de pruebas:** E2E manuales y basadas en APIs + E2E automatizadas con Espresso/Compose UI Test, complementadas con unitarias sobre `ViewModel`, casos de uso, mapper y la nueva capa de Service Adapter HTTP.
- **HUs cubiertas:** HU01 (consultar catálogo de álbumes) y HU02 (consultar detalle de un álbum), ambas desde el rol _Visitante_; los escenarios de visibilidad de acciones por rol también se ejercitan desde _Coleccionista_ como precondición para HU07–HU09.
- **Cobertura por capa:**
  - **UI / ViewModels:** `HomeViewModel` (HU01), `AlbumDetailViewModel` (HU02), `AuthViewModel` (precondición), `BootstrapViewModel` (arranque).
  - **Dominio / mappers:** `AlbumMapper` con casos límite (campos faltantes, fallbacks, `cover` vs `image`, ratings clamped, etc.).
  - **Datos / Service Adapter:** `RemoteHomeRepository` con fake `HomeService` (mapeo) + `HttpHomeService` con `MockWebServer` (transporte + parseo + manejo de errores).
  - **`core:utils`:** `DefaultPermissionsPolicy` (matriz de roles) e `InMemorySessionRepository` (ciclo de vida de la sesión).
  - **E2E:** flujo `Bootstrap → Auth → Home`, navegación a detalle de álbum (HU02) y diferenciación visual por rol.
- **Entregables de prueba:** inventario de casos en la página `Sprint-1`, scripts automatizados en el módulo correspondiente (`app/src/androidTest`, `feature-*/src/test`, `core/utils/src/test`), reporte de ejecución y _issues_ de defectos encontrados.
- **Observaciones:**
  - El flujo de selección de rol (pantalla de autenticación) no corresponde a una HU formal, pero es precondición para llegar a la pantalla de catálogo, por lo que se incluye en los escenarios E2E como paso previo al flujo de HU01 y HU02.
  - Tras la introducción del patrón **Service Adapter** (`HomeService` / `HttpHomeService`), el repositorio y el adaptador HTTP se prueban por separado: el primero con un fake del service (rápido, sin red), el segundo contra `MockWebServer` (transporte real, payloads simulados). Este split queda como referencia para nuevos servicios de iteraciones siguientes.

### Iteración 2

- **Foco de pruebas:** mantenimiento de los escenarios E2E y unitarios de Sprint 1, más nueva cobertura para artistas (HU03 + HU04, ambos como _Visitor_) y la primera funcionalidad de escritura — creación de álbum (HU07, rol _Collector_). Adicionalmente se prueban las **mejoras de desempeño** introducidas en este sprint: cache en memoria + Room (con TTL) sobre catálogo y artistas.
- **HUs cubiertas:** HU03 (listado de artistas), HU04 (detalle de artista) y HU07 (crear álbum, rol _Coleccionista_).
- **Cobertura por capa:**
  - **UI / ViewModels:** `ArtistsViewModel` (HU03), `ArtistDetailViewModel` (HU04), `CreateAlbumScreen` ejercitado vía E2E (HU07). `HomeViewModel` se mantiene como regresión de Sprint 1.
  - **Pantallas Compose** (instrumentadas en `:feature-home`): `ArtistsScreen` (lista + búsqueda + estado vacío + click) y `ArtistDetailScreen` (héroe, discografía vacía, "no encontrado"), ambas con repositorios fake — independientes del backend.
  - **Domain / use cases:** `CreateAlbumUseCase` (delegación a repositorio en éxito y fracaso). `ObserveArtistsUseCase` y `ObserveArtistDetailUseCase` se ejercitan transitivamente vía sus ViewModels.
  - **Datos / Service Adapter:** `RemoteArtistsRepository` con fake `ArtistsService` (mapeo + cache); `HttpArtistsService` con `MockWebServer` cubriendo `GET /musicians` (6 casos: 200, 500, 404, JSON malformado, array vacío, entradas no-objeto) y `GET /musicians/{id}` (5 casos: 200 con álbumes, 200 sin álbumes, 404, 500, JSON malformado).
  - **Cache local (Room) y combinación memoria → Room → red:** `RoomAlbumsLocalCacheTest` y `RoomArtistsLocalCacheTest` con Robolectric (TTL, escritura/lectura, reemplazo, filas sin id); `RemoteHomeRepositoryTest` y `RemoteArtistsRepositoryTest` extendidos para validar que el cache emite primero y que la red persiste sin emisiones duplicadas.
  - **E2E `:app`:** `ArtistsEspressoTest` (acceso a la pestaña _Artists_ desde _Visitor_), `ArtistDetailNavigationEspressoTest` (apertura del artista destacado y regreso vía back de sistema; data-dependent, se salta con `Assume` si el backend no está), `CreateAlbumNavigationEspressoTest` (visibilidad y formulario _Create Album_ como _Collector_; ausencia del botón como _Visitor_).
- **Entregables de prueba:** inventario de casos en la página `Sprint-2`, scripts versionados en el repo (`app/src/androidTest`, `feature-home/src/{androidTest,test}`, `feature-auth/src/test`, `core/utils/src/test`), evidencia de ejecución (capturas de los reportes HTML adjuntas al cierre del sprint, ver §12.2) y _issues_ por defectos detectados.
- **Observaciones:**
  - Los tests `ArtistsScreenTest` y `ArtistDetailScreenTest` viven en `:feature-home/src/androidTest` (instrumentados a nivel de Composable) y **no** se ejecutan dentro de `./gradlew :app:connectedDebugAndroidTest`. Para ejercitarlos hay que correr `./gradlew :feature-home:connectedDebugAndroidTest` aparte. Ambos están reportados en el inventario del sprint.
  - Se adoptó **Robolectric 4.10.3** únicamente para los tests de Room (necesitan un `Context` Android pero no un emulador). Se inyecta `NoopAlbumsLocalCache` / cache fake en los tests de repositorio que no quieren tocar Room.
  - Un escenario E2E de HU04 depende de que el backend devuelva al menos un artista; se marca como skip vía `Assume` cuando el catálogo viene vacío. Esto evita falsos rojos en CI/local sin red, pero implica que el resultado del test se reporta como _ignorado_ — no como _pasa_ — cuando aplica.

### Iteración 3

- **Foco de pruebas:** mantenimiento de los escenarios E2E y unitarios de Sprints 1 y 2, más nueva cobertura para coleccionistas (HU05, _Visitor_), asociación de tracks a un álbum (HU08, _Collector_) y comentarios sobre un álbum (HU09, _Collector_). Adicionalmente se cubren las **extensiones de resiliencia** introducidas en este sprint: nuevo cache local Room para coleccionistas y `readStale()` como fallback offline en todos los caches existentes (albums + artists + collectors).
- **HUs cubiertas:** HU05 (listado de coleccionistas), HU08 (asociar tracks a un álbum) y HU09 (comentar un álbum).
- **Cobertura por capa:**
  - **UI / ViewModels:** `AlbumDetailViewModel` extendido para el diálogo _Add Track_ (HU08) y el composer de comentarios (HU09) — 13 tests JVM nuevos. `CollectorsViewModel` (HU05) se ejercita transitivamente vía las pruebas instrumentadas E2E (TC113/TC114) y los tests de repositorio (TC174–TC181), siguiendo el patrón establecido para `ArtistsViewModel` en Sprint 2.
  - **Pantallas Compose** (instrumentadas en `:feature-home`): `AlbumDetailCommentsScreenTest` (HU09, 5 tests) ejercita la visibilidad del composer por rol, el estado vacío, la habilitación condicional del botón _Post_ y el rendering de un comentario existente como `CommentRow` con `testTag` estable. Sigue el patrón de `ArtistsScreenTest`/`ArtistDetailScreenTest` del Sprint 2 (independiente del backend, repositorios fake).
  - **Domain / use cases:** `PostCommentUseCase` (HU09, 8 tests) — validación de descripción, rango de rating `0..5`, disponibilidad del coleccionista (sealed `Result` con `EmptyDescription`, `InvalidRating`, `NoCollector`, `NetworkError`, `Success`). `AddTrackUseCase` (HU08) se ejercita transitivamente vía `AlbumDetailViewModelTest#onConfirmAddTrack_*` y `HttpHomeServiceTest#addTrack_*` (no se añade un test dedicado al use case por seguir el patrón existente de delegación trivial al repositorio).
  - **Mappers:** `CommentMapper` (HU09, 8 tests) — descarta comentarios con descripción nula/blanca, clampa el rating a `0..5` y aplica el id por defecto cuando el backend no lo devuelve.
  - **Datos / Service Adapter:** `RemoteCollectorsRepository` con fake `CollectorsService` (mapeo + cache + offline fallback); `HttpCollectorsService` con `MockWebServer` cubriendo `GET /collectors` (8 casos: 200, parseo de `albumCount` desde el array `collectorAlbums`, ausencia del array, 500, 404, JSON malformado, array vacío, entradas no-objeto). `HttpHomeService` extendido con 4 casos para `POST /albums/{id}/tracks` (201, 200, 400, 500). `HttpCommentsService` con `MockWebServer` cubriendo `GET /albums/{id}/comments` (5 casos) y `POST /albums/{id}/comments` (3 casos, incluyendo verificación del payload `{description, rating, collector:{id}}`).
  - **Repositorio de comentarios:** `RemoteCommentsRepository` (HU09, 8 tests) — emisiones reactivas vía `MutableStateFlow<Map<albumId, List<AlbumComment>>>`, descarte de comentarios con descripción en blanco al refrescar, append optimista en `postComment` y, lo más importante, `mergePreservingLocalAppends` para que un comentario recién posteado sobreviva a un GET inmediato que aún no lo refleje (consistencia eventual del microservicio).
  - **Cache local (Room) extendido:** `RoomCollectorsLocalCacheTest` (HU05, 6 casos: read/write, TTL, replace atómico, `readStale` offline, descarte de filas sin id) replica el patrón de `RoomAlbumsLocalCacheTest` y `RoomArtistsLocalCacheTest`. Estos dos últimos suman 1 caso cada uno (`readStale_returnsExpiredEntries_forOfflineFallback`) para validar la nueva API. `VinilosDatabase` sube a `version = 2` con `fallbackToDestructiveMigration()` (aceptable en debug/MVP). `RemoteHomeRepositoryTest` y `RemoteArtistsRepositoryTest` ganan 3 casos cada uno (caída de red con cache fresco, sin cache, y conservación del cache cuando el service colapsa el fallo a `[]`).
  - **E2E `:app`:** `CollectorsEspressoTest` (acceso a la pestaña _Collectors_ desde ambos roles, HU05); `AddTrackEspressoTest` (visibilidad del FAB por rol + apertura/cierre del `BottomSheetDialog`, HU08); `PostCommentEspressoTest` (visibilidad del composer por rol y existencia de la sección _Comments_, HU09). Los tres son data-dependent en el detalle de un álbum del catálogo: si Railway devuelve la lista vacía, los pasos posteriores se saltan con `Assume`.
  - **Accesibilidad (manual con Accessibility Scanner + TalkBack):** se ejecutó un recorrido completo de la app en modo _Record_ del scanner, con TalkBack activo, cubriendo los flujos de _Visitor_ y _Collector_ (auth → albums → filtros → detalle → artists → search → collectors → search → add track → comment → create album). Sobre las 64 capturas generadas se consolidaron **7 categorías únicas** de hallazgos: descripción duplicada de la lupa entre `TopAppBar` y `SearchBar`; _Edit_/_Delete_ idénticos por tarjeta (`MiniActionPill`); _touch target_ de 28dp en el rating selector del composer (HU09); contraste insuficiente en los chips de _Create Album_ (HU07); items sin label en `BottomNavigationBar` / `VinilosFilterChip` / FAB _Add Album_; OCR sobre texto pintado dentro de las portadas (no remediable en código); contraste bajo de portadas oscuras del backend (no remediable en código). **5 categorías** quedaron corregidas (`Role.Tab`/`Role.Button`/`Role.RadioButton` + `onClickLabel` idiomáticos de Compose, `sizeIn(minHeight = 48.dp)` en todos los _clickables_, paleta `FilterChipDefaults` accesible, semántica merge en `CommentRow`, descripciones contextuales por álbum/artista/coleccionista). **2 categorías** quedan documentadas como no remediables (OCR sobre assets + contraste de portadas del backend). Detalle completo en la página [[Accesibilidad|Accesibilidad]] de la wiki.
  - **Reconocimiento aleatorio (Monkey + Firebase Test Lab Robo):** se ejecutaron dos pruebas complementarias de tipo _random/recognition_ para estresar la app fuera del happy path:
    - **Android Monkey** (UI/Application Exerciser, vía `adb shell monkey -p com.misw4203.vinilos`): **22 corridas** sobre emulador con seeds y conteos variados (100 → 27 000 eventos por corrida; total agregado del orden de 160 k+ eventos inyectados). El fuzzing reveló **2 crashes reales de la app** (`IllegalStateException: Unsupported concurrent change during composition` en `LazyVerticalGrid` de `HomeScreen` y `Attempted to pop Destination ... route=auth` por back stack desincronizado al volver de _Create Album_) y **1 crash externo del IME** (`com.google.android.inputmethod.latin`, ajeno a la app). Ambos crashes de aplicación se cerraron en este sprint: snapshots inmutables + `itemsIndexed` con key estable en `HomeScreen.kt`/`RemoteHomeRepository.kt`, y navegación atómica con `popUpTo(...)` en `VinilosApp.kt`. Los re-tests con la misma seed pasaron sin crash. Reporte consolidado, tabla de errores con issues asociados y matriz de cobertura de fixes en [[Monkey-Test|Monkey-Test]].
    - **Firebase Test Lab — Robo** sobre **Pixel 5 (API 30, Android 11, locale `en_US`, orientación _Portrait_)**: 1 corrida de **5 min 13 s** con resultado _Correcta_, **103 acciones** ejecutadas, **2 actividades** y **29 pantallas** distintas exploradas (sitemap completo capturado por el crawler). Tiempo de inicio de la app: **1 s 809 ms**. **0 crashes** detectados. El módulo de _Accesibilidad_ de Test Lab reportó **5 problemas** (1 _contraste bajo_ menor en una portada oscura del backend + 4 _sugerencias_ de etiquetas de contenido duplicadas — todas ya analizadas y categorizadas como no remediables en la auditoría con Accessibility Scanner). Detalle completo, sitemap, métricas de rendimiento y artefactos en [[Firebase-Test-Lab|Firebase-Test-Lab]].
- **Entregables de prueba:** inventario completo de casos (TC113–TC203, 91 nuevos del Sprint 3) en la página [Sprint-3](Sprint-3), scripts versionados en el repo (`app/src/androidTest`, `feature-home/src/{androidTest,test}`, `feature-auth/src/test`, `core/utils/src/test`), evidencia de ejecución (capturas embebidas en la wiki bajo `/wiki/images/sprint3-*.png`), resultados crudos de la prueba de accesibilidad versionados en [`accessibility-scanner-results.zip`](https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/download/v3.0.0-sprint3/accessibility-scanner-results.zip) y _issues_ por defectos detectados.
- **Observaciones:**
  - Las HUs nuevas mantienen el mismo patrón **MVVM + Clean Architecture + Repository–Service–Adapter** consolidado en Sprints 1 y 2; no hay arquitectura nueva que justificar — sólo más superficie sobre el mismo modelo. La única variación legítima es que `RemoteCommentsRepository` adopta un cache **per-album** (`Map<String, List<AlbumComment>>`) en vez del `List<T>?` plano de los catálogos, porque los comentarios son una lista que crece por álbum y no un catálogo refrescable. Se documenta en la sección "Buenas prácticas de desempeño y prevención de ANR" del [Sprint-3](Sprint-3).
  - HU09 **no añade entidad Room**. Persistir comentarios sin sincronización robusta multi-dispositivo generaría inconsistencias. El cache caliente en memoria + el merge cubren el caso de uso de "no perder el comentario que acabo de postear", que es la garantía operativa relevante para el usuario.
  - El test instrumentado del flujo completo de _Post Comment_ (escritura → click → aparición en la lista) se intentó implementar en `AlbumDetailCommentsScreenTest` pero resultó flaky en el emulador por un race entre `SharingStarted.Eagerly` y el timing del click. Esa transición se valida íntegramente a nivel JVM en `AlbumDetailViewModelTest#onPostComment_onSuccess_clearsDraft_emitsEffect` (TC136), y a nivel de UI sólo se valida el render del comentario pre-existente (TC124). Esta es la única transición que no se ejercita end-to-end en el emulador; queda documentada como compromiso consciente y no como defecto.
  - Para correr Gradle localmente con Kotlin 1.9.24 hay que apuntar a JDK 21 (p. ej. JBR de Android Studio). JDK 24 falla en configuración con `JvmVendorSpec.IBM_SEMERU does not exist`. No es un cambio del proyecto, sino una restricción del entorno del desarrollador.

## 7. Organización del código de pruebas

```text
app/
  src/
    androidTest/kotlin/...   # Pruebas E2E instrumentadas (Espresso + Compose UI Test)
feature-auth/
  src/
    test/kotlin/...          # Pruebas unitarias JVM (ViewModel, use cases)
feature-home/
  src/
    test/kotlin/...          # Pruebas unitarias JVM (ViewModel, use cases)
core/utils/
  src/
    test/kotlin/...          # Pruebas de políticas de permisos y repositorios en memoria
```

**Convenciones:**

- Los tests instrumentados que recorren varios módulos viven en `:app` porque es el único módulo con `MainActivity` y el grafo de navegación completo.
- Los tests unitarios viven en el módulo del componente bajo prueba.
- Fakes y utilidades de prueba (p. ej., `MainDispatcherRule`) se duplican por módulo mientras no exista un módulo `:core:testing`; cuando existan 2 o más duplicados se promoverán a ese módulo.

## 8. Criterios de entrada y salida

### 8.1. Entrada a la ejecución de pruebas de una HU

- La HU tiene criterios de aceptación escritos en el _issue_ correspondiente.
- El código de la HU compila localmente (`./gradlew assembleDebug` exitoso).
- El backend requerido por la HU está disponible en el entorno local o mockeado.

### 8.2. Salida (definition of done de pruebas) de una HU

- Existe al menos un escenario E2E automatizado que cubre el camino feliz de la HU y se ejecuta verde en el emulador de referencia.
- Las pruebas unitarias del `ViewModel` / caso de uso asociado se ejecutan verdes (`./gradlew test`).
- Los defectos detectados están reportados como _issues_ y, si son bloqueantes, resueltos antes del release.
- El inventario de casos de prueba de la iteración está actualizado en el repositorio.

### 8.3. Criterio de salida del sprint

- 100% de los escenarios E2E automatizados de las HUs seleccionadas se ejecutan verdes.
- No existen _issues_ etiquetados como `bug` + `blocker` abiertos.
- Los resultados de la última ejecución se adjuntan en la wiki o en el _release_ etiquetado.

## 9. Gestión de defectos

Todo defecto encontrado se reporta como _issue_ de GitHub con la siguiente información mínima:

- **Título:** `[BUG] <resumen>`.
- **Labels:** `bug`, severidad (`blocker` / `major` / `minor`), HU afectada (`hu01`, `hu02`, …).
- **Cuerpo:** pasos para reproducir, resultado esperado, resultado obtenido, entorno (dispositivo, versión de Android, versión de la app).
- **Evidencia:** screenshot o log cuando aplique.

Los defectos se priorizan en la reunión semanal del equipo y se asignan a un responsable. Los _blockers_ detienen el release.

## 10. Roles y responsabilidades

Todos los miembros del equipo son responsables de la calidad. De forma operativa:

- **Autor de la HU:** escribe y mantiene las pruebas unitarias y E2E automatizadas de su HU.
- **Revisor del PR:** verifica que las pruebas existan, cubran los criterios de aceptación y corran verdes antes de aprobar.
- **QA rotativo de la iteración:** un miembro del equipo designado por sprint coordina la ejecución manual exploratoria, el inventario de casos y la recolección de resultados en la wiki.

## 11. Herramientas y versiones

| Herramienta                               | Versión / referencia             | Uso                                                                                                                            |
| ----------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| JUnit                                     | 4.13.2                           | Framework de pruebas unitarias e instrumentadas                                                                                |
| kotlinx-coroutines-test                   | 1.8.1                            | Control de dispatchers y tiempo virtual en pruebas                                                                             |
| okhttp3 mockwebserver                     | 4.12.0                           | Servidor HTTP en memoria para pruebas del Service Adapter                                                                      |
| org.json:json                             | 20240303                         | Implementación real de `org.json` para tests JVM (las stubs fallan)                                                            |
| androidx.room:room-testing                | 2.6.1                            | Tests sobre entidades/DAOs (Sprint 2: cache local)                                                                             |
| Robolectric                               | 4.10.3                           | Provee `Context` Android a tests JVM de Room sin emulador                                                                      |
| androidx.test.core / runner               | 1.7.0                            | Runner para pruebas instrumentadas                                                                                             |
| androidx.test.ext:junit                   | 1.3.0                            | Runner para pruebas instrumentadas                                                                                             |
| androidx.test.espresso:espresso-core      | 3.7.0                            | Interacciones a nivel de sistema Android                                                                                       |
| androidx.compose.ui:ui-test-junit4        | BOM 2024.06.00                   | Interacciones sobre árbol semántico de Compose                                                                                 |
| androidx.compose.ui:ui-test-manifest      | BOM 2024.06.00                   | Soporte de test rules en debug                                                                                                 |
| Android Studio                            | Koala+                           | IDE de ejecución local                                                                                                         |
| Postman / curl                            | —                                | Validación manual de la API REST del curso                                                                                     |
| Google Accessibility Scanner              | Play Store                       | Auditoría de accesibilidad (modo _Record_) — Sprint 3                                                                          |
| Google TalkBack                           | Sistema Android                  | Lector de pantalla usado en conjunto con el scanner — Sprint 3                                                                 |
| Android Monkey (UI/Application Exerciser) | `adb shell monkey` (Android SDK) | Fuzzing aleatorio de eventos sobre emulador para detectar crashes/ANR — Sprint 3                                               |
| Firebase Test Lab — Robo                  | Google Cloud                     | Crawl dirigido por modelo sobre dispositivo físico Pixel 5 API 30 (acciones, pantallas, rendimiento, accesibilidad) — Sprint 3 |

## 12. Ejecución

### 12.1. Comandos locales

- **Todas las pruebas unitarias JVM:**

  ```bash
  ./gradlew test
  ```

- **Pruebas instrumentadas (requiere emulador o dispositivo conectado):**

  ```bash
  ./gradlew connectedDebugAndroidTest
  ```

- **Solo un módulo:**

  ```bash
  ./gradlew :feature-auth:test
  ./gradlew :app:connectedDebugAndroidTest
  ./gradlew :feature-home:connectedDebugAndroidTest   # tests Compose de pantallas (Sprint 2)
  ```

### 12.2. Reporte

Gradle deja los reportes HTML en rutas locales que **no se versionan** (la carpeta `build/` está en `.gitignore`):

- `feature-*/build/reports/tests/testDebugUnitTest/index.html` (unitarias por módulo)
- `app/build/reports/androidTests/connected/debug/index.html` (instrumentadas `:app`)
- `feature-home/build/reports/androidTests/connected/debug/index.html` (instrumentadas Compose `:feature-home`)

Por eso, al cierre de cada iteración se publica la **evidencia** dentro de la propia wiki — no como links a `build/`, sino como capturas de los reportes HTML cargadas en `wiki/images/` y embebidas en la página `Sprint-N`. La sección "Artefactos de prueba" del sprint debe incluir, como mínimo:

1. Tabla con el inventario completo de casos (id, HU, archivo, descripción, estado).
2. Capturas de cada reporte ejecutado (resumen por módulo + reporte de instrumentadas), con el conteo total visible.
3. Enlaces directos a los archivos `.kt` del repositorio que contienen los scripts de prueba (con `blob/main/...`).
4. Tabla de defectos abiertos / cerrados en el sprint.

Esto cumple la rúbrica "se reportan en el repositorio los resultados de la estrategia de pruebas" sin tener que versionar la carpeta `build/`.

## 13. Historial de cambios

| Fecha    | Iteración | Cambio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sprint 1 | 1         | Versión inicial del documento.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Sprint 1 | 1         | Cierre Sprint 1: cobertura ampliada a HU02, capa de Service Adapter (`HomeService`/`HttpHomeService`) probada con `MockWebServer`, `RemoteHomeRepository` aislado con fake del service, `AlbumMapper` con 11 casos límite, totalizando 61 tests automatizados (10 E2E + 51 JVM) en verde. Adición de `org.json:json` real como dependencia de tests para evitar fallos por stubs de Android.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Sprint 2 | 2         | Apertura Sprint 2: foco en HU03/HU04/HU07. Se añade soporte de Room (`androidx.room:room-testing` + Robolectric) para probar el cache local introducido por las mejoras de desempeño. Se incorpora `:feature-home:connectedDebugAndroidTest` como suite adicional de instrumentadas Compose (`ArtistsScreen` y `ArtistDetailScreen`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Sprint 2 | 2         | Cierre Sprint 2: cobertura completa para HU03 (artistas), HU04 (detalle artista) y HU07 (crear álbum como _Collector_) — 39 tests JVM nuevos + 4 E2E `:app` nuevos + 8 instrumentadas Compose en `:feature-home`. Total acumulado: **90 JVM + 22 instrumentadas (14 `:app` + 8 `:feature-home`)** verdes. Se ajusta §12.2 para versionar la evidencia como capturas embebidas en la wiki, no como links a `build/` (cierre del hallazgo del tutor en Sprint 1).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Sprint 3 | 3         | Apertura Sprint 3: foco en HU05/HU08/HU09. Se incorpora un tercer cache Room (`CollectorEntity` + `CollectorDao` + `RoomCollectorsLocalCache`) sin cambios estructurales — el patrón cache→Room→red queda generalizado a los tres catálogos. Se introduce `readStale()` como fallback offline en las tres implementaciones de `*LocalCache`, y los tres `Remote*Repository` aprenden a degradar al cache vencido cuando la red falla. `VinilosDatabase` sube a `version = 2` con `fallbackToDestructiveMigration()`. Para HU09 se documenta una variante de cache **per-album** (`Map<albumId, List<AlbumComment>>`) en `RemoteCommentsRepository` con `mergePreservingLocalAppends` — no usa Room por decisión consciente (los comentarios crecen, no se reemplazan).                                                                                                                                                                                                                          |
| Sprint 3 | 3         | Cierre Sprint 3: cobertura completa para HU05 (coleccionistas, _Visitor_), HU08 (asociar tracks, _Collector_) y HU09 (comentar un álbum, _Collector_) — **81 tests JVM nuevos** + **7 E2E `:app` nuevos** + **5 instrumentadas Compose `:feature-home` nuevas**. Total acumulado: **171 JVM + 34 instrumentadas (21 `:app` + 13 `:feature-home`) = 205 casos verdes**. Inventario en [Sprint-3](Sprint-3) con IDs TC113–TC203. Se cierra un hallazgo de Android Lint (Productivity: `Bitmap.scale`) que estaba abierto desde la introducción de HU07; el reporte de Lint en `inspection-results/index.html` queda en cero warnings al final del sprint. Se establece como práctica documentada que la única transición no ejercitada end-to-end (post de comentario → render en la lista) se valida íntegramente a nivel JVM en `AlbumDetailViewModelTest#onPostComment_onSuccess_clearsDraft_emitsEffect` por flakiness del emulador al combinar `SharingStarted.Eagerly` con timing de click. |
| Sprint 3 | 3         | Cierre Sprint 3 — accesibilidad: se incorpora la categoría "Pruebas de accesibilidad" en §3 y se agregan Google Accessibility Scanner + Google TalkBack a §11. Se ejecuta auditoría manual completa de la app (modo _Record_, 64 capturas), se consolidan 7 categorías únicas de hallazgos, se corrigen 5 en código (sin regresiones, 205/205 verde) y se documentan 2 como no remediables (OCR sobre assets + contraste de portadas del backend). Detalle, grabaciones y trazabilidad de fixes en la página [[Accesibilidad\|Accesibilidad]] de la wiki; resultados crudos del scanner versionados en [`accessibility-scanner-results.zip`](https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/download/v3.0.0-sprint3/accessibility-scanner-results.zip).                                                                                                                                                                                                                           |
| Sprint 3 | 3         | Cierre Sprint 3 — reconocimiento aleatorio: se incorpora la categoría "Pruebas de reconocimiento aleatorio" en §3 y se agregan Android Monkey + Firebase Test Lab Robo a §11. **Monkey:** 22 corridas sobre emulador, 2 crashes reales de la app detectados (concurrent change en Compose + back stack desincronizado) y resueltos en este sprint, 1 crash externo del IME documentado como no atribuible a la app; reporte consolidado en [[Monkey-Test\|Monkey-Test]]. **Firebase Test Lab (Robo, Pixel 5 API 30):** 1 corrida de 5 min 13 s, 103 acciones, 2 actividades, 29 pantallas, 0 crashes, app stable; reporte en [[Firebase-Test-Lab\|Firebase-Test-Lab]].                                                                                                                                                                                                                                                                                                                          |
