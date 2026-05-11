# Sprint 2

**Duración:** Semanas 5 y 6
**Historias de usuario:** HU03, HU04, HU07
**Acumulado al cierre:** 5 HU ✓ _(mínimo obligatorio)_

---

## Objetivo del sprint

Implementar la consulta de artistas (listado y detalle) e incorporar la primera funcionalidad de escritura: creación de un álbum por parte del coleccionista.

---

## Historias de usuario

| Id   | Nombre                          | Puntos | Responsable           |
| ---- | ------------------------------- | ------ | --------------------- |
| HU03 | Consultar listado de artistas   | 2      | Italo Cufiño          |
| HU04 | Consultar detalle de un artista | 3      | Juan Manuel Gutierrez |
| HU07 | Crear un álbum                  | 5      | Nicolas Munar         |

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

Como parte de los entregables de este sprint, se evidencia el uso de **hilos / co-rutinas**, **caching en memoria** y **almacenamiento local** en el catálogo de álbumes (HU01) y en el listado de artistas (HU03). Se aplican las tres prácticas en conjunto sobre `RemoteHomeRepository` y `RemoteArtistsRepository` con el mismo patrón.

### 1. Hilos / co-rutinas (prevención de ANR)

Toda operación que toque red, disco o parseo se ejecuta fuera del main thread:

- **Repositorios** declaran sus `Flow` con `.flowOn(Dispatchers.IO)` y las operaciones `suspend` de escritura usan `withContext(Dispatchers.IO)`. El `CoroutineDispatcher` es inyectable para hacerlos testeables.
- **Services HTTP** (`HttpHomeService`, `HttpArtistsService`) exponen funciones `suspend` y nunca abren conexiones desde el main thread.
- **ViewModels** consumen los flujos con `viewModelScope` + `stateIn(SharingStarted.WhileSubscribed(5_000))`, lo que mantiene la suscripción mientras la UI esté visible y la libera 5 s después de que se desuscribe — evita trabajo en background innecesario y cancela coroutines al limpiar el `ViewModel`.

### 2. Caching en memoria

Cada repositorio mantiene un `MutableStateFlow<List<…>?>` con la última lista emitida. En cada nueva suscripción a `observeItems()` / `observeArtists()`:

1. Si el cache de memoria tiene contenido, se emite **sin tocar disco ni red** (renderizado instantáneo).
2. Aun así se dispara una refresco a red en background; si la respuesta cambió respecto al cache, se emite de nuevo.

Esto reduce parpadeos al volver al Home tras navegar al detalle y elimina llamadas redundantes durante recomposiciones o cambios de configuración.

### 3. Almacenamiento local con Room

Persistencia entre ejecuciones para que la app abra con datos aunque no haya red.

- **Esquema**: dos entidades — `AlbumEntity` y `ArtistEntity` — en `VinilosDatabase` (Room 2.6.1, KSP). Cada fila lleva `cachedAtMillis` para aplicar TTL.
- **DAOs** `AlbumDao` / `ArtistDao` exponen `getAll`, `insertAll(REPLACE)` y `replaceAll` (`@Transaction`).
- **Abstracción** `AlbumsLocalCache` / `ArtistsLocalCache`: el repositorio depende de la interfaz, no de Room. La implementación `RoomAlbumsLocalCache` aplica un **TTL de 5 minutos** (configurable) y descarta filas vencidas. Se inyecta `NoopAlbumsLocalCache` por defecto en pruebas para no necesitar Robolectric en cada test.
- **DI manual**: `AppContainer(context)` recibe el `applicationContext` desde `MainActivity` y lo pasa a los `provide…Repository(context = …)`. La instancia de la base de datos se construye una sola vez vía `VinilosDatabase.get(context)` (singleton thread-safe con `@Volatile` + `synchronized`).

### Flujo combinado (memoria → Room → red)

```
observeItems()
  ├─ memory cache  → emite si hay (sin I/O)
  ├─ Room          → emite si no hay en memoria y el snapshot está fresco (TTL ≤ 5 min)
  └─ HTTP          → emite si la red trae datos distintos a lo emitido; persiste en Room
```

Resultado para el usuario: **la pantalla nunca se queda en blanco esperando la red** si ya consultó antes el catálogo o los artistas, y los datos siguen actualizándose en background sin bloquear la UI.

### Cobertura de pruebas para estas mejoras

| Test                                      | Tipo              | Casos | Qué valida                                                           |
| ----------------------------------------- | ----------------- | ----- | -------------------------------------------------------------------- |
| `RoomAlbumsLocalCacheTest`                | JVM (Robolectric) | 6     | Read/write, replace atómico, expiración por TTL, filas sin id.       |
| `RoomArtistsLocalCacheTest`               | JVM (Robolectric) | 5     | Idem para artistas.                                                  |
| `RemoteHomeRepositoryTest` (extendido)    | JVM               | 7     | Memoria emite primero; red sobreescribe Room; sin emisión duplicada. |
| `RemoteArtistsRepositoryTest` (extendido) | JVM               | 5     | Idem para artistas.                                                  |

---

## Micro-optimizaciones (Android Lint)

Se ejecutó **Android Lint** desde Android Studio (_Analyze → Inspect Code_, perfil filtrado a Android Lint) sobre el código de producción. Reporte HTML versionado en [`inspection-results/index.html`](../inspection-results/index.html).

**Resumen previo:** 27 warnings, todos del grupo `Android Lint: Performance`.

| Inspección                  | Cant. | Archivos afectados                                      |
| --------------------------- | :---: | ------------------------------------------------------- |
| Synthetic Accessor          |  24   | `HttpHomeService.kt` (17), `HttpArtistsService.kt` (7)  |
| Unconditional Logging Calls |   2   | `HttpHomeService.kt`                                    |
| Unused resources            |   1   | `themes.xml` (style `Theme.Vinilos` nunca referenciado) |

### Soluciones aplicadas

| Inspección                  | Solución                                                                                                                                                                                                                                                                                                                                                       |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Synthetic Accessor          | Las 4 extensiones JSON comunes (`safeOptJSONObject`, `optStringOrNull`, `optLongOrNull`, `optIntOrNull`) estaban duplicadas como `private` top-level en cada `Http*Service.kt`. Se consolidaron en un único archivo `data/remote/JsonExtensions.kt` con visibilidad `internal`: el compilador deja de generar synthetic accessors y se elimina la duplicación. |
| Unconditional Logging Calls | Se eliminaron dos `Log.d` de depuración del flujo `createAlbum` (un payload completo + un response code). Los `Log.e` se conservan: los errores son legítimos en producción.                                                                                                                                                                                   |
| Unused resources            | Se eliminó el style `Theme.Vinilos` del `themes.xml` — el Manifest ya usa `@android:style/Theme.Material.Light.NoActionBar` directamente.                                                                                                                                                                                                                      |

### Resultado

Re-ejecutando Android Lint sobre la rama con los fixes aplicados, el reporte queda **sin hallazgos**.

| Métrica                              | Antes | Después |
| ------------------------------------ | ----: | ------: |
| Android Lint: Performance — warnings |    27 |   **0** |

### Verificación de no-regresión

- **JVM**: `./gradlew test*UnitTest` — 90/90 verdes.
- **E2E**: `./gradlew :app:connectedDebugAndroidTest` — 14/14 verdes.

---

## Estrategia de pruebas

- [[Estrategia de Pruebas|Estrategia-de-Pruebas]]

---

## Artefactos de prueba

### Inventario de pruebas

El inventario incluye los **tests nuevos del Sprint 2** (HU03, HU04, HU07 + cobertura de las mejoras de desempeño). Los tests heredados del Sprint 1 (TC01–TC61) siguen ejecutándose como regresión y se documentan en la página [Sprint-1](Sprint-1).

**Resumen al cierre del Sprint 2:**

- **JVM unitarias (todos los módulos):** 90/90 verdes — 51 carry-over del Sprint 1 + **39 nuevos** del Sprint 2.
- **E2E instrumentadas `:app/src/androidTest`:** 14/14 verdes — 10 carry-over del Sprint 1 + **4 nuevos** del Sprint 2.
- **Instrumentadas Compose `:feature-home/src/androidTest`:** **8 nuevos** (suite introducida en este sprint).
- **Total automatizado:** 112 casos verdes (90 JVM + 22 instrumentadas).

#### Pruebas E2E instrumentadas — `:app/src/androidTest` (Sprint 2)

| Id   | Historia        | Test                                                                                    | Descripción                                                                                                            | Estado    |
| ---- | --------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------- |
| TC62 | HU03            | `ArtistsEspressoTest#visitor_canOpenArtistsTab_andSeeArtistsScreenHeader`               | Como _Visitor_, abrir la pestaña _Artists_ desde el bottom-nav y ver el header + el placeholder del search pill.       | ✅ Pasa   |
| TC63 | HU04            | `ArtistDetailNavigationEspressoTest#visitor_canOpenArtistDetail_andReturnViaSystemBack` | Abrir el detalle del artista destacado (`SPOTLIGHT`) y volver al home con el back de sistema.                          | ✅ Pasa\* |
| TC64 | HU07            | `CreateAlbumNavigationEspressoTest#collectorCanOpenCreateAlbumScreen_andSeeTheForm`     | Como _Collector_, pulsar `+ Add Album` abre el formulario completo (nombre, fecha, cover, descripción, género, label). | ✅ Pasa   |
| TC65 | HU07 (permisos) | `CreateAlbumNavigationEspressoTest#visitorDoesNotSeeCreateAlbumButton`                  | Como _Visitor_, el botón `+ Add Album` no se renderiza en el catálogo.                                                 | ✅ Pasa   |

> \* TC63 depende del backend: si el endpoint `/musicians` no devuelve artistas, el test se marca como **ignorado** vía `Assume` (no como fallo).

#### Pruebas instrumentadas Compose — `:feature-home/src/androidTest` (Sprint 2)

Pantallas Compose ejercitadas con repositorios fake — independientes del backend.

| Id   | Historia | Test                                                                            | Descripción                                                                                                   | Estado  |
| ---- | -------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------- |
| TC66 | HU03     | `ArtistsScreenTest#artistsScreen_displaysArtistsAndSpotlight`                   | La pantalla _Artists_ renderiza header y la lista de artistas inyectada por el fake.                          | ✅ Pasa |
| TC67 | HU03     | `ArtistsScreenTest#artistsScreen_filtersList_whenUserTypesInSearch`             | Escribir en el campo de búsqueda filtra la lista por nombre (case-insensitive).                               | ✅ Pasa |
| TC68 | HU03     | `ArtistsScreenTest#artistsScreen_showsEmptyMessage_whenNoArtistsAvailable`      | Catálogo vacío muestra "No artists in the catalog yet."                                                       | ✅ Pasa |
| TC69 | HU03     | `ArtistsScreenTest#artistsScreen_showsNoMatches_whenQueryHasNoResults`          | Búsqueda sin coincidencias muestra el mensaje "No matches for «query»."                                       | ✅ Pasa |
| TC70 | HU03     | `ArtistsScreenTest#artistsScreen_clickingArtist_invokesCallback`                | Click sobre una tarjeta de artista dispara `onArtistClick(artist)` con el id correcto.                        | ✅ Pasa |
| TC71 | HU04     | `ArtistDetailScreenTest#artistDetail_rendersHeroAndNarrative`                   | Detalle renderiza el badge `FEATURED ARTIST`, el nombre, la narrativa y la sección `DISCOGRAPHY` con álbumes. | ✅ Pasa |
| TC72 | HU04     | `ArtistDetailScreenTest#artistDetail_showsEmptyDiscographyMessage_whenNoAlbums` | Artista sin álbumes muestra "No releases on file yet."                                                        | ✅ Pasa |
| TC73 | HU04     | `ArtistDetailScreenTest#artistDetail_showsNotFound_whenArtistIsNull`            | Si el repositorio retorna `null`, la pantalla muestra "Artist not found".                                     | ✅ Pasa |

#### Pruebas unitarias JVM — UI / ViewModels (Sprint 2)

| Id   | Historia | Test                                                                         | Estado  |
| ---- | -------- | ---------------------------------------------------------------------------- | ------- |
| TC74 | HU03     | `ArtistsViewModelTest#uiState_emitsArtists_afterLoad`                        | ✅ Pasa |
| TC75 | HU03     | `ArtistsViewModelTest#onQueryChange_filtersArtistsByName_caseInsensitive`    | ✅ Pasa |
| TC76 | HU03     | `ArtistsViewModelTest#onQueryChange_emptyQuery_restoresAllArtists`           | ✅ Pasa |
| TC77 | HU03     | `ArtistsViewModelTest#onQueryChange_trimsWhitespace_andStillFinds`           | ✅ Pasa |
| TC78 | HU04     | `ArtistDetailViewModelTest#uiState_emitsArtistWithAlbums_afterLoad`          | ✅ Pasa |
| TC79 | HU04     | `ArtistDetailViewModelTest#uiState_setsArtistNull_whenRepositoryReturnsNull` | ✅ Pasa |
| TC80 | HU04     | `ArtistDetailViewModelTest#uiState_initialState_isLoading`                   | ✅ Pasa |

#### Pruebas unitarias JVM — domain / use cases (Sprint 2)

| Id   | Historia | Test                                                                           | Estado  |
| ---- | -------- | ------------------------------------------------------------------------------ | ------- |
| TC81 | HU07     | `CreateAlbumUseCaseTest#invoke_delegatesToRepository_andReturnsTrueOnSuccess`  | ✅ Pasa |
| TC82 | HU07     | `CreateAlbumUseCaseTest#invoke_delegatesToRepository_andReturnsFalseOnFailure` | ✅ Pasa |

#### Pruebas unitarias JVM — Service Adapter HTTP de artistas (Sprint 2)

`HttpArtistsService` ejercitado contra `MockWebServer`: `GET /musicians` y `GET /musicians/{id}`.

| Id   | Historia | Test                                                                      | Estado  |
| ---- | -------- | ------------------------------------------------------------------------- | ------- |
| TC83 | HU03     | `HttpArtistsServiceTest#getMusicians_returnsParsedDtos_onSuccess`         | ✅ Pasa |
| TC84 | HU03     | `HttpArtistsServiceTest#getMusicians_returnsEmpty_on500`                  | ✅ Pasa |
| TC85 | HU03     | `HttpArtistsServiceTest#getMusicians_returnsEmpty_on404`                  | ✅ Pasa |
| TC86 | HU03     | `HttpArtistsServiceTest#getMusicians_returnsEmpty_onMalformedJson`        | ✅ Pasa |
| TC87 | HU03     | `HttpArtistsServiceTest#getMusicians_returnsEmpty_onEmptyArray`           | ✅ Pasa |
| TC88 | HU03     | `HttpArtistsServiceTest#getMusicians_skipsNonObjectArrayEntries`          | ✅ Pasa |
| TC89 | HU04     | `HttpArtistsServiceTest#getMusician_returnsParsedDtoWithAlbums_onSuccess` | ✅ Pasa |
| TC90 | HU04     | `HttpArtistsServiceTest#getMusician_returnsParsedDto_withEmptyAlbums`     | ✅ Pasa |
| TC91 | HU04     | `HttpArtistsServiceTest#getMusician_returnsNull_on404`                    | ✅ Pasa |
| TC92 | HU04     | `HttpArtistsServiceTest#getMusician_returnsNull_on500`                    | ✅ Pasa |
| TC93 | HU04     | `HttpArtistsServiceTest#getMusician_returnsNull_onMalformedJson`          | ✅ Pasa |

#### Pruebas unitarias JVM — Repository de artistas (Sprint 2)

`RemoteArtistsRepository` con fake `ArtistsService` y fake `ArtistsLocalCache`.

| Id   | Historia     | Test                                                                                   | Estado  |
| ---- | ------------ | -------------------------------------------------------------------------------------- | ------- |
| TC94 | HU03         | `RemoteArtistsRepositoryTest#observeArtists_mapsServiceDtosToArtists`                  | ✅ Pasa |
| TC95 | HU04         | `RemoteArtistsRepositoryTest#observeArtist_returnsArtistWithAlbums_fromDetailEndpoint` | ✅ Pasa |
| TC96 | HU04         | `RemoteArtistsRepositoryTest#observeArtist_returnsNull_whenServiceReturnsNull`         | ✅ Pasa |
| TC97 | HU03 (cache) | `RemoteArtistsRepositoryTest#observeArtists_emitsCachedArtists_beforeNetwork`          | ✅ Pasa |
| TC98 | HU03 (cache) | `RemoteArtistsRepositoryTest#observeArtists_persistsNetworkResponse_intoLocalCache`    | ✅ Pasa |

#### Pruebas unitarias JVM — Cache local con Room (Sprint 2, Robolectric)

| Id    | Historia           | Test                                                               | Estado  |
| ----- | ------------------ | ------------------------------------------------------------------ | ------- |
| TC99  | HU01 + HU03 (perf) | `RoomAlbumsLocalCacheTest#read_returnsNull_whenEmpty`              | ✅ Pasa |
| TC100 | HU01 + HU03 (perf) | `RoomAlbumsLocalCacheTest#write_thenRead_returnsPersistedAlbums`   | ✅ Pasa |
| TC101 | HU01 + HU03 (perf) | `RoomAlbumsLocalCacheTest#read_returnsNull_whenEntriesAreExpired`  | ✅ Pasa |
| TC102 | HU01 + HU03 (perf) | `RoomAlbumsLocalCacheTest#write_replacesPreviousEntries`           | ✅ Pasa |
| TC103 | HU01 + HU03 (perf) | `RoomAlbumsLocalCacheTest#write_skipsAlbumsWithoutId`              | ✅ Pasa |
| TC104 | HU01 + HU03 (perf) | `RoomAlbumsLocalCacheTest#write_emptyList_isNoop`                  | ✅ Pasa |
| TC105 | HU03 (perf)        | `RoomArtistsLocalCacheTest#read_returnsNull_whenEmpty`             | ✅ Pasa |
| TC106 | HU03 (perf)        | `RoomArtistsLocalCacheTest#write_thenRead_returnsPersistedArtists` | ✅ Pasa |
| TC107 | HU03 (perf)        | `RoomArtistsLocalCacheTest#read_returnsNull_whenEntriesAreExpired` | ✅ Pasa |
| TC108 | HU03 (perf)        | `RoomArtistsLocalCacheTest#write_replacesPreviousEntries`          | ✅ Pasa |
| TC109 | HU03 (perf)        | `RoomArtistsLocalCacheTest#write_skipsArtistsWithoutId`            | ✅ Pasa |

#### Pruebas unitarias JVM — `RemoteHomeRepository` extendido con cache (Sprint 2)

Casos nuevos sobre el repositorio existente para validar la combinación memoria → Room → red.

| Id    | Historia    | Test                                                                                      | Estado  |
| ----- | ----------- | ----------------------------------------------------------------------------------------- | ------- |
| TC110 | HU01 (perf) | `RemoteHomeRepositoryTest#observeItems_emitsCachedItems_beforeNetwork`                    | ✅ Pasa |
| TC111 | HU01 (perf) | `RemoteHomeRepositoryTest#observeItems_persistsNetworkResponse_intoLocalCache`            | ✅ Pasa |
| TC112 | HU01 (perf) | `RemoteHomeRepositoryTest#observeItems_doesNotEmitDuplicate_whenNetworkMatchesLocalCache` | ✅ Pasa |

**Estados posibles:**

- ✅ **Pasa**: implementado y en verde en la última ejecución.
- ❌ **Falla**: implementado pero con resultado fallido — debe haber un _issue_ asociado.
- ⏳ **Planeado**: definido en el inventario, pendiente de implementación.
- ⏸️ **Bloqueado**: no se puede ejecutar por una dependencia externa (backend caído, HU predecesora incompleta, etc.).

### Script / Casos de prueba en Espresso

Los scripts de prueba automatizados están versionados en el repositorio:

**E2E instrumentadas en `:app`** (`:app/src/androidTest`):

- [`ArtistsEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/ArtistsEspressoTest.kt) — TC62 (HU03).
- [`ArtistDetailNavigationEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/ArtistDetailNavigationEspressoTest.kt) — TC63 (HU04).
- [`CreateAlbumNavigationEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/CreateAlbumNavigationEspressoTest.kt) — TC64–TC65 (HU07).

**Instrumentadas Compose en `:feature-home`** (`:feature-home/src/androidTest`):

- [`ArtistsScreenTest.kt`](../blob/main/feature-home/src/androidTest/java/com/misw4203/vinilos/feature/home/ui/ArtistsScreenTest.kt) — TC66–TC70 (HU03).
- [`ArtistDetailScreenTest.kt`](../blob/main/feature-home/src/androidTest/java/com/misw4203/vinilos/feature/home/ui/ArtistDetailScreenTest.kt) — TC71–TC73 (HU04).

**Unitarias JVM (Sprint 2):**

- [`ArtistsViewModelTest.kt`](../blob/main/feature-home/src/test/java/com/misw4203/vinilos/feature/home/ui/ArtistsViewModelTest.kt) — TC74–TC77.
- [`ArtistDetailViewModelTest.kt`](../blob/main/feature-home/src/test/java/com/misw4203/vinilos/feature/home/ui/ArtistDetailViewModelTest.kt) — TC78–TC80.
- [`CreateAlbumUseCaseTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/domain/usecase/CreateAlbumUseCaseTest.kt) — TC81–TC82.
- [`HttpArtistsServiceTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/remote/HttpArtistsServiceTest.kt) — TC83–TC93.
- [`RemoteArtistsRepositoryTest.kt`](../blob/main/feature-home/src/test/java/com/misw4203/vinilos/feature/home/data/repository/RemoteArtistsRepositoryTest.kt) — TC94–TC98.
- [`RoomAlbumsLocalCacheTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/cache/RoomAlbumsLocalCacheTest.kt) — TC99–TC104.
- [`RoomArtistsLocalCacheTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/cache/RoomArtistsLocalCacheTest.kt) — TC105–TC109.
- [`RemoteHomeRepositoryTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/data/repository/RemoteHomeRepositoryTest.kt) — TC110–TC112 (casos nuevos; los TC27–TC30 del Sprint 1 siguen verdes).

**Ejecución local:**

```bash
# Pruebas unitarias (JVM) — todos los módulos
./gradlew test

# Pruebas E2E instrumentadas en :app (requiere emulador o dispositivo conectado)
./gradlew :app:connectedDebugAndroidTest

# Pruebas instrumentadas Compose en :feature-home (nuevo en Sprint 2)
./gradlew :feature-home:connectedDebugAndroidTest
```

### Reportes de ejecución (evidencia)

Como aprendizaje del Sprint 1 (la rúbrica "Se reportan en el repositorio los resultados…" cayó a 3/5 porque la wiki linkeaba a `build/`, carpeta no versionada), en este sprint la evidencia se publica como **capturas de los reportes HTML embebidas directamente en la wiki**. Las imágenes viven en el repo de la wiki bajo `wiki/images/` y se enlazan desde aquí:

| Reporte                                                                            | Captura                                                                                                                                       |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Unitarias JVM — `:feature-home` (`build/reports/tests/testDebugUnitTest/`)         | ![Reporte JVM feature-home](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint2-jvm-feature-home.png)                     |
| Unitarias JVM — `:feature-auth` (`build/reports/tests/testDebugUnitTest/`)         | ![Reporte JVM feature-auth](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint2-jvm-feature-auth.png)                     |
| Unitarias JVM — `:core:utils` (`build/reports/tests/test/`)                        | ![Reporte JVM core utils](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint2-jvm-core-utils.png)                         |
| Unitarias JVM — `:app` (`build/reports/tests/testDebugUnitTest/`)                  | ![Reporte JVM app](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint2-jvm-app.png)                                       |
| E2E instrumentadas — `:app` (`build/reports/androidTests/connected/debug/`)        | ![Reporte E2E app](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint2-instrumented-app.png)                              |
| Instrumentadas Compose — `:feature-home` (`build/reports/androidTests/connected/`) | ![Reporte instrumentadas feature-home](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/sprint2-instrumented-feature-home.png) |

> **Pendiente:** subir las 6 capturas anteriores a `wiki/images/` con los nombres listados. Cada captura debe mostrar al menos el contador total de tests + el desglose pasado/fallado del reporte HTML correspondiente. Generar los reportes localmente con `./gradlew test` y `./gradlew :app:connectedDebugAndroidTest :feature-home:connectedDebugAndroidTest`.

### Reporte de defectos

Sin defectos abiertos al cierre del Sprint 2.

| Id  | Descripción | HU  | Severidad | Estado | Issue |
| --- | ----------- | --- | --------- | ------ | ----- |
| —   | —           | —   | —         | —      | —     |

### Análisis de desempeño

_Resultados de profiling: tiempo de carga de listas, uso de memoria, llamadas a la API (tiempos de respuesta)._

---

## APK

- **Descarga directa:** [vinilos-sprint2-avance-debug.apk](https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/download/v2.0.0-sprint2-avance/vinilos-sprint2-avance-debug.apk)
- **Página del release:** <https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/tag/v2.0.0-sprint2-avance>
- **versionName:** `2.0.0-sprint2-avance`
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
   adb install -r ~/Downloads/vinilos-sprint2-debug.apk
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

## Retrospectiva Sprint 1

[Enlace Retrospectiva Sprint 1](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQDN1-Fm8QRTSZ8q5_8Li99KAb9f2aj3W_RsL5zcq2KMEQY)

### Burndown Chart

**Periodo del sprint:** 13/04/2026 (lun) – 26/04/2026 (dom)
**Duración:** 10 días hábiles
**Capacidad comprometida:** 5 puntos (HU01 = 2, HU02 = 3)

#### Datos diarios

| Día hábil | Fecha     | Ideal | Real | Evento                             |
| --------- | --------- | ----- | ---- | ---------------------------------- |
| D1        | lun 13/04 | 5.0   | 5    | Inicio del sprint                  |
| D2        | mar 14/04 | 4.5   | 5    | —                                  |
| D3        | mié 15/04 | 4.0   | 5    | —                                  |
| D4        | jue 16/04 | 3.5   | 5    | —                                  |
| D5        | vie 17/04 | 3.0   | 5    | —                                  |
| —         | sáb 18/04 | —     | 3    | **HU01 cerrada** (fin de semana)   |
| D6        | lun 20/04 | 2.5   | 3    | —                                  |
| D7        | mar 21/04 | 2.0   | 3    | —                                  |
| D8        | mié 22/04 | 1.5   | 3    | —                                  |
| D9        | jue 23/04 | 1.0   | 3    | —                                  |
| D10       | vie 24/04 | 0.5   | 0    | **HU02 cerrada** — sprint en verde |
| Cierre    | dom 26/04 | 0.0   | 0    | Fin del sprint                     |

#### Gráfica

```mermaid
xychart-beta
    title "Burndown Sprint 1 — Vinilos"
    x-axis ["13/04", "14/04", "15/04", "16/04", "17/04", "20/04", "21/04", "22/04", "23/04", "24/04", "26/04"]
    y-axis "Puntos restantes" 0 --> 5
    line [5, 4.5, 4, 3.5, 3, 2.5, 2, 1.5, 1, 0.5, 0]
    line [5, 5, 5, 5, 5, 3, 3, 3, 3, 0, 0]
```

> Línea descendente recta = quema **ideal** (0.5 pts por día hábil).
> Línea escalonada = quema **real** (caída en sáb 18/04 al cerrar HU01 y en vie 24/04 al cerrar HU02).

#### Análisis

- **La línea real se mantuvo por encima de la ideal durante todo el sprint** — patrón clásico de "late finish": el trabajo se cerró concentrado en los últimos días en lugar de quemarse uniformemente.
- **Sin scope creep**: la línea real nunca subió, lo que indica que no se añadieron puntos a mitad de sprint.
- **Cierre justo en plazo**: HU02 quedó en verde el último día hábil (D10), sin colchón. Si HU02 se hubiese atrasado un día, se incumple el sprint.
- **Lección para Sprint 2**: con 10 puntos comprometidos (HU03 + HU04 + HU07) y la misma duración, conviene quemar al menos una HU pequeña (HU03 o HU04) en la primera semana para no replicar el patrón concentrado al final.

---

## Evidencia de reuniones

| Semana   | Fecha      | Participantes | Enlace / Descripción                                                                                                                 |
| -------- | ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Semana 5 | 01/05/2026 | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQAd8HgXdtLhRIyYy08X0YZmAbsuwPM1yB6EgdY1A831Mqc) |
| Semana 6 | 10/05/2026 | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQBetWH3wmM6SKFf0lhJ0PlIAYkhO9q7JvaUIs-J4IVOYMc)                                                                                                                            |

# PERFILAMIENTO 
[perfilamiento](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/Perfilamiento)
