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

Se ejecutó **Android Lint** en dos frentes complementarios:

1. **IDE Inspections** (Android Studio → _Analyze → Inspect Code_) sobre el código de producción. Reporte HTML versionado en [`inspection-results/index.html`](../inspection-results/index.html). Resumen previo: 791 warnings + 422 weak warnings; 28 corresponden estrictamente a Android Lint (1 Correctness + 27 Performance), el resto son estilo/docs (KDoc faltantes, formato, naming).
2. **`./gradlew :app:lintDebug :feature-home:lintDebug`** (Android Lint integrado al build, evalúa contra `minSdk`/`targetSdk` y dependencias). Reporte previo: **18 errores + 14 warnings**.

A continuación el detalle de lo corregido. Los hallazgos de bajo valor (KDoc, formato, naming, suggested upgrades de Compose BOM/AGP) se dejan fuera de scope del sprint para evitar churn y regresiones cross-cutting.

### Performance & Correctness

| Hallazgo (regla Lint)                                                                               | Cant. | Solución                                                                                                                                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------- | :---: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NewApi** (`java.time.*` requiere API 26, `minSdk` = 24)                                           |  18   | Activar **core library desugaring** en `app` y `feature-home` (`isCoreLibraryDesugaringEnabled = true` + `coreLibraryDesugaring(libs.desugar.jdk.libs)`). Resuelve crashes potenciales en Android 7.0/7.1 (`AlbumDetailScreen`, `CreateAlbumScreen`, `CreateAlbumFormValidation`). |
| **SyntheticAccessor** (extensiones `private` top-level usadas dentro de la clase del mismo archivo) |  24   | Extraer las 4 extensiones JSON comunes a un archivo único `data/remote/JsonExtensions.kt` con visibilidad `internal`. Elimina synthetic accessors generados por el compilador y la duplicación entre `HttpHomeService` y `HttpArtistsService`.                                     |
| **LogConditional** (`Log.d` siempre evaluado)                                                       |   2   | Eliminar dos `Log.d` de depuración del flujo `createAlbum`. Los `Log.e` se conservan (eventos de error son legítimos en producción).                                                                                                                                               |
| **UnusedResources** (`Theme.Vinilos`)                                                               |   1   | Eliminar el style del `themes.xml`. El Manifest ya usa `@android:style/Theme.Material.Light.NoActionBar` directamente.                                                                                                                                                             |
| **ComposableLambdaParameterNaming** (`artistsContent` debería llamarse `content`)                   |   1   | Renombrar parámetro y actualizar el call site en `VinilosApp.kt`. Convención de Compose para trailing-lambda.                                                                                                                                                                      |

### Build hygiene (calidad del módulo Gradle)

| Hallazgo                                                         | Cant. | Solución                                                                                                                                                                                              |
| ---------------------------------------------------------------- | :---: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **UseTomlInstead** (dependencias inline en lugar del catálogo)   |  11   | Mover todas las dependencias de test/runtime a `gradle/libs.versions.toml` (`junit-jvm`, `kotlinx-coroutines-test`, `robolectric`, `mockwebserver`, `org.json`, `androidx.test.*`, `material`, etc.). |
| **GradleDependency** (`androidx.test:core 1.5.0` desactualizada) |   1   | Subir a `1.7.0`.                                                                                                                                                                                      |
| **SimilarGradleDependency** (dos refs a `junit:junit` distintas) |   6   | Eliminar el alias `junit` 4.12 del catálogo; queda solo `junit-jvm` 4.13.2.                                                                                                                           |

### Limpieza menor de código

- **Imports no usados** en `HttpHomeService.kt` (`android.net.Uri`, `java.io.InputStream`) y `HomeViewModel.kt` (`kotlinx.coroutines.flow.update`).

### Resultado

| Métrica                                      |  Antes | Después |
| -------------------------------------------- | -----: | ------: |
| `./gradlew :feature-home:lintDebug` errores  | **18** |   **0** |
| `./gradlew :feature-home:lintDebug` warnings |     14 |       1 |
| `./gradlew :app:lintDebug` errores           |      0 |   **0** |
| `./gradlew :app:lintDebug` warnings          |      — |      50 |

Los 50 warnings restantes en `:app` son sugerencias `GradleDependency` / `AndroidGradlePluginVersion` (Compose BOM, AGP, Navigation tienen versiones más nuevas) + 1 `MissingApplicationIcon` + 1 `OldTargetApi`. Se mantienen versiones probadas para no inducir regresiones de Compose o navegación; el ícono se dejará para Sprint 3.

### Verificación de no-regresión

- **JVM**: `./gradlew test*UnitTest` — 90/90 verdes.
- **E2E**: `./gradlew :app:connectedDebugAndroidTest` (Pixel_10_Pro AVD) — 14/14 verdes.

---

## Estrategia de pruebas

- [[Estrategia de Pruebas|Estrategia-de-Pruebas]]

---

## Artefactos de prueba

### Inventario de pruebas

| Id   | Historia | Tipo     | Descripción                                            | Resultado |
| ---- | -------- | -------- | ------------------------------------------------------ | --------- |
| TC05 | HU03     | Espresso | Verificar que la lista de artistas carga correctamente | \_        |
| TC06 | HU03     | Espresso | Verificar que se muestran músicos y bandas             | \_        |
| TC07 | HU04     | Espresso | Navegar al detalle de un artista                       | \_        |
| TC08 | HU04     | Espresso | Verificar datos del detalle del artista                | \_        |
| TC09 | HU07     | Espresso | Crear un álbum con datos válidos                       | \_        |
| TC10 | HU07     | Espresso | Validar errores en formulario vacío                    | \_        |

### Script / Casos de prueba en Espresso

_Enlace a los archivos de prueba en el repositorio o descripción de los casos._

### Reporte de defectos

| Id  | Descripción | Severidad | Estado |
| --- | ----------- | --------- | ------ |
| —   | —           | —         | —      |

### Análisis de desempeño

_Resultados de profiling: tiempo de carga de listas, uso de memoria, llamadas a la API (tiempos de respuesta)._

---

## APK

_Enlace al APK generado para este sprint._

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
| Semana 6 | DD/MM/YYYY | Todos         | Pendiente                                                                                                                            |
