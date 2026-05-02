# Sprint 1

**Duración:** Semanas 3 y 4
**Historias de usuario:** HU01, HU02
**Acumulado al cierre:** 2 HU

---

## Objetivo del sprint

Implementar la navegación base de la app y las pantallas de consulta del catálogo de álbumes, tanto el listado como el detalle individual.

---

## Historias de usuario

| Id   | Nombre                        | Puntos |
| ---- | ----------------------------- | ------ |
| HU01 | Consultar catálogo de álbumes | 2      |
| HU02 | Consultar detalle de un álbum | 3      |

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

## Estrategia de pruebas

- [[Estrategia de Pruebas|Estrategia-de-Pruebas]]

---

## Artefactos de prueba

### Inventario de pruebas

El inventario incluye pruebas E2E instrumentadas (Espresso + Compose UI Test, ejecutadas sobre emulador/dispositivo Android) y pruebas unitarias JVM sobre `ViewModel`, casos de uso, repositorios, mappers y servicios.

**Resumen al cierre del Sprint 1:** 10 E2E + 51 unitarias = **61 casos automatizados**, todos en verde.

#### Pruebas E2E instrumentadas (`:app/src/androidTest`)

| Id   | Historia            | Test                                                                                          | Descripción                                                                                               | Estado  |
| ---- | ------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------- |
| TC01 | HU01                | `AuthHomeFlowTest#authScreen_displaysMainOptions`                                             | Al abrir la app se muestra la pantalla de selección de rol con _Visitor_, _Collector_ y _Get Started_.    | ✅ Pasa |
| TC02 | HU01                | `AuthHomeFlowTest#selectingVisitor_navigatesToHome`                                           | Al seleccionar _Visitor_ y continuar, la app navega a la pantalla de catálogo _Vinilos_.                  | ✅ Pasa |
| TC03 | HU01                | `AuthHomeFlowTest#homeBackButton_returnsToAuth`                                               | Desde el catálogo, al pulsar el botón de retroceso la app regresa a la selección de rol.                  | ✅ Pasa |
| TC04 | HU01 (precondición) | `AuthHomeFlowEspressoTest#bootstrap_landsOnAuthScreen`                                        | El arranque (Bootstrap) sin sesión activa aterriza en la pantalla de autenticación.                       | ✅ Pasa |
| TC05 | HU01                | `AuthHomeFlowEspressoTest#visitorRole_navigatesToHome_andShowsVisitorCopy`                    | Tras escoger _Visitor_, el catálogo muestra el saludo y opciones propias del rol visitante.               | ✅ Pasa |
| TC06 | HU01                | `AuthHomeFlowEspressoTest#collectorRole_navigatesToHome_andShowsCollectorCopy`                | Tras escoger _Collector_, el catálogo muestra el saludo y acciones propias del rol coleccionista.         | ✅ Pasa |
| TC07 | HU01 (permisos)     | `CollectorPermissionsEspressoTest#collectorRole_revealsEditAndDeletePills_onAlbumTiles`       | Como _Collector_, las tarjetas de álbum revelan las píldoras _Edit_ y _Delete_.                           | ✅ Pasa |
| TC08 | HU01 (permisos)     | `CollectorPermissionsEspressoTest#visitorRole_doesNotRenderEditOrDeletePills`                 | Como _Visitor_, las tarjetas no muestran acciones de edición/eliminación.                                 | ✅ Pasa |
| TC09 | HU02 (precondición) | `AlbumDetailNavigationEspressoTest#home_rendersTopBar_evenWhenCatalogIsEmpty`                 | El `HomeScreen` siempre renderiza la `TopBar` aunque el catálogo venga vacío del backend.                 | ✅ Pasa |
| TC10 | HU02                | `AlbumDetailNavigationEspressoTest#visitor_canOpenFeaturedAlbumDetail_andReturnViaSystemBack` | Como _Visitor_, abre el álbum destacado y regresa al catálogo con el botón de sistema preservando estado. | ✅ Pasa |

#### Pruebas unitarias JVM — UI / ViewModels

| Id   | Historia            | Test                                                                                      | Estado  |
| ---- | ------------------- | ----------------------------------------------------------------------------------------- | ------- |
| TC11 | HU01                | `feature-home`/`HomeViewModelTest#initialState_usesSessionAndItems`                       | ✅ Pasa |
| TC12 | HU01                | `feature-home`/`HomeViewModelTest#onFilterSelected_appliesGenreFilter`                    | ✅ Pasa |
| TC13 | HU01                | `feature-home`/`HomeViewModelTest#onTabSelected_updatesSelectedTab`                       | ✅ Pasa |
| TC14 | HU01                | `feature-home`/`HomeViewModelTest#onChangeProfile_clearsSessionAndEmitsNavigateAuth`      | ✅ Pasa |
| TC15 | HU01                | `feature-home`/`HomeViewModelTest#onSearchClick_emitsMessageEffect`                       | ✅ Pasa |
| TC16 | HU02                | `feature-home`/`AlbumDetailViewModelTest#initialState_isLoadingWithNoAlbum`               | ✅ Pasa |
| TC17 | HU02                | `feature-home`/`AlbumDetailViewModelTest#whenAlbumEmits_stateExposesAlbumAndStopsLoading` | ✅ Pasa |
| TC18 | HU02                | `feature-home`/`AlbumDetailViewModelTest#whenAlbumIsMissing_stateExposesNullAlbum`        | ✅ Pasa |
| TC19 | HU01 (precondición) | `feature-auth`/`AuthViewModelTest#onRoleSelected_updatesState`                            | ✅ Pasa |
| TC20 | HU01 (precondición) | `feature-auth`/`AuthViewModelTest#onGetStarted_withoutRole_doesNothing`                   | ✅ Pasa |
| TC21 | HU01 (precondición) | `feature-auth`/`AuthViewModelTest#onGetStarted_withRole_savesRoleAndEmitsNavigateHome`    | ✅ Pasa |
| TC22 | HU01 (precondición) | `feature-auth`/`AuthViewModelTest#onGetStarted_whileSubmitting_ignoresSecondRequest`      | ✅ Pasa |
| TC23 | Bootstrap           | `app`/`BootstrapViewModelTest#initialState_isNotReady_andHasNoTarget`                     | ✅ Pasa |
| TC24 | Bootstrap           | `app`/`BootstrapViewModelTest#whenSessionIsNull_targetIsAuth`                             | ✅ Pasa |
| TC25 | Bootstrap           | `app`/`BootstrapViewModelTest#whenSessionExists_targetIsHome`                             | ✅ Pasa |
| TC26 | Bootstrap           | `app`/`BootstrapViewModelTest#targetRoute_updatesWhenSessionChanges`                      | ✅ Pasa |

#### Pruebas unitarias JVM — capa de datos `feature-home` (Service Adapter + Mapper)

| Id   | Historia    | Test                                                                                            | Estado  |
| ---- | ----------- | ----------------------------------------------------------------------------------------------- | ------- |
| TC27 | HU01 + HU02 | `RemoteHomeRepositoryTest#observeItems_mapsDtosFromService` (fake `HomeService`)                | ✅ Pasa |
| TC28 | HU01 + HU02 | `RemoteHomeRepositoryTest#observeItems_returnsEmpty_whenServiceReturnsEmpty`                    | ✅ Pasa |
| TC29 | HU02        | `RemoteHomeRepositoryTest#observeItem_mapsDtoFromService`                                       | ✅ Pasa |
| TC30 | HU02        | `RemoteHomeRepositoryTest#observeItem_returnsNull_whenServiceReturnsNull`                       | ✅ Pasa |
| TC31 | HU01        | `HttpHomeServiceTest#getAlbums_returnsParsedDtos_onSuccess` (MockWebServer)                     | ✅ Pasa |
| TC32 | HU01        | `HttpHomeServiceTest#getAlbums_returnsEmpty_on500`                                              | ✅ Pasa |
| TC33 | HU01        | `HttpHomeServiceTest#getAlbums_returnsEmpty_on404`                                              | ✅ Pasa |
| TC34 | HU01        | `HttpHomeServiceTest#getAlbums_returnsEmpty_onMalformedJson`                                    | ✅ Pasa |
| TC35 | HU01        | `HttpHomeServiceTest#getAlbums_returnsEmpty_onEmptyArray`                                       | ✅ Pasa |
| TC36 | HU01        | `HttpHomeServiceTest#getAlbums_skipsNonObjectArrayEntries`                                      | ✅ Pasa |
| TC37 | HU02        | `HttpHomeServiceTest#getAlbum_returnsParsedDto_onSuccess`                                       | ✅ Pasa |
| TC38 | HU02        | `HttpHomeServiceTest#getAlbum_returnsNull_on404`                                                | ✅ Pasa |
| TC39 | HU02        | `HttpHomeServiceTest#getAlbum_returnsNull_onMalformedJson`                                      | ✅ Pasa |
| TC40 | HU02        | `HttpHomeServiceTest#getAlbum_handlesAlternateIdField` (campo `new_id_a` del backend del curso) | ✅ Pasa |
| TC41 | HU01 + HU02 | `AlbumMapperTest#mapsCompleteDto_toHomeItem`                                                    | ✅ Pasa |
| TC42 | HU01        | `AlbumMapperTest#missingId_fallsBackToIndexedPlaceholder`                                       | ✅ Pasa |
| TC43 | HU01        | `AlbumMapperTest#nullName_fallsBackToTitle_thenToUntitled`                                      | ✅ Pasa |
| TC44 | HU01        | `AlbumMapperTest#artistResolution_fallsThroughPerformerThenLabel_thenUnknown`                   | ✅ Pasa |
| TC45 | HU01        | `AlbumMapperTest#blankGenre_becomesUnknown`                                                     | ✅ Pasa |
| TC46 | HU01        | `AlbumMapperTest#yearIsExtractedFromReleaseDate_andFallsBackToZero`                             | ✅ Pasa |
| TC47 | HU02        | `AlbumMapperTest#blankTrackName_isDropped_andMissingDurationGetsPlaceholder`                    | ✅ Pasa |
| TC48 | HU02        | `AlbumMapperTest#blankPerformerName_isDropped`                                                  | ✅ Pasa |
| TC49 | HU02        | `AlbumMapperTest#blankCommentDescription_isDropped_andRatingIsClamped`                          | ✅ Pasa |
| TC50 | HU01        | `AlbumMapperTest#emptyDto_producesEmptyCollectionsAndNullableFields`                            | ✅ Pasa |
| TC51 | HU01        | `AlbumMapperTest#cover_fallsBackToImage_whenCoverIsMissing`                                     | ✅ Pasa |

#### Pruebas unitarias JVM — `core:utils`

| Id   | Cobertura | Test                                                                         | Estado  |
| ---- | --------- | ---------------------------------------------------------------------------- | ------- |
| TC52 | Permisos  | `DefaultPermissionsPolicyTest#visitor_hasReadOnlyPermissions`                | ✅ Pasa |
| TC53 | Permisos  | `DefaultPermissionsPolicyTest#collector_hasFullPermissions`                  | ✅ Pasa |
| TC54 | Permisos  | `DefaultPermissionsPolicyTest#permissionsFor_isStable_acrossInvocations`     | ✅ Pasa |
| TC55 | Sesión    | `InMemorySessionRepositoryTest#observeSession_initiallyNull`                 | ✅ Pasa |
| TC56 | Sesión    | `InMemorySessionRepositoryTest#saveRole_storesSessionWithPolicyPermissions`  | ✅ Pasa |
| TC57 | Sesión    | `InMemorySessionRepositoryTest#saveRole_overwritesPreviousSession`           | ✅ Pasa |
| TC58 | Sesión    | `InMemorySessionRepositoryTest#clearSession_removesActiveSession`            | ✅ Pasa |
| TC59 | Sesión    | `InMemorySessionRepositoryTest#saveSessionUseCase_delegatesToRepository`     | ✅ Pasa |
| TC60 | Sesión    | `InMemorySessionRepositoryTest#observeSessionUseCase_emitsRepositoryUpdates` | ✅ Pasa |
| TC61 | Sesión    | `InMemorySessionRepositoryTest#clearSessionUseCase_clearsRepository`         | ✅ Pasa |

**Estados posibles:**

- ✅ **Pasa**: implementado y en verde en la última ejecución.
- ❌ **Falla**: implementado pero con resultado fallido — debe haber un _issue_ asociado.
- ⏳ **Planeado**: definido en el inventario, pendiente de implementación en el sprint actual.
- ⏸️ **Bloqueado**: no se puede ejecutar por una dependencia externa (backend caído, HU predecesora incompleta, etc.).

### Script / Casos de prueba en Espresso

Los scripts de prueba automatizados están versionados en el repositorio:

**E2E instrumentadas** (`:app/src/androidTest`):

- [`AuthHomeFlowTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/AuthHomeFlowTest.kt) — TC01–TC03 (flujo auth → home).
- [`AuthHomeFlowEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/AuthHomeFlowEspressoTest.kt) — TC04–TC06 (Bootstrap + variantes por rol).
- [`CollectorPermissionsEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/CollectorPermissionsEspressoTest.kt) — TC07–TC08 (visibilidad por permisos).
- [`AlbumDetailNavigationEspressoTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/AlbumDetailNavigationEspressoTest.kt) — TC09–TC10 (navegación HU02).

**Unitarias JVM:**

- `feature-home/src/test/kotlin/.../ui/HomeViewModelTest.kt` — TC11–TC15.
- `feature-home/src/test/kotlin/.../ui/AlbumDetailViewModelTest.kt` — TC16–TC18 (HU02).
- `feature-home/src/test/kotlin/.../data/repository/RemoteHomeRepositoryTest.kt` — TC27–TC30 (repo con fake `HomeService`).
- `feature-home/src/test/kotlin/.../data/remote/HttpHomeServiceTest.kt` — TC31–TC40 (Service Adapter HTTP con `MockWebServer`).
- `feature-home/src/test/kotlin/.../data/mapper/AlbumMapperTest.kt` — TC41–TC51 (mapeo DTO→dominio, casos límite).
- `feature-auth/src/test/kotlin/.../ui/AuthViewModelTest.kt` — TC19–TC22.
- `app/src/test/kotlin/.../BootstrapViewModelTest.kt` — TC23–TC26.
- `core/utils/src/test/kotlin/.../permissions/DefaultPermissionsPolicyTest.kt` — TC52–TC54.
- `core/utils/src/test/kotlin/.../repository/InMemorySessionRepositoryTest.kt` — TC55–TC61.

**Ejecución local:**

```bash
# Pruebas unitarias (JVM)
./gradlew test

# Pruebas E2E instrumentadas (requiere emulador o dispositivo conectado)
./gradlew connectedDebugAndroidTest
```

Los reportes HTML generados quedan en `feature-*/build/reports/tests/` y `app/build/reports/androidTests/connected/`.

### Reporte de defectos

Los defectos detectados durante la ejecución de pruebas se reportan como _issues_ en el repositorio con la etiqueta `bug` y la HU afectada (`hu01`, `hu02`, …), siguiendo el procedimiento descrito en la [estrategia de pruebas](Estrategia-de-Pruebas#9-gestión-de-defectos).

| Id  | Descripción                                   | HU  | Severidad | Estado | Issue |
| --- | --------------------------------------------- | --- | --------- | ------ | ----- |
| —   | Sin defectos abiertos al cierre del Sprint 1. | —   | —         | —      | —     |

---

## APK

- **Descarga directa:** [vinilos-sprint1-debug.apk](https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/download/v1.0.0-sprint1/vinilos-sprint1-debug.apk)
- **Página del release:** <https://github.com/Sergio-UniAndes/MISW4203-vinilos/releases/tag/v1.0.0-sprint1>
- **versionName:** `1.0.0-sprint1`
- **Backend esperado:** `http://10.0.2.2:3000/` (emulador). Para dispositivo físico hay que recompilar con la IP LAN.

> APK firmado con la _debug keystore_ universal. Habilita "Instalar apps de fuentes desconocidas" en tu dispositivo Android antes de instalar.

### Cómo ejecutarlo en un emulador (Android Studio)

1. **Levanta el backend** en otra terminal (ver [README §3](https://github.com/Sergio-UniAndes/MISW4203-vinilos#3-levantar-el-backend-microservicio)) y comprueba que responde:

   ```bash
   curl http://localhost:3000/albums | head -c 200
   ```

2. **Crea/abre un emulador**: en Android Studio → **Tools → Device Manager** → si no tienes uno, **Create Device** → Pixel 8 + System Image **API 34** (Android 14). Pulsa el botón ▶️ junto al AVD para arrancarlo.

3. **Verifica que `adb` lo ve**:

   ```bash
   adb devices
   ```

   Debe listar algo como `emulator-5554   device`.

4. **Instala el APK** descargado del release:

   ```bash
   adb install -r ~/Downloads/vinilos-sprint1-debug.apk
   ```

   > Alternativa sin terminal: arrastra el archivo `.apk` directamente sobre la ventana del emulador y Android Studio lo instala.

5. **Abre la app** desde el cajón de aplicaciones del emulador (icono **Vinilos**), o lánzala con:

   ```bash
   adb shell am start -n com.misw4203.vinilos/.app.MainActivity
   ```

6. Selecciona un rol (**Visitor** o **Collector**), pulsa **Get Started** y deberías ver el catálogo cargado desde el backend local.

> Si el catálogo aparece vacío: confirma que el backend sigue arriba en `localhost:3000` y que el emulador tiene red (el icono de Wi-Fi en la barra de estado del emulador no debe estar tachado).

---

## Burndown Chart

**Periodo del sprint:** 13/04/2026 (lun) – 26/04/2026 (dom)
**Duración:** 10 días hábiles
**Capacidad comprometida:** 5 puntos (HU01 = 2, HU02 = 3)

### Datos diarios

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

### Gráfica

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

### Análisis

- **La línea real se mantuvo por encima de la ideal durante todo el sprint** — patrón clásico de "late finish": el trabajo se cerró concentrado en los últimos días en lugar de quemarse uniformemente.
- **Sin scope creep**: la línea real nunca subió, lo que indica que no se añadieron puntos a mitad de sprint.
- **Cierre justo en plazo**: HU02 quedó en verde el último día hábil (D10), sin colchón. Si HU02 se hubiese atrasado un día, se incumple el sprint.
- **Lección para Sprint 2**: con 10 puntos comprometidos (HU03 + HU04 + HU07) y la misma duración, conviene quemar al menos una HU pequeña (HU03 o HU04) en la primera semana para no replicar el patrón concentrado al final.

---

## Retrospectiva Inception

[Enlace Retrospectiva Inception](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQBquhJ3JMeqRaToEpHA3KvvAYI8H0KPZfnHXRjmYDyxg6E)

---

## Evidencia de reuniones

| Semana   | Fecha      | Participantes | Enlace / Descripción                                                                                                                 |
| -------- | ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Semana 3 | DD/MM/YYYY | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQDiDa0F6uvqRa0duvXLLvh7AXG7D4sGN00rofFc6OqU788) |
| Semana 4 | DD/MM/YYYY | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQD8Ux9jDLlAQqHqOs791xtzAaYM0Sn2q2cgoN55TPDiLVo) |
