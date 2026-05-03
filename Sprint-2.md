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

---

## Evidencia de reuniones

| Semana   | Fecha      | Participantes | Enlace / Descripción                                                                                                                 |
| -------- | ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Semana 5 | 01/05/2026 | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQAd8HgXdtLhRIyYy08X0YZmAbsuwPM1yB6EgdY1A831Mqc) |
| Semana 6 | DD/MM/YYYY | Todos         | [Video]()                                                                                                                            |
