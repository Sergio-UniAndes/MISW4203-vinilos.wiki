# Sprint 1

**Duración:** Semanas 3 y 4
**Historias de usuario:** HU01, HU02
**Acumulado al cierre:** 2 HU

---

## Objetivo del sprint

Implementar la navegación base de la app y las pantallas de consulta del catálogo de álbumes, tanto el listado como el detalle individual.

---

## Historias de usuario

| Id   | Nombre                        | Puntos | Responsable |
| ---- | ----------------------------- | ------ | ----------- |
| HU01 | Consultar catálogo de álbumes | \_     | \_          |
| HU02 | Consultar detalle de un álbum | \_     | \_          |

---

## Diseño arquitectónico

### Diagrama de Paquetes

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/package_diagram.png)

#### Módulos

- `app` — entry point, DI manual, `NavHost`.
- `feature-auth` — selección de rol (andamiaje para HUs futuras).
- `feature-home` — HU01 con capas `ui`/`domain`/`data`.
- `core` — `navigation`, `ui`, `utils` (sesión + permisos).
- Microservicio HTTP externo, consumido desde `feature-home.data`.

#### Decisiones relevantes

- **Modularización por feature**: cada HU aísla su propio Gradle module.
- **MVVM + UDF**: ViewModel expone `StateFlow<UiState>` y `SharedFlow<UiEffect>`.
- **Clean Architecture por feature** (`ui → domain ← data`): la interfaz del repositorio vive en `domain`, la implementación en `data`.
- **DTO + Mapper** en `data`: aísla cambios de backend.
- **Red sin librerías externas**: `HttpURLConnection` + `org.json`, aislado tras la interfaz del repositorio.
- **DI manual** (`AppContainer`): sin Hilt/Koin; migrar es mecánico cuando crezca.
- **Sesión y permisos en `core:utils`**: `SessionRepository` in-memory (no persiste) + `PermissionsPolicy` consumido por la UI vía banderas — nunca hardcodear permisos.
- **Navegación desacoplada**: `core:navigation.AppRoute` con constantes; el grafo se arma en `app`.

#### Limitaciones

- `SaveSessionUseCase` en `core:utils` no se usa (redundante con `SelectRoleUseCase`).
- `RemoteHomeRepository` devuelve lista vacía ante error, sin propagar estado.
- Sin tests unitarios aún.

### Diagrama de Componentes

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/component_diagram.png)

#### Componentes

- `MainActivity + NavHost` (Activity)
- `AuthScreen`, `HomeScreen` (Views Composable)
- `AuthViewModel`, `HomeViewModel`
- `SessionRepository`, `HomeRepository`, `PermissionsPolicy`
- `RemoteHomeRepository` (Service Adapter HTTP)
- `Albums Microservice` (REST externo)

Las aristas llevan la interfaz/método que atraviesan (p. ej. `observeItems()`, `HTTP GET /albums`).

#### Decisiones relevantes

- **Una `MainActivity` + `NavHost`, sin Fragments**: cada ruta es un Composable.
- **View ↔ ViewModel por Flow**: `uiState` (StateFlow) + `effects` (SharedFlow), separados para evitar reenvíos tras recomposición.
- **Repository: interfaz en `domain`, implementación en `data`**: permite fakes para tests y migrar transporte sin tocar `ui`.
- **Service Adapter explícito** (`RemoteHomeRepository`): implementa el contrato y adapta HTTP+JSON al dominio; usa `HttpURLConnection` + `AlbumMapper`.
- **`SessionRepository` como única fuente de verdad**: `AuthViewModel` y `HomeViewModel` hablan con el mismo componente (evita estado duplicado).
- **`PermissionsPolicy` desacoplada**: autorización separada del almacenamiento de sesión; prepara HU07–HU09.
- **`AppContainer` es composition root**: no participa en tiempo de ejecución, se omite del diagrama para no saturar.

#### Flujos

- **HU01**: `HomeScreen` ← `HomeViewModel` → `HomeRepository` → `RemoteHomeRepository` → `GET /albums` → mapea a `HomeItem`.
- **Selección de rol**: `AuthScreen` → `AuthViewModel.onRoleSelectedAndContinue()` → `SessionRepository.saveRole()` → consulta `PermissionsPolicy` → emite `NavigateHome`.

#### Limitaciones

- `RemoteHomeRepository` absorbe errores devolviendo lista vacía (falta estado `Error`).
- `SaveSessionUseCase` existe pero no se usa (redundante con `SelectRoleUseCase`).
- Sin tests unitarios aún.

### Diagramas de Clases

#### Feature Auth

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/class_diagram_feature_auth.png)

Clases

- **feature-auth** (verde): `AuthViewModel`, `AuthUiState`, `AuthUiEffect`, `SelectRoleUseCase`.
- **core:utils** (contexto): `SessionRepository` `«interface»`, `UserRole` `«enum»`.

Decisiones relevantes

- **Un use case por operación**: solo `SelectRoleUseCase`, depende de la interfaz (no de la impl), testeable con fake.
- **Estado vs. efecto**: `AuthUiState` lleva `selectedRole`, `isSubmitting`, `canContinue` (derivada); `AuthUiEffect` es `sealed interface` con `NavigateHome` para eventos one-shot.
- **`UserRole` compartido**: `AuthUiState` agrega directamente el enum del dominio — un solo vocabulario entre capas.
- **Contrato completo de `SessionRepository`**: se muestran sus 3 operaciones aunque auth solo use `saveRole()`, para dejar clara la responsabilidad compartida con `feature-home`.

#### HU01 Feature Feature Home

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/class_diagram_feature_home.png)

Clases

- **ui** (naranja): `HomeViewModel`, `HomeUiState`, `HomeUiEffect`, `HomeFilter`, `HomeTab`.
- **domain** (naranja): `HomeRepository` `«interface»`, `HomeItem`, `ObserveHomeItemsUseCase`.
- **data** (naranja): `RemoteHomeRepository`, `AlbumDto`.
- **core:utils** (contexto): `ObserveSessionUseCase`, `ClearSessionUseCase`, `UserSession`, `RolePermissions`.

Decisiones relevantes

- **Clean Architecture**: `RemoteHomeRepository ..|> HomeRepository`; `ui` solo habla con use cases. Permite fake/caché/Retrofit sin tocar `ui` ni `domain`.
- **DTO ↔ dominio separados**: `AlbumDto` (campos nullables, espejo del JSON) vs `HomeItem` (listo para UI). Cambios de backend solo afectan al mapper.
- **Estado reconstruible**: `HomeUiState` guarda crudo + derivados (`filteredItems`, `featuredItem`, `permissions`) como `get()` — sin estado duplicado, seguro ante recomposición.
- **Enums tipados**: `HomeFilter` y `HomeTab` llevan `label: String` para centralizar etiquetas de UI.
- **Sesión vía use cases**: `HomeViewModel` inyecta `ObserveSessionUseCase` / `ClearSessionUseCase`, no `SessionRepository`. La UI consume `permissions.canCreate/canEdit/canDelete`, preparado para HU07–HU09.
- **Agregaciones dibujadas solo con multiplicidad ≠ 1**: `HomeUiState ◇── UserSession` (0..1) y `◇── HomeItem` (0..n). El resto queda implícito en los atributos.

---

## Estrategia de pruebas

_Describir qué se va a probar, con qué herramienta (Espresso), en qué dispositivos/APIs de Android y bajo qué criterios de aceptación._

---

## Artefactos de prueba

### Inventario de pruebas

| Id   | Historia | Tipo     | Descripción                                           | Resultado |
| ---- | -------- | -------- | ----------------------------------------------------- | --------- |
| TC01 | HU01     | Espresso | Verificar que la lista de álbumes carga correctamente | \_        |
| TC02 | HU01     | Espresso | Verificar mensaje cuando no hay álbumes               | \_        |
| TC03 | HU02     | Espresso | Navegar al detalle desde la lista                     | \_        |
| TC04 | HU02     | Espresso | Verificar datos del detalle del álbum                 | \_        |

### Script / Casos de prueba en Espresso

_Enlace a los archivos de prueba en el repositorio o descripción de los casos._

### Reporte de defectos

| Id  | Descripción | Severidad | Estado |
| --- | ----------- | --------- | ------ |
| —   | —           | —         | —      |

---

## APK

_Enlace al APK generado para este sprint._

---

## Retrospectiva

**¿Qué salió bien?**

_Completar al cierre del sprint._

**¿Qué se puede mejorar?**

_Completar al cierre del sprint._

**Acciones para el próximo sprint:**

_Completar al cierre del sprint._

---

## Evidencia de reunión

| Fecha      | Participantes | Enlace / Descripción |
| ---------- | ------------- | -------------------- |
| DD/MM/YYYY | Todos         | \_                   |
