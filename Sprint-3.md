# Sprint 3

**Duración:** Semanas 7 y 8
**Historias de usuario:** HU05, HU08, HU09
**Acumulado al cierre:** 8 HU ✓ _(MVP completo)_

---

## Objetivo del sprint

Completar el MVP implementando el módulo de coleccionistas, la asociación de tracks a álbumes y la funcionalidad de comentarios. Incluye pruebas extendidas: reconocimiento aleatorio, exploración sistemática y revisión de accesibilidad.

---

## Historias de usuario

| Id   | Nombre                              | Puntos | Responsable    |
| ---- | ----------------------------------- | ------ | -------------- |
| HU05 | Consultar listado de coleccionistas | 2      | Sergio Ruíz    |
| HU08 | Asociar tracks con un álbum         | 3      | Sergio Ruíz    |
| HU09 | Comentar un álbum                   | 2      | Juan Gutiérrez |

---

## Diseño arquitectónico

### Diagrama de Paquetes

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/package_diagram.png)

#### Módulos

- `app` — entry point, DI manual, `NavHost`.
- `feature-auth` — selección de rol (andamiaje para HUs futuras).
- `feature-home` — HU01 (catálogo) y HU02 (detalle de álbum) con capas `ui`/`domain`/`data`.
- `core` — `navigation`, `ui`, `utils` (sesión + permisos).
- Microservicio HTTP externo, consumido desde `feature-home.data.remote` vía `GET /albums` y `GET /albums/{id}`.

#### Decisiones relevantes

- **Modularización por feature**: cada HU aísla su propio Gradle module.
- **MVVM + UDF**: ViewModel expone `StateFlow<UiState>` y `SharedFlow<UiEffect>`.
- **Clean Architecture por feature** (`ui → domain ← data`): la interfaz del repositorio vive en `domain`, la implementación en `data`.
- **Service Adapter** dentro de `data`: la capa se subdivide en
  - `data/repository` — `RemoteHomeRepository` (orquestación + mapeo DTO→dominio) y `AlbumMapper`.
  - `data/remote` — `HomeService` `«interface»` y `HttpHomeService` `«impl»`. Aísla el transporte y el parseo del repositorio; permite cambiar a Retrofit/Ktor sin tocar el repo y testear el repositorio con un fake del service.
- **DTO + Mapper** en `data`: aísla cambios de backend.
- **Red sin librerías externas**: `HttpURLConnection` + `org.json`, encapsulado en `HttpHomeService`.
- **DI manual** (`AppContainer`): sin Hilt/Koin; migrar es mecánico cuando crezca.
- **Sesión y permisos en `core:utils`**: `SessionRepository` in-memory (no persiste) + `PermissionsPolicy` consumido por la UI vía banderas — nunca hardcodear permisos.
- **Navegación desacoplada**: `core:navigation.AppRoute` con constantes; el grafo se arma en `app`.

### Diagrama de Componentes

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/component_diagram.png)

#### Componentes

- `MainActivity + NavHost` (Activity)
- `AuthScreen`, `HomeScreen` (HU01), `AlbumDetailScreen` (HU02) — Views Composable
- `AuthViewModel`, `HomeViewModel`, `AlbumDetailViewModel`
- `SessionRepository`, `HomeRepository` `«interface»`, `PermissionsPolicy`
- `RemoteHomeRepository` — implementación de `HomeRepository`; orquesta Flow + `AlbumMapper` (DTO→dominio)
- `HomeService` `«Service Adapter interface»` — contrato de transporte; implementado por `HttpHomeService` (`HttpURLConnection` + `org.json`)
- `Albums Microservice` (REST externo)

Las aristas llevan la operación que atraviesan (p. ej. `observeItems()`, `observeItem(id)`, `getAlbums()`, `HTTP GET /albums/{id}`).

#### Decisiones relevantes

- **Una `MainActivity` + `NavHost`, sin Fragments**: cada ruta es un Composable; HU02 añade la ruta `albums/{id}`.
- **View ↔ ViewModel por Flow**: `uiState` (StateFlow) + `effects` (SharedFlow), separados para evitar reenvíos tras recomposición.
- **Repository: interfaz en `domain`, implementación en `data`**: permite fakes para tests y migrar transporte sin tocar `ui`.
- **Service Adapter explícito y aislado** (`HomeService` / `HttpHomeService`): el repositorio NO conoce HTTP; delega `getAlbums()` / `getAlbum(id)` al adapter. Cambiar a Retrofit/Ktor solo toca `HttpHomeService`; el repositorio se testea con un fake del service.
- **`SessionRepository` como única fuente de verdad**: `AuthViewModel` y `HomeViewModel` hablan con el mismo componente (evita estado duplicado).
- **`PermissionsPolicy` desacoplada**: autorización separada del almacenamiento de sesión; prepara HU07–HU09.
- **`AppContainer` es composition root**: no participa en tiempo de ejecución, se omite del diagrama para no saturar.

#### Flujos

- **HU01 (catálogo)**: `HomeScreen` ← `HomeViewModel` → `HomeRepository.observeItems()` → `RemoteHomeRepository` → `HomeService.getAlbums()` → `HTTP GET /albums` → `AlbumMapper` produce `List<HomeItem>`.
- **HU02 (detalle)**: `AlbumDetailScreen` ← `AlbumDetailViewModel` → `HomeRepository.observeItem(id)` → `RemoteHomeRepository` → `HomeService.getAlbum(id)` → `HTTP GET /albums/{id}` → `AlbumMapper` produce `HomeItem?`.
- **Selección de rol**: `AuthScreen` → `AuthViewModel.onRoleSelectedAndContinue()` → `SessionRepository.saveRole()` → consulta `PermissionsPolicy` → emite `NavigateHome`.

### Diagramas de Clases

#### Feature Auth

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/class_diagram_feature_auth.png)

<u>Clases</u>

- **feature-auth** (verde): `AuthViewModel`, `AuthUiState`, `AuthUiEffect`, `SelectRoleUseCase`.
- **core:utils** (contexto): `SessionRepository` `«interface»`, `UserRole` `«enum»`.

<u>Decisiones relevantes</u>

- **Un use case por operación**: solo `SelectRoleUseCase`, depende de la interfaz (no de la impl), testeable con fake.
- **Estado vs. efecto**: `AuthUiState` lleva `selectedRole`, `isSubmitting`, `canContinue` (derivada); `AuthUiEffect` es `sealed interface` con `NavigateHome` para eventos one-shot.
- **`UserRole` compartido**: `AuthUiState` agrega directamente el enum del dominio — un solo vocabulario entre capas.
- **Contrato completo de `SessionRepository`**: se muestran sus 3 operaciones aunque auth solo use `saveRole()`, para dejar clara la responsabilidad compartida con `feature-home`.

#### Feature Home (HU01 + HU02)

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/class_diagram_feature_home.png)

<u>Clases</u>

- **ui** (naranja):
  - HU01: `HomeViewModel`, `HomeUiState`, `HomeUiEffect`, `HomeFilter`, `HomeTab`.
  - HU02: `AlbumDetailViewModel`, `AlbumDetailUiState`.
- **domain** (naranja):
  - `HomeRepository` `«interface»` con `observeItems()` y `observeItem(id)`.
  - `HomeItem` (raíz) y agregados `AlbumTrack`, `AlbumPerformer`, `AlbumComment` — necesarios para HU02.
  - `ObserveHomeItemsUseCase` (HU01) y `ObserveAlbumDetailUseCase` (HU02).
- **data** (naranja):
  - `RemoteHomeRepository` — implementación de `HomeRepository`. Orquesta el `Flow`, aplica `flowOn(Dispatchers.IO)` y delega red al `HomeService`.
  - `HomeService` `«Service Adapter» «interface»` — contrato de transporte (`getAlbums()`, `getAlbum(id)`).
  - `HttpHomeService` — implementación basada en `HttpURLConnection` + `org.json`; produce `AlbumDto`.
  - `AlbumDto` (con campos `tracks`, `performers`, `comments` que referencian sub-DTOs no dibujados como cajas separadas para mantener legibilidad).
- **core:utils** (contexto): `ObserveSessionUseCase`, `ClearSessionUseCase`, `UserSession`, `RolePermissions`.

<u>Decisiones relevantes</u>

- **Clean Architecture**: `RemoteHomeRepository ..|> HomeRepository`; `ui` solo habla con use cases. La interfaz vive en `domain`, las implementaciones en `data`.
- **Service Adapter aislado**: `RemoteHomeRepository` ya no conoce HTTP; delega en `HomeService`. `HttpHomeService` `..|>` `HomeService` y encapsula `HttpURLConnection` + parseo JSON.
- **DTO ↔ dominio separados**: `AlbumDto` (campos nullables, espejo del JSON) vs `HomeItem` y agregados (listos para UI). Cambios de backend solo afectan al mapper.
- **Agregaciones HU02**: `HomeItem ◇── AlbumTrack/AlbumPerformer/AlbumComment` (0..\*); `AlbumDetailUiState ◇── HomeItem` (0..1, nullable mientras carga).
- **Estado reconstruible**: `HomeUiState` guarda crudo + derivados (`filteredItems`, `featuredItem`, `permissions`) como `get()` — sin estado duplicado, seguro ante recomposición. `AlbumDetailUiState` mantiene solo `isLoading + album`.
- **Enums tipados**: `HomeFilter` y `HomeTab` llevan `label: String` para centralizar etiquetas de UI.
- **Sesión vía use cases**: `HomeViewModel` inyecta `ObserveSessionUseCase` / `ClearSessionUseCase`, no `SessionRepository`. La UI consume `permissions.canCreate/canEdit/canDelete`, preparado para HU07–HU09.
- **Agregaciones dibujadas solo con multiplicidad ≠ 1**: el resto queda implícito en los atributos.

---

## Buenas prácticas de desempeño y prevención de ANR

Las tres prácticas introducidas en el Sprint 2 — **hilos / co-rutinas**, **caching en memoria** y **almacenamiento local con Room** — se mantienen vigentes en el Sprint 3 y se extienden de forma uniforme a las HUs nuevas:

- **HU05 (listado de coleccionistas)** reaplica el mismo patrón cache→Room→red sobre `RemoteCollectorsRepository`, añadiendo `CollectorEntity` al esquema Room.
- **HU08 (asociar tracks a un álbum)** reusa el repositorio existente `RemoteHomeRepository`; su operación de escritura `addTrack` sigue el mismo aislamiento de IO que `createAlbum` (HU07).
- **HU09 (comentar un álbum)** aplica una variante de caching en memoria por álbum (con _merge_ que preserva comentarios recién posteados) y, conscientemente, **no usa Room** — explicado más abajo.

### 1. Hilos / co-rutinas (prevención de ANR)

Sin cambios de patrón respecto al Sprint 2: toda operación que toque red, disco o parseo se ejecuta fuera del main thread.

- **Repositorios** declaran sus `Flow` con `.flowOn(Dispatchers.IO)` y las operaciones `suspend` de escritura usan `withContext(Dispatchers.IO)`. El `CoroutineDispatcher` es inyectable para hacerlos testeables. Se aplica de forma uniforme a `RemoteHomeRepository`, `RemoteArtistsRepository`, **`RemoteCollectorsRepository`** (HU05) y **`RemoteCommentsRepository`** (HU09).
- **Services HTTP** (`HttpHomeService`, `HttpArtistsService`, **`HttpCollectorsService`**, **`HttpCommentsService`**) exponen funciones `suspend` y nunca abren conexiones desde el main thread. `HttpHomeService.addTrack` (HU08) y `HttpCommentsService.postComment` (HU09) siguen el mismo patrón POST + JSON + cierre en `finally` que `createAlbum`.
- **ViewModels** consumen los flujos con `viewModelScope` + `stateIn(SharingStarted.WhileSubscribed(5_000))`, lo que mantiene la suscripción mientras la UI está visible y la libera 5 s después de que se desuscribe — evita trabajo en background innecesario y cancela coroutines al limpiar el `ViewModel`. Esto aplica también a `CollectorsViewModel` (HU05) y al `AlbumDetailViewModel` extendido para HU09.
  - **Excepción justificada**: en `AlbumDetailViewModel` el flujo derivado `firstCollectorId` usa `SharingStarted.Eagerly`. Es necesario para que el `collector.id` esté resuelto cuando el usuario pulse _Post_ (el modelo de sesión no tiene identidad propia; se toma el primer registro de `/collectors`). No introduce trabajo en el main thread porque el upstream ya está en `Dispatchers.IO`.

### 2. Caching en memoria

Cada repositorio mantiene un `MutableStateFlow` con la última lista emitida. En cada nueva suscripción a `observeItems()` / `observeArtists()` / `observeCollectors()`:

1. Si el cache de memoria tiene contenido, se emite **sin tocar disco ni red** (renderizado instantáneo).
2. Aun así se dispara un refresco a red en background; si la respuesta cambió respecto al cache, se emite de nuevo.
3. Si el backend responde vacío (transport failure colapsado a `[]` por el Service), se conserva el cache previo en lugar de blanquearlo.

`RemoteCollectorsRepository` aplica este patrón al pie de la letra (HU05).

**Variante para HU09 (comentarios)**. Como los comentarios son una lista que **crece** por álbum (no un catálogo global refrescable), el cache se modela como `MutableStateFlow<Map<String, List<AlbumComment>>>` con `albumId` como clave. Además, `RemoteCommentsRepository.refresh()` aplica `mergePreservingLocalAppends` para conservar los comentarios recién posteados que el backend aún no devuelve en un GET (el POST devuelve el comentario creado, pero un GET inmediato puede no traerlo todavía por consistencia eventual del microservicio). Sin esto, el comentario "desaparecería" de la UI por unos segundos tras postearlo.

### 3. Almacenamiento local con Room

Persistencia entre ejecuciones para que la app abra con datos aunque no haya red.

- **Esquema**: tres entidades — `AlbumEntity`, `ArtistEntity` y **`CollectorEntity`** (nueva en HU05) — en `VinilosDatabase` (Room 2.6.1, KSP, `version = 2` con `fallbackToDestructiveMigration()` para absorber el bump de esquema sin migración manual, aceptable en debug/MVP). Cada fila lleva `cachedAtMillis` para aplicar TTL.
- **DAOs** `AlbumDao` / `ArtistDao` / **`CollectorDao`** exponen `getAll`, `insertAll(REPLACE)` y `replaceAll` (`@Transaction`).
- **Abstracción** `AlbumsLocalCache` / `ArtistsLocalCache` / **`CollectorsLocalCache`**: el repositorio depende de la interfaz, no de Room. Las implementaciones `Room*LocalCache` aplican un **TTL de 5 minutos** (configurable) y descartan filas vencidas; además exponen `readStale()` como fallback offline cuando la red falla y no hay cache en memoria. Se inyecta `Noop*LocalCache` por defecto en pruebas para no necesitar Robolectric en cada test.
- **DI manual**: `AppContainer(context)` recibe el `applicationContext` desde `MainActivity` y lo pasa a los `provide…Repository(context = …)`. La instancia de la base de datos se construye una sola vez vía `VinilosDatabase.get(context)` (singleton thread-safe con `@Volatile` + `synchronized`).

**Decisión consciente para HU09 (no persistir comentarios)**. Los comentarios son una colección que **crece** por álbum, no un catálogo refrescable como albums/artists/collectors. Persistirlos en Room sin sincronización robusta multi-dispositivo generaría inconsistencias (un comentario creado en un dispositivo viviría en su Room indefinidamente, sin reflejar borrados o cambios remotos). El cache en memoria + el _merge_ de la sección anterior cubren el problema real — "no perder el comentario que acabo de postear" — que es lo que el patrón Sprint 2 estaba mitigando para los catálogos.

### Flujo combinado (memoria → Room → red)

```
observeItems() / observeArtists() / observeCollectors()
  ├─ memory cache  → emite si hay (sin I/O)
  ├─ Room          → emite si no hay en memoria y el snapshot está fresco (TTL ≤ 5 min)
  ├─ HTTP          → emite si la red trae datos distintos a lo emitido; persiste en Room
  └─ readStale()   → fallback offline: si la red falla y no se emitió nada, emite el snapshot vencido
```

Resultado para el usuario: **la pantalla nunca se queda en blanco esperando la red** si ya consultó antes el catálogo, los artistas o los coleccionistas, y los datos siguen actualizándose en background sin bloquear la UI.

### Cobertura de pruebas para estas mejoras

Suite ejecutada con `:feature-home:testDebugUnitTest` filtrada a las capas que materializan estas prácticas — **61 tests verdes**:

| Test                                   | Tipo              | Casos | Qué valida                                                                                  |
| -------------------------------------- | ----------------- | :---: | ------------------------------------------------------------------------------------------- |
| `RoomAlbumsLocalCacheTest`             | JVM (Robolectric) |   7   | Read/write, replace atómico, TTL, `readStale` offline, filas sin id.                        |
| `RoomArtistsLocalCacheTest`            | JVM (Robolectric) |   6   | Idem para artistas.                                                                         |
| `RoomCollectorsLocalCacheTest`         | JVM (Robolectric) |   6   | Idem para coleccionistas — **nuevo en este sprint** (HU05).                                 |
| `RemoteHomeRepositoryTest` (extendido) | JVM               |  10   | Memoria emite primero; red sobreescribe Room; sin emisión duplicada; `addTrack` aislado IO. |
| `RemoteArtistsRepositoryTest`          | JVM               |   8   | Idem para artistas (incluye casos de stale offline).                                        |
| `RemoteCollectorsRepositoryTest`       | JVM               |   8   | Idem para coleccionistas — **nuevo en este sprint** (HU05).                                 |
| `RemoteCommentsRepositoryTest`         | JVM               |   8   | Cache per-album + `mergePreservingLocalAppends` — **nuevo en este sprint** (HU09).          |
| `CommentMapperTest`                    | JVM               |   8   | Mapeo DTO → dominio, descarte de comentarios sin descripción, clamp de rating (HU09).       |

> Total acumulado en esta sección: **61 tests** (vs. 23 al cierre del Sprint 2).

---

## Micro-optimizaciones (Android Lint)

Se ejecutó **Android Lint** desde Android Studio (_Analyze → Inspect Code_, perfil filtrado a Android Lint) sobre el código de producción. Reporte HTML versionado en [`inspection-results/index.html`](../blob/main/inspection-results/index.html).

Se seleccionaron las opciones pertenecientes a Android Lint: `Android Lint:*`. Así se ve la configuración del `Inspection profile` en Android Studio:

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/android_lint_code_style_config.png)

**Resumen previo:** 1 warning del grupo `Android Lint: Productivity`. El grupo `Performance` se mantuvo **en cero** desde el cierre del Sprint 2: ni HU05, ni HU08, ni HU09 introdujeron nuevas warnings de desempeño (Synthetic Accessor, Unconditional Logging Calls, Unused resources).

| Inspección                 | Cant. | Archivos afectados                                               |
| -------------------------- | :---: | ---------------------------------------------------------------- |
| Use KTX extension function |   1   | `CreateAlbumViewModel.kt` (línea 131, sugerencia `Bitmap.scale`) |

### Solución aplicada

| Inspección                 | Solución                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Use KTX extension function | El procesamiento de la cover en `CreateAlbumViewModel.processCoverImage()` (HU07) usaba `Bitmap.createScaledBitmap(square, maxSize, maxSize, true)`. Se reemplazó por la extensión KTX `square.scale(maxSize, maxSize)` de `androidx.core.graphics` (ya disponible vía `androidx.core:core-ktx` 1.13.1 declarada en `feature-home/build.gradle.kts`). El comportamiento es idéntico — la extensión envuelve la misma llamada nativa con `filter = true` como default — pero es la forma idiomática en Kotlin y elimina la única warning de Productivity reportada por Lint en este sprint. |

### Resultado

Re-ejecutando Android Lint sobre la rama con el fix aplicado, el reporte queda **sin hallazgos**.

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-post-refactor-inspection-result.png)

| Métrica                               | Antes | Después |
| ------------------------------------- | ----: | ------: |
| Android Lint: Productivity — warnings |     1 |   **0** |
| Android Lint: Performance — warnings  |     0 |       0 |

### Verificación de no-regresión

- **JVM (todos los módulos, debug variant)**: `./gradlew test` — **171/171 verdes**, 0 fallos, 0 errores.
- **E2E Espresso `:app`**: `./gradlew :app:connectedDebugAndroidTest` — **21/21 verdes** en `Pixel_10_Pro(AVD) - 17`.
- **Instrumentadas Compose `:feature-home`**: `./gradlew :feature-home:connectedDebugAndroidTest` — **13/13 verdes**.
- **Total automatizado:** **205 casos verdes** (171 JVM + 21 E2E + 13 Compose UI).

---

## Estrategia de pruebas

- [[Estrategia de Pruebas|Estrategia-de-Pruebas]]

---

## Artefactos de prueba

### Inventario de pruebas

El inventario incluye los **tests nuevos del Sprint 3** (HU05, HU08, HU09) más las extensiones a suites existentes que cubren las mejoras de _offline fallback_ y `readStale()` en el Room cache. Los tests heredados de Sprint 1 (TC01–TC61) y Sprint 2 (TC62–TC112) siguen ejecutándose como regresión y se documentan en las páginas [Sprint-1](Sprint-1) y [Sprint-2](Sprint-2).

**Resumen al cierre del Sprint 3:**

- **JVM unitarias (todos los módulos):** 171/171 verdes — 90 carry-over del Sprint 2 + **81 nuevos** del Sprint 3.
- **E2E instrumentadas `:app/src/androidTest`:** 21/21 verdes — 14 carry-over del Sprint 2 + **7 nuevos** del Sprint 3.
- **Instrumentadas Compose `:feature-home/src/androidTest`:** 13/13 verdes — 8 carry-over del Sprint 2 + **5 nuevos** del Sprint 3.
- **Total automatizado:** **205 casos verdes** (171 JVM + 34 instrumentadas).

Ejecutado sobre `Pixel_10_Pro(AVD) - 17`, API 34 (Android 14).

#### Pruebas E2E instrumentadas — `:app/src/androidTest` (Sprint 3)

| Id    | Historia        | Test                                                                                 | Descripción                                                                                                                             | Estado  |
| ----- | --------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| TC113 | HU05            | `CollectorsEspressoTest#visitor_canOpenCollectorsTab_andSeeCollectorsScreenHeader`   | Como _Visitor_, abrir la pestaña _Collectors_ desde el bottom-nav y ver el header de la pantalla.                                       | ✅ Pasa |
| TC114 | HU05            | `CollectorsEspressoTest#collector_canOpenCollectorsTab_andSeeCollectorsScreenHeader` | Idem para el rol _Collector_ (la pestaña existe para ambos roles; no hay diferenciación de permisos en HU05).                           | ✅ Pasa |
| TC115 | HU08 (permisos) | `AddTrackEspressoTest#visitor_doesNotSeeAddTrackFab_onAlbumDetail`                   | Como _Visitor_, el FAB `+ Add Track` no se renderiza en el detalle del álbum.                                                           | ✅ Pasa |
| TC116 | HU08            | `AddTrackEspressoTest#collector_seesAddTrackFab_andCanOpenDialog`                    | Como _Collector_, el FAB aparece y al pulsarlo abre el `BottomSheetDialog` con los campos nombre y duración.                            | ✅ Pasa |
| TC117 | HU08            | `AddTrackEspressoTest#collector_canDismissAddTrackDialog`                            | Cerrar el dialog vía gesto/back regresa al detalle del álbum sin enviar la petición.                                                    | ✅ Pasa |
| TC118 | HU09 (permisos) | `PostCommentEspressoTest#visitor_doesNotSeeCommentComposer_onAlbumDetail`            | Como _Visitor_, el input de comentario y el botón _Post_ no se renderizan.                                                              | ✅ Pasa |
| TC119 | HU09            | `PostCommentEspressoTest#collector_seesCommentComposer_andCommentsSection`           | Como _Collector_, la sección _Comments_ aparece con el composer (input + rating + botón _Post_) y la etiqueta `ADD A COLLECTOR'S NOTE`. | ✅ Pasa |

> Los flujos data-dependent (apertura de un álbum del catálogo) se guardan con `Assume.assumeTrue(...)` igual que en el Sprint 2; si Railway no devuelve álbumes el test queda **ignorado** (no falla).

#### Pruebas instrumentadas Compose — `:feature-home/src/androidTest` (Sprint 3)

Pantalla `AlbumDetailScreen` ejercitada con repositorios fake (independiente del backend), enfocada en el composer de comentarios introducido por HU09.

| Id    | Historia | Test                                                                               | Descripción                                                                                                                 | Estado  |
| ----- | -------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------- |
| TC120 | HU09     | `AlbumDetailCommentsScreenTest#visitor_seesExistingComments_butNotComposer`        | _Visitor_ ve los comentarios precargados pero el input y el botón _Post_ no están en el árbol semántico.                    | ✅ Pasa |
| TC121 | HU09     | `AlbumDetailCommentsScreenTest#collector_seesComposer_evenWithNoComments`          | _Collector_ ve el composer y el placeholder "No comments yet. Be the first to share your take." cuando la lista está vacía. | ✅ Pasa |
| TC122 | HU09     | `AlbumDetailCommentsScreenTest#postButton_isDisabled_whenDraftIsBlank`             | El botón _Post_ está deshabilitado mientras el draft del comentario esté vacío.                                             | ✅ Pasa |
| TC123 | HU09     | `AlbumDetailCommentsScreenTest#postButton_enables_afterTypingDraft`                | Tras escribir en el input, el botón _Post_ queda habilitado.                                                                | ✅ Pasa |
| TC124 | HU09     | `AlbumDetailCommentsScreenTest#existingComment_isRenderedAsCommentRow_withTestTag` | Un comentario precargado se renderiza como `CommentRow` con `commentRowTag(id)` estable.                                    | ✅ Pasa |

#### Pruebas unitarias JVM — UI / ViewModels (Sprint 3)

Extensiones a `AlbumDetailViewModelTest` para HU08 (diálogo de _Add Track_) y HU09 (composer de comentarios). Los 5 tests previos (HU02 + permisos HU07) siguen verdes.

| Id    | Historia | Test                                                                                       | Estado  |
| ----- | -------- | ------------------------------------------------------------------------------------------ | ------- |
| TC125 | HU08     | `AlbumDetailViewModelTest#onAddTrackClick_opensDialog`                                     | ✅ Pasa |
| TC126 | HU08     | `AlbumDetailViewModelTest#onDismissAddTrack_closesDialog`                                  | ✅ Pasa |
| TC127 | HU08     | `AlbumDetailViewModelTest#onTrackNameChange_updatesState`                                  | ✅ Pasa |
| TC128 | HU08     | `AlbumDetailViewModelTest#onConfirmAddTrack_withBlankName_setsError`                       | ✅ Pasa |
| TC129 | HU08     | `AlbumDetailViewModelTest#onConfirmAddTrack_onSuccess_closesDialogAndEmitsEffect`          | ✅ Pasa |
| TC130 | HU08     | `AlbumDetailViewModelTest#onConfirmAddTrack_onFailure_showsError`                          | ✅ Pasa |
| TC131 | HU09     | `AlbumDetailViewModelTest#commentsFromRepository_areExposedInState`                        | ✅ Pasa |
| TC132 | HU09     | `AlbumDetailViewModelTest#onCommentDraftChange_updatesDraft_andClearsError`                | ✅ Pasa |
| TC133 | HU09     | `AlbumDetailViewModelTest#onCommentRatingChange_clampsToZeroFiveRange`                     | ✅ Pasa |
| TC134 | HU09     | `AlbumDetailViewModelTest#onPostComment_withEmptyDraft_setsError_andDoesNotCallRepository` | ✅ Pasa |
| TC135 | HU09     | `AlbumDetailViewModelTest#onPostComment_withNoCollectors_setsError`                        | ✅ Pasa |
| TC136 | HU09     | `AlbumDetailViewModelTest#onPostComment_onSuccess_clearsDraft_emitsEffect`                 | ✅ Pasa |
| TC137 | HU09     | `AlbumDetailViewModelTest#onPostComment_onNetworkFailure_setsError_keepsDraft`             | ✅ Pasa |

> No se necesitó un VM dedicado para HU05 — la lista de coleccionistas se sirve a través del `CollectorsViewModel` ya cubierto por su test instrumentado (TC113/TC114) y por los tests de repositorio (TC174–TC181).

#### Pruebas unitarias JVM — domain / use cases (Sprint 3)

`PostCommentUseCase` valida descripción, rango de rating y disponibilidad del coleccionista antes de delegar al repositorio.

| Id    | Historia | Test                                                                          | Estado  |
| ----- | -------- | ----------------------------------------------------------------------------- | ------- |
| TC138 | HU09     | `PostCommentUseCaseTest#invoke_returnsEmptyDescription_whenBlank`             | ✅ Pasa |
| TC139 | HU09     | `PostCommentUseCaseTest#invoke_returnsInvalidRating_whenBelowZero`            | ✅ Pasa |
| TC140 | HU09     | `PostCommentUseCaseTest#invoke_returnsInvalidRating_whenAboveFive`            | ✅ Pasa |
| TC141 | HU09     | `PostCommentUseCaseTest#invoke_returnsNoCollector_whenCollectorIdIsNull`      | ✅ Pasa |
| TC142 | HU09     | `PostCommentUseCaseTest#invoke_returnsNetworkError_whenRepositoryReturnsNull` | ✅ Pasa |
| TC143 | HU09     | `PostCommentUseCaseTest#invoke_returnsSuccess_andTrimsDescription`            | ✅ Pasa |
| TC144 | HU09     | `PostCommentUseCaseTest#invoke_acceptsRatingZero`                             | ✅ Pasa |
| TC145 | HU09     | `PostCommentUseCaseTest#invoke_acceptsRatingFive`                             | ✅ Pasa |

#### Pruebas unitarias JVM — mappers (Sprint 3)

`CommentMapper` (DTO → dominio): descarta comentarios con descripción nula/blanca y normaliza el rating a `0..5`.

| Id    | Historia | Test                                                                  | Estado  |
| ----- | -------- | --------------------------------------------------------------------- | ------- |
| TC146 | HU09     | `CommentMapperTest#toAlbumComment_mapsAllFields_whenAllProvided`      | ✅ Pasa |
| TC147 | HU09     | `CommentMapperTest#toAlbumComment_returnsNull_whenDescriptionIsNull`  | ✅ Pasa |
| TC148 | HU09     | `CommentMapperTest#toAlbumComment_returnsNull_whenDescriptionIsBlank` | ✅ Pasa |
| TC149 | HU09     | `CommentMapperTest#toAlbumComment_defaultsId_whenMissing`             | ✅ Pasa |
| TC150 | HU09     | `CommentMapperTest#toAlbumComment_clampsRatingBelowZero_toZero`       | ✅ Pasa |
| TC151 | HU09     | `CommentMapperTest#toAlbumComment_clampsRatingAboveFive_toFive`       | ✅ Pasa |
| TC152 | HU09     | `CommentMapperTest#toAlbumComment_defaultsRatingToZero_whenNull`      | ✅ Pasa |
| TC153 | HU09     | `CommentMapperTest#toAlbumComments_filtersOutBlanks`                  | ✅ Pasa |

#### Pruebas unitarias JVM — Service Adapter HTTP (Sprint 3)

Los `Http*Service` se ejercitan contra `MockWebServer`: el repositorio nunca habla HTTP directamente.

`HttpCollectorsService` sobre `GET /collectors`:

| Id    | Historia | Test                                                                                       | Estado  |
| ----- | -------- | ------------------------------------------------------------------------------------------ | ------- |
| TC154 | HU05     | `HttpCollectorsServiceTest#getCollectors_returnsParsedDtos_onSuccess`                      | ✅ Pasa |
| TC155 | HU05     | `HttpCollectorsServiceTest#getCollectors_parsesAlbumCount_fromCollectorAlbumsArray`        | ✅ Pasa |
| TC156 | HU05     | `HttpCollectorsServiceTest#getCollectors_returnsZeroAlbumCount_whenCollectorAlbumsMissing` | ✅ Pasa |
| TC157 | HU05     | `HttpCollectorsServiceTest#getCollectors_returnsEmpty_on500`                               | ✅ Pasa |
| TC158 | HU05     | `HttpCollectorsServiceTest#getCollectors_returnsEmpty_on404`                               | ✅ Pasa |
| TC159 | HU05     | `HttpCollectorsServiceTest#getCollectors_returnsEmpty_onMalformedJson`                     | ✅ Pasa |
| TC160 | HU05     | `HttpCollectorsServiceTest#getCollectors_returnsEmpty_onEmptyArray`                        | ✅ Pasa |
| TC161 | HU05     | `HttpCollectorsServiceTest#getCollectors_skipsNonObjectArrayEntries`                       | ✅ Pasa |

Extensión de `HttpHomeService` para `POST /albums/{id}/tracks`:

| Id    | Historia | Test                                              | Estado  |
| ----- | -------- | ------------------------------------------------- | ------- |
| TC162 | HU08     | `HttpHomeServiceTest#addTrack_returnsTrue_on201`  | ✅ Pasa |
| TC163 | HU08     | `HttpHomeServiceTest#addTrack_returnsTrue_on200`  | ✅ Pasa |
| TC164 | HU08     | `HttpHomeServiceTest#addTrack_returnsFalse_on400` | ✅ Pasa |
| TC165 | HU08     | `HttpHomeServiceTest#addTrack_returnsFalse_on500` | ✅ Pasa |

`HttpCommentsService` sobre `GET /albums/{id}/comments` y `POST /albums/{id}/comments`:

| Id    | Historia | Test                                                                      | Estado  |
| ----- | -------- | ------------------------------------------------------------------------- | ------- |
| TC166 | HU09     | `HttpCommentsServiceTest#getComments_returnsParsedDtos_onSuccess`         | ✅ Pasa |
| TC167 | HU09     | `HttpCommentsServiceTest#getComments_returnsEmpty_onEmptyArray`           | ✅ Pasa |
| TC168 | HU09     | `HttpCommentsServiceTest#getComments_returnsEmpty_on404`                  | ✅ Pasa |
| TC169 | HU09     | `HttpCommentsServiceTest#getComments_returnsEmpty_onMalformedJson`        | ✅ Pasa |
| TC170 | HU09     | `HttpCommentsServiceTest#getComments_skipsNonObjectEntries`               | ✅ Pasa |
| TC171 | HU09     | `HttpCommentsServiceTest#postComment_sendsExpectedBody_andParsesResponse` | ✅ Pasa |
| TC172 | HU09     | `HttpCommentsServiceTest#postComment_returnsNull_on500`                   | ✅ Pasa |
| TC173 | HU09     | `HttpCommentsServiceTest#postComment_returnsNull_on404_albumNotFound`     | ✅ Pasa |

#### Pruebas unitarias JVM — Repository (Sprint 3)

`RemoteCollectorsRepository` con fake `CollectorsService` y fake `CollectorsLocalCache`:

| Id    | Historia           | Test                                                                                                 | Estado  |
| ----- | ------------------ | ---------------------------------------------------------------------------------------------------- | ------- |
| TC174 | HU05               | `RemoteCollectorsRepositoryTest#observeCollectors_mapsServiceDtosToCollectors`                       | ✅ Pasa |
| TC175 | HU05               | `RemoteCollectorsRepositoryTest#observeCollectors_returnsEmpty_whenServiceReturnsEmpty`              | ✅ Pasa |
| TC176 | HU05 (cache)       | `RemoteCollectorsRepositoryTest#observeCollectors_emitsCachedCollectors_beforeNetwork`               | ✅ Pasa |
| TC177 | HU05 (cache)       | `RemoteCollectorsRepositoryTest#observeCollectors_persistsNetworkResponse_intoLocalCache`            | ✅ Pasa |
| TC178 | HU05 (cache)       | `RemoteCollectorsRepositoryTest#observeCollectors_doesNotEmitDuplicate_whenNetworkMatchesLocalCache` | ✅ Pasa |
| TC179 | HU05 (offline)     | `RemoteCollectorsRepositoryTest#observeCollectors_fallsBackToStaleCache_whenNetworkFails`            | ✅ Pasa |
| TC180 | HU05 (offline)     | `RemoteCollectorsRepositoryTest#observeCollectors_emitsEmpty_whenNetworkFailsAndCacheIsEmpty`        | ✅ Pasa |
| TC181 | HU05 (resiliencia) | `RemoteCollectorsRepositoryTest#observeCollectors_keepsCache_whenServiceSilentlyReturnsEmpty`        | ✅ Pasa |

`RemoteCommentsRepository` (cache per-album + merge que preserva appends locales):

| Id    | Historia | Test                                                                                                  | Estado  |
| ----- | -------- | ----------------------------------------------------------------------------------------------------- | ------- |
| TC182 | HU09     | `RemoteCommentsRepositoryTest#observeComments_emitsParsedDomainModels_fromNetwork`                    | ✅ Pasa |
| TC183 | HU09     | `RemoteCommentsRepositoryTest#observeComments_skipsCommentsWithBlankDescription`                      | ✅ Pasa |
| TC184 | HU09     | `RemoteCommentsRepositoryTest#observeComments_emitsEmpty_whenServiceFails`                            | ✅ Pasa |
| TC185 | HU09     | `RemoteCommentsRepositoryTest#postComment_appendsCreatedCommentToCache_andEmitsToObservers`           | ✅ Pasa |
| TC186 | HU09     | `RemoteCommentsRepositoryTest#postComment_preservesLocalAppend_whenSubsequentRefreshDoesNotIncludeIt` | ✅ Pasa |
| TC187 | HU09     | `RemoteCommentsRepositoryTest#postComment_returnsNull_whenServiceReturnsNull`                         | ✅ Pasa |
| TC188 | HU09     | `RemoteCommentsRepositoryTest#postComment_returnsNull_whenServiceThrows`                              | ✅ Pasa |
| TC189 | HU09     | `RemoteCommentsRepositoryTest#postComment_forwardsAllArgumentsToService`                              | ✅ Pasa |

Extensiones a `RemoteHomeRepository` y `RemoteArtistsRepository` (offline fallback uniforme con HU05):

| Id    | Historia           | Test                                                                                    | Estado  |
| ----- | ------------------ | --------------------------------------------------------------------------------------- | ------- |
| TC190 | HU01 (offline)     | `RemoteHomeRepositoryTest#observeItems_fallsBackToStaleCache_whenNetworkFails`          | ✅ Pasa |
| TC191 | HU01 (offline)     | `RemoteHomeRepositoryTest#observeItems_emitsEmpty_whenNetworkFailsAndCacheIsEmpty`      | ✅ Pasa |
| TC192 | HU01 (resiliencia) | `RemoteHomeRepositoryTest#observeItems_keepsCache_whenServiceSilentlyReturnsEmpty`      | ✅ Pasa |
| TC193 | HU03 (offline)     | `RemoteArtistsRepositoryTest#observeArtists_fallsBackToStaleCache_whenNetworkFails`     | ✅ Pasa |
| TC194 | HU03 (offline)     | `RemoteArtistsRepositoryTest#observeArtists_emitsEmpty_whenNetworkFailsAndCacheIsEmpty` | ✅ Pasa |
| TC195 | HU03 (resiliencia) | `RemoteArtistsRepositoryTest#observeArtists_keepsCache_whenServiceSilentlyReturnsEmpty` | ✅ Pasa |

#### Pruebas unitarias JVM — Cache local con Room (Sprint 3, Robolectric)

Extensiones a los caches existentes (`readStale()` para fallback offline) + nuevo cache para coleccionistas:

| Id    | Historia       | Test                                                                              | Estado  |
| ----- | -------------- | --------------------------------------------------------------------------------- | ------- |
| TC196 | HU01 (offline) | `RoomAlbumsLocalCacheTest#readStale_returnsExpiredEntries_forOfflineFallback`     | ✅ Pasa |
| TC197 | HU03 (offline) | `RoomArtistsLocalCacheTest#readStale_returnsExpiredEntries_forOfflineFallback`    | ✅ Pasa |
| TC198 | HU05 (cache)   | `RoomCollectorsLocalCacheTest#read_returnsNull_whenEmpty`                         | ✅ Pasa |
| TC199 | HU05 (cache)   | `RoomCollectorsLocalCacheTest#write_thenRead_returnsPersistedCollectors`          | ✅ Pasa |
| TC200 | HU05 (cache)   | `RoomCollectorsLocalCacheTest#read_returnsNull_whenEntriesAreExpired`             | ✅ Pasa |
| TC201 | HU05 (offline) | `RoomCollectorsLocalCacheTest#readStale_returnsExpiredEntries_forOfflineFallback` | ✅ Pasa |
| TC202 | HU05 (cache)   | `RoomCollectorsLocalCacheTest#write_replacesPreviousEntries`                      | ✅ Pasa |
| TC203 | HU05 (cache)   | `RoomCollectorsLocalCacheTest#write_skipsCollectorsWithoutId`                     | ✅ Pasa |

**Estados posibles:**

- ✅ **Pasa**: implementado y en verde en la última ejecución.
- ❌ **Falla**: implementado pero con resultado fallido — debe haber un _issue_ asociado.
- ⏳ **Planeado**: definido en el inventario, pendiente de implementación.
- ⏸️ **Bloqueado**: no se puede ejecutar por una dependencia externa (backend caído, HU predecesora incompleta, etc.).

### Script / Casos de prueba en Espresso

Los scripts de prueba automatizados están versionados en el repositorio:

**E2E instrumentadas en `:app`** (`:app/src/androidTest`):

- [`CollectorsEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/CollectorsEspressoTest.kt) — TC113–TC114 (HU05).
- [`AddTrackEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/AddTrackEspressoTest.kt) — TC115–TC117 (HU08).
- [`PostCommentEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/PostCommentEspressoTest.kt) — TC118–TC119 (HU09).

**Instrumentadas Compose en `:feature-home`** (`:feature-home/src/androidTest`):

- [`AlbumDetailCommentsScreenTest.kt`](../blob/main/feature-home/src/androidTest/java/com/misw4203/vinilos/feature/home/ui/AlbumDetailCommentsScreenTest.kt) — TC120–TC124 (HU09).

**Unitarias JVM (Sprint 3):**

- [`AlbumDetailViewModelTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/ui/AlbumDetailViewModelTest.kt) — TC125–TC137 (HU08 + HU09).
- [`PostCommentUseCaseTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/domain/usecase/PostCommentUseCaseTest.kt) — TC138–TC145 (HU09).
- [`CommentMapperTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/mapper/CommentMapperTest.kt) — TC146–TC153 (HU09).
- [`HttpCollectorsServiceTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/remote/HttpCollectorsServiceTest.kt) — TC154–TC161 (HU05).
- [`HttpHomeServiceTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/remote/HttpHomeServiceTest.kt) — TC162–TC165 (HU08, casos nuevos; los TC04–TC14 del Sprint 1 siguen verdes).
- [`HttpCommentsServiceTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/remote/HttpCommentsServiceTest.kt) — TC166–TC173 (HU09).
- [`RemoteCollectorsRepositoryTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/repository/RemoteCollectorsRepositoryTest.kt) — TC174–TC181 (HU05).
- [`RemoteCommentsRepositoryTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/repository/RemoteCommentsRepositoryTest.kt) — TC182–TC189 (HU09).
- [`RemoteHomeRepositoryTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/repository/RemoteHomeRepositoryTest.kt) — TC190–TC192 (casos nuevos del Sprint 3; los previos siguen verdes).
- [`RemoteArtistsRepositoryTest.kt`](../blob/main/feature-home/src/test/java/com/misw4203/vinilos/feature/home/data/repository/RemoteArtistsRepositoryTest.kt) — TC193–TC195 (casos nuevos del Sprint 3).
- [`RoomAlbumsLocalCacheTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/cache/RoomAlbumsLocalCacheTest.kt) — TC196 (caso `readStale` nuevo; TC99–TC104 del Sprint 2 siguen verdes).
- [`RoomArtistsLocalCacheTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/cache/RoomArtistsLocalCacheTest.kt) — TC197 (caso `readStale` nuevo).
- [`RoomCollectorsLocalCacheTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/cache/RoomCollectorsLocalCacheTest.kt) — TC198–TC203 (HU05).

**Ejecución local:**

```bash
# Pruebas unitarias (JVM) — todos los módulos
./gradlew test

# Pruebas E2E instrumentadas en :app (requiere emulador o dispositivo conectado)
./gradlew :app:connectedDebugAndroidTest

# Pruebas instrumentadas Compose en :feature-home
./gradlew :feature-home:connectedDebugAndroidTest
```

> En entornos donde `JAVA_HOME` apunta a JDK 24 (incompatible con Kotlin 1.9.24), apuntar al JBR 21 de Android Studio antes de invocar Gradle: `$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"` (PowerShell) o `export JAVA_HOME="$HOME/Library/Application Support/Google/AndroidStudio*/jbr"` (macOS).

### Reportes de ejecución (evidencia)

Siguiendo el cierre del Sprint 2 (la evidencia vive como **capturas embebidas en la wiki**, no como links a `build/` que no se versiona):

| Reporte                                                                            | Captura                                                                                                                                       |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Unitarias JVM — `:feature-home` (`build/reports/tests/testDebugUnitTest/`)         | ![Reporte JVM feature-home](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-jvm-feature-home.png)                     |
| Unitarias JVM — `:feature-auth` (`build/reports/tests/testDebugUnitTest/`)         | ![Reporte JVM feature-auth](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-jvm-feature-auth.png)                     |
| Unitarias JVM — `:core:utils` (`build/reports/tests/test/`)                        | ![Reporte JVM core utils](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-jvm-core-utils.png)                         |
| Unitarias JVM — `:app` (`build/reports/tests/testDebugUnitTest/`)                  | ![Reporte JVM app](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-jvm-app.png)                                       |
| E2E instrumentadas — `:app` (`build/reports/androidTests/connected/debug/`)        | ![Reporte E2E app](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-instrumented-app.png)                              |
| Instrumentadas Compose — `:feature-home` (`build/reports/androidTests/connected/`) | ![Reporte instrumentadas feature-home](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint3-instrumented-feature-home.png) |

### Pruebas de reconocimiento aleatorio (Monkey)

_Resultados de la ejecución de Android Monkey: número de eventos, crashes encontrados, logs._

### Pruebas de exploración sistemática

_Resultados de exploración manual o con herramienta (ej. Firebase Test Lab): flujos cubiertos, hallazgos._

### Revisión de accesibilidad

Se ejecutó un recorrido completo de la app con **Google Accessibility Scanner** (modo _Record_) y **TalkBack** activo, cubriendo los flujos de _Visitor_ y _Collector_ (auth → albums → filtros → detalle → artists → search → collectors → search → add track → comment → create album). Sobre las 64 capturas generadas se consolidaron **7 categorías únicas** de hallazgos (descripción duplicada de la lupa, _Edit_/_Delete_ idénticos por tarjeta, touch target de 28dp en el rating selector, contraste de chips en _Create Album_, items sin label en bottom nav / chips / FAB, OCR sobre texto pintado en portadas, contraste de portadas oscuras).

De esos, **5 categorías quedaron corregidas en código** (sin regresiones — 205/205 verde) y **2 quedan documentadas como no remediables** (texto detectado por OCR dentro de los assets de portada y contraste de imágenes que entrega el backend).

El detalle completo del análisis, los fixes aplicados, las grabaciones antes/después y los hallazgos no remediables vive en la página dedicada:

- [[Accesibilidad|Accesibilidad]]

### Reporte de defectos

Sin defectos abiertos al cierre del Sprint 3.

| Id  | Descripción                                   | HU  | Severidad | Estado | Issue |
| --- | --------------------------------------------- | --- | --------- | ------ | ----- |
| —   | Sin defectos abiertos al cierre del Sprint 3. | —   | —         | —      | —     |

---

## Pefilamiento y Análisis de Desempeño

- [[Perfilamiento|Perfilamiento]]

---

## APK

- **Descarga directa:** [vinilos-sprint3-avance-debug.apk](https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/download/3.0.0-sprint3-avance/vinilos-sprint3-avance-debug.apk)
- **Página del release:** <https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/tag/3.0.0-sprint3-avance>
- **versionName:** `3.0.0-sprint3-avance`
- **Backend esperado:** `https://back-vynils-production.up.railway.app/` (Railway, HTTPS). El APK funciona out-of-the-box; no requiere levantar nada local.

> APK firmado con la _debug keystore_ universal. Habilita "Instalar apps de fuentes desconocidas" en tu dispositivo Android antes de instalar.

### Cómo ejecutarlo en un emulador (Android Studio)

1. **Crea/abre un emulador**: en Android Studio → **Tools → Device Manager** → si no tienes uno, **Create Device** → Pixel 8 + System Image **API 34** (Android 14). Pulsa el botón ▶️ junto al AVD para arrancarlo.

2. **Verifica que `adb` lo ve**:

   ```bash
   adb devices
   ```

   Debe listar algo como `emulator-5554   device`.

3. **Instala el APK** descargado del release:

   ```bash
   adb install -r ~/Downloads/vinilos-sprint3-avance-debug.apk
   ```

   > Alternativa sin terminal: arrastra el archivo `.apk` directamente sobre la ventana del emulador y Android Studio lo instala.

4. **Abre la app** desde el cajón de aplicaciones del emulador (icono **Vinilos**), o lánzala con:

   ```bash
   adb shell am start -n com.misw4203.vinilos/.app.MainActivity
   ```

5. Selecciona un rol (**Visitor** o **Collector**), pulsa **Get Started** y deberías ver el catálogo de álbumes (HU01) y, en la pestaña _Artists_, el listado de artistas (HU03) cargados desde Railway. Como _Collector_, además aparece el botón **+ Add Album** para HU07.

> Si el catálogo aparece vacío: confirma que el emulador tiene red (el icono de Wi-Fi en la barra de estado del emulador no debe estar tachado) y que Railway responde: `curl https://back-vynils-production.up.railway.app/albums | head -c 200`.

> Si prefieres apuntar a un backend local, recompila el APK ajustando `BackendConfig.BASE_URL` en `core/utils/src/main/kotlin/com/misw4203/vinilos/core/utils/config/BackendConfig.kt` antes de generar la build (ver [README §4](https://github.com/Sergio-UniAndes/MISW4203-vinilos#4-configurar-la-url-del-backend-en-la-app)).

---

## Retrospectiva Sprint 2

[Enlace Restrospectiva Sprint 2](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQDDRw_-PDXsRZ3nPtGnY_waASsk6z9xi6y2uDjYIoqVq2E?e=RWzuc3)

### Burndown Chart

**Periodo del sprint:** 27/04/2026 (lun) – 10/05/2026 (dom)
**Duración:** 10 días hábiles
**Capacidad comprometida:** 10 puntos (HU03 = 2, HU04 = 3, HU07 = 5)

#### Datos diarios

| Día hábil | Fecha     | Ideal | Real | Evento                                                          |
| --------- | --------- | ----- | ---- | --------------------------------------------------------------- |
| D1        | lun 27/04 | 10.0  | 10   | Inicio del sprint                                               |
| D2        | mar 28/04 | 9.0   | 10   | —                                                               |
| D3        | mié 29/04 | 8.0   | 10   | —                                                               |
| D4        | jue 30/04 | 7.0   | 10   | —                                                               |
| D5        | vie 01/05 | 6.0   | 3    | **HU03 + HU07 cerradas** (festivo en Colombia: Día del Trabajo) |
| —         | sáb 02/05 | —     | 0    | **HU04 cerrada** (fin de semana)                                |
| D6        | lun 04/05 | 5.0   | 0    | Sprint completado — segunda semana sin trabajo restante         |
| D7        | mar 05/05 | 4.0   | 0    | —                                                               |
| D8        | mié 06/05 | 3.0   | 0    | —                                                               |
| D9        | jue 07/05 | 2.0   | 0    | —                                                               |
| D10       | vie 08/05 | 1.0   | 0    | —                                                               |
| Cierre    | dom 10/05 | 0.0   | 0    | Fin del sprint                                                  |

#### Gráfica

```mermaid
xychart-beta
    title "Burndown Sprint 2 — Vinilos"
    x-axis ["27/04", "28/04", "29/04", "30/04", "01/05", "04/05", "05/05", "06/05", "07/05", "08/05", "10/05"]
    y-axis "Puntos restantes" 0 --> 10
    line [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
    line [10, 10, 10, 10, 3, 0, 0, 0, 0, 0, 0]
```

> Línea descendente recta = quema **ideal** (1 pt por día hábil).
> Línea escalonada = quema **real** (caída de 7 pts en vie 01/05 al cerrar HU03 + HU07 y de 3 pts en sáb 02/05 al cerrar HU04).

#### Análisis

- **La línea real se mantuvo por debajo de la ideal desde D5** — patrón opuesto al Sprint 1: "early finish" extremo. El alcance se quemó completo en la primera semana, dejando la segunda semana sin trabajo restante en el burndown.
- **Caída masiva en D5 (vie 01/05)**: 7 puntos cerrados en un solo día. Ese viernes era festivo en Colombia (Día del Trabajo), lo que indica que el equipo trabajó en feriado para cerrar el sprint.
- **Sin scope creep**, igual que Sprint 1.
- **Sobrecorrección de la lección del Sprint 1**: la recomendación había sido "quemar al menos una HU pequeña en la primera semana". El equipo ejecutó al extremo y cerró las 3 HUs en semana 1. La capacidad de la segunda semana no se reflejó como puntos del sprint, aunque sí se invirtió en mejoras transversales documentadas (Room cache, prevención de ANR, fixes de Lint, suite Compose) — no aparecen aquí porque no son story points del backlog.
- **Lección para Sprint 3**: con 7 pts comprometidos (HU05 + HU08 + HU09) y misma duración, la capacidad luce holgada otra vez. Conviene aprovechar el colchón para las pruebas extendidas obligatorias del sprint (Monkey, exploración sistemática, accesibilidad), que ya están en el objetivo del sprint pero no suman puntos.

---

## Evidencia de reuniones

| Semana   | Fecha      | Participantes | Enlace / Descripción                                                                                                                               |
| -------- | ---------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Semana 7 | 13/05/2026 | Todos         | [Link video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQA_bNV4oHeXTrywARZrUGxcAaZJ996JgJTlU_jxGP1U2kQ?e=souI4o) |
| Semana 8 | 20/05/2026 | Todos         | [Link video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQDdGKT_Zv2cTZPPJi_vpALLAYN2FFkVZuPhCPEswRskCqE?e=AxJ7AK)                                                                                                                                     |

## [Monkey Test Report](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/Monkey-Test) 