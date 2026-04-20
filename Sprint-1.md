# Sprint 1

**Duración:** Semanas 3 y 4
**Historias de usuario:** HU01, HU02
**Acumulado al cierre:** 2 HU

---

## Objetivo del sprint

Implementar la navegación base de la app y las pantallas de consulta del catálogo de álbumes, tanto el listado como el detalle individual.

---

## Historias de usuario

| Id   | Nombre                        | Puntos | Responsable  |
| ---- | ----------------------------- | ------ | ------------ |
| HU01 | Consultar catálogo de álbumes | 2      | Ítalo Cufiño |
| HU02 | Consultar detalle de un álbum | 3      | \_           |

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

#### HU01 Feature Feature Home

![](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/images/class_diagram_feature_home.png)

<u>Clases</u>

- **ui** (naranja): `HomeViewModel`, `HomeUiState`, `HomeUiEffect`, `HomeFilter`, `HomeTab`.
- **domain** (naranja): `HomeRepository` `«interface»`, `HomeItem`, `ObserveHomeItemsUseCase`.
- **data** (naranja): `RemoteHomeRepository`, `AlbumDto`.
- **core:utils** (contexto): `ObserveSessionUseCase`, `ClearSessionUseCase`, `UserSession`, `RolePermissions`.

<u>Decisiones relevantes</u>

- **Clean Architecture**: `RemoteHomeRepository ..|> HomeRepository`; `ui` solo habla con use cases. Permite fake/caché/Retrofit sin tocar `ui` ni `domain`.
- **DTO ↔ dominio separados**: `AlbumDto` (campos nullables, espejo del JSON) vs `HomeItem` (listo para UI). Cambios de backend solo afectan al mapper.
- **Estado reconstruible**: `HomeUiState` guarda crudo + derivados (`filteredItems`, `featuredItem`, `permissions`) como `get()` — sin estado duplicado, seguro ante recomposición.
- **Enums tipados**: `HomeFilter` y `HomeTab` llevan `label: String` para centralizar etiquetas de UI.
- **Sesión vía use cases**: `HomeViewModel` inyecta `ObserveSessionUseCase` / `ClearSessionUseCase`, no `SessionRepository`. La UI consume `permissions.canCreate/canEdit/canDelete`, preparado para HU07–HU09.
- **Agregaciones dibujadas solo con multiplicidad ≠ 1**: `HomeUiState ◇── UserSession` (0..1) y `◇── HomeItem` (0..n). El resto queda implícito en los atributos.

---

## Estrategia de pruebas

- [[Estrategia de Pruebas|Estrategia-de-Pruebas]]

---

## Artefactos de prueba

### Inventario de pruebas

El inventario incluye pruebas unitarias (JVM) sobre `ViewModel` y casos de uso, y pruebas E2E instrumentadas sobre el flujo completo de la aplicación (combinación de Espresso + Compose UI Test, ejecutadas sobre emulador/dispositivo Android).

| Id   | Historia            | Tipo         | Ubicación                                                                                         | Descripción                                                                                                                                         | Estado      |
| ---- | ------------------- | ------------ | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| TC01 | HU01                | E2E          | `app/src/androidTest/.../AuthHomeFlowTest#authScreen_displaysMainOptions`                         | Al abrir la app se muestra la pantalla de selección de rol con las opciones _Visitor_, _Collector_ y el botón _Get Started_.                        | ✅ Pasa     |
| TC02 | HU01                | E2E          | `app/src/androidTest/.../AuthHomeFlowTest#selectingVisitor_navigatesToHome`                       | Al seleccionar el rol _Visitor_ y continuar, la app navega a la pantalla principal _Vinilos_ con el catálogo de álbumes visible.                    | ✅ Pasa     |
| TC03 | HU01                | E2E          | `app/src/androidTest/.../AuthHomeFlowTest#homeBackButton_returnsToAuth`                           | Desde la pantalla de catálogo, al pulsar el botón de retroceso (_Back_), la app regresa a la selección de rol.                                      | ✅ Pasa     |
| TC04 | HU01                | Unitaria JVM | `feature-home/src/test/.../HomeViewModelTest#initialState_usesSessionAndItems`                    | El estado inicial del `HomeViewModel` carga sesión + ítems, con filtro _Recently Added_ y _featured item_ del año más reciente.                     | ✅ Pasa     |
| TC05 | HU01                | Unitaria JVM | `feature-home/src/test/.../HomeViewModelTest#onFilterSelected_appliesGenreFilter`                 | Al seleccionar un filtro de género (_Rock_), el estado expone solo los álbumes de ese género, ordenados por año descendente.                        | ✅ Pasa     |
| TC06 | HU01                | Unitaria JVM | `feature-home/src/test/.../HomeViewModelTest#onTabSelected_updatesSelectedTab`                    | Al cambiar la pestaña inferior (_Albums_ → _Artists_), el estado refleja la pestaña seleccionada.                                                   | ✅ Pasa     |
| TC07 | HU01                | Unitaria JVM | `feature-home/src/test/.../HomeViewModelTest#onChangeProfile_clearsSessionAndEmitsNavigateAuth`   | Al salir del perfil desde la pantalla principal, la sesión se limpia y se emite el efecto `NavigateAuth`.                                           | ✅ Pasa     |
| TC08 | HU01 (precondición) | Unitaria JVM | `feature-auth/src/test/.../AuthViewModelTest#onGetStarted_withRole_savesRoleAndEmitsNavigateHome` | Al confirmar un rol desde la pantalla de autenticación, se persiste en la sesión y se emite `NavigateHome` (precondición para acceder al catálogo). | ✅ Pasa     |
| TC09 | HU02                | E2E          | _(pendiente)_                                                                                     | Desde el listado de álbumes, al tocar un álbum la app navega a la pantalla de detalle correspondiente.                                              | ⏳ Planeado |
| TC10 | HU02                | E2E          | _(pendiente)_                                                                                     | La pantalla de detalle muestra nombre, portada, género, año de lanzamiento, descripción y sello discográfico del álbum seleccionado.                | ⏳ Planeado |
| TC11 | HU02                | E2E          | _(pendiente)_                                                                                     | Desde la pantalla de detalle, el botón de retroceso regresa al listado de álbumes manteniendo el estado (filtro seleccionado).                      | ⏳ Planeado |
| TC12 | HU02                | Unitaria JVM | _(pendiente)_                                                                                     | `AlbumDetailViewModel` expone el estado del álbum consultado a partir del id recibido por navegación.                                               | ⏳ Planeado |

**Estados posibles:**

- ✅ **Pasa**: implementado y en verde en la última ejecución.
- ❌ **Falla**: implementado pero con resultado fallido — debe haber un _issue_ asociado.
- ⏳ **Planeado**: definido en el inventario, pendiente de implementación en el sprint actual.
- ⏸️ **Bloqueado**: no se puede ejecutar por una dependencia externa (backend caído, HU predecesora incompleta, etc.).

### Script / Casos de prueba en Espresso

Los scripts de prueba automatizados están versionados en el repositorio:

- **E2E instrumentadas** (`:app`): [`app/src/androidTest/kotlin/com/misw4203/vinilos/app/AuthHomeFlowTest.kt`](../blob/main/app/src/androidTest/kotlin/com/misw4203/vinilos/app/AuthHomeFlowTest.kt) — cubre TC01, TC02 y TC03.
- **Unitarias de `feature-home`**: [`feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/ui/HomeViewModelTest.kt`](../blob/main/feature-home/src/test/kotlin/com/misw4203/vinilos/feature/home/ui/HomeViewModelTest.kt) — cubre TC04, TC05, TC06 y TC07.
- **Unitarias de `feature-auth`**: [`feature-auth/src/test/kotlin/com/misw4203/vinilos/feature/auth/ui/AuthViewModelTest.kt`](../blob/main/feature-auth/src/test/kotlin/com/misw4203/vinilos/feature/auth/ui/AuthViewModelTest.kt) — cubre TC08.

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

| Id  | Descripción                                    | HU  | Severidad | Estado | Issue |
| --- | ---------------------------------------------- | --- | --------- | ------ | ----- |
| —   | Sin defectos abiertos al corte de la semana 3. | —   | —         | —      | —     |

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

## Evidencia de reuniones

| Semana   | Fecha      | Participantes | Enlace / Descripción                                                                                                                 |
| -------- | ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Semana 3 | DD/MM/YYYY | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQDiDa0F6uvqRa0duvXLLvh7AXG7D4sGN00rofFc6OqU788) |
