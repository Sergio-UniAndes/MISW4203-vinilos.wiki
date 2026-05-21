# Accesibilidad

Página dedicada a las pruebas de accesibilidad ejecutadas en el Sprint 3 y a las mejoras aplicadas a partir de sus hallazgos.

---

## Grabación previa a las mejoras

Recorrido completo de la app ejecutado con **Google Accessibility Scanner** (modo _Record_) y **TalkBack** activo, **antes** de aplicar las correcciones de accesibilidad.

https://github.com/user-attachments/assets/7b1891d2-b0c3-40da-9285-a98977eca4e6

https://github.com/user-attachments/assets/f9c8f665-54dc-497c-887e-2690eba8bb56

---

## Prueba ejecutada

- **Herramienta:** Google Accessibility Scanner (modo _Record_) + Google TalkBack.
- **Dispositivo:** Pixel 10 Pro (AVD, API 35).
- **Fecha de ejecución:** 2026-05-19.
- **Resultados crudos:** carpeta [`results_Vinilos_2026-05-19-00_40_53/`](../tree/main/results_Vinilos_2026-05-19-00_40_53) del repositorio — 64 capturas `screenN.png` con sus respectivos `reportN.txt`.
- **Flujo recorrido (en orden):**
  1. Pantalla de autenticación.
  2. Home como _Visitor_: listado de álbumes → filtros → detalle de álbum.
  3. Listado de artistas → detalle → búsqueda.
  4. Listado de coleccionistas → búsqueda.
  5. Volver a auth e ingresar como _Collector_, repitiendo el mismo flujo.
  6. _Collector_: añadir track a un álbum, comentar un álbum, crear un álbum nuevo.

> Nota: el Accessibility Scanner no deduplica entre frames de la misma grabación. Los hallazgos del mismo elemento aparecen una vez por captura en la que es visible, por eso los reportes brutos contienen muchas repeticiones.

---

## Análisis de hallazgos

Tras consolidar las 64 capturas y agrupar duplicados, se identificaron **7 categorías únicas** de hallazgos.

| Categoría                             | Componente afectado                                                                                                                                                                                                                                                 | Tipo de prueba      | Severidad | Estado                                     |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --------- | ------------------------------------------ |
| `Item descriptions` duplicadas        | Icono lupa del `TopAppBar` + icono lupa interno del `SearchBar` (ambos `contentDescription = "Search"`)                                                                                                                                                             | Screen reader       | Media     | ✅ Corregido                               |
| `Item descriptions` duplicadas        | Botones _Edit_ / _Delete_ idénticos en cada tarjeta de álbum del grid (`MiniActionPill`), y `FeaturedAlbumCard` / `AlbumTileCard` con click sin `onClickLabel` propio                                                                                               | Screen reader       | Media     | ✅ Corregido                               |
| `Touch target` < 48dp                 | Selector de _rating_ (1–5) del composer de comentarios — 28dp                                                                                                                                                                                                       | Tamaño de toque     | Alta      | ✅ Corregido                               |
| `Text contrast` < 4.5:1               | Chips de género/sello en el formulario _Create Album_ (defaults de M3 sobre paleta oscura), botones deshabilitados del MVP (_Create Album_, _Post Comment_, _Add Track_) y elementos de la pantalla _Auth_ ("HI-FIDELITY AUDIO EXPERIENCE", _Get Started_ disabled) | Contraste           | Media     | ✅ Corregido                               |
| `Item label` faltante                 | Elementos sin label en `BottomNavigationBar`, `VinilosFilterChip`, `MiniActionPill`, FAB _Add Album_, back button de _Create Album_ e icono 📅 del DatePicker                                                                                                       | Screen reader       | Media     | ✅ Corregido                               |
| `Unexposed Text` (OCR sobre portadas) | Texto pintado dentro de imágenes de portada de álbumes y artistas ("Buscando América", "SALSA", "ROCK", "Rubén Blades…", etc.)                                                                                                                                      | Screen reader / OCR | Baja      | ❌ No remediable en código (ver más abajo) |
| `Image contrast`                      | Imagen de portada del artista contra fondo oscuro (ratio 1.17)                                                                                                                                                                                                      | Contraste           | Baja      | ❌ No remediable en código                 |

---

## Mejoras aplicadas

Los fixes se concentraron en `core:ui` (componentes compartidos) y en las pantallas de `feature-home` / `feature-auth`. Sin cambios de arquitectura; se preservaron MVVM + Clean Architecture + Repository–Service–Adapter.

| Fix                                                                             | Archivo(s)                                                                          | Detalle                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Renombrar la lupa del TopAppBar                                                 | `VinilosChrome.kt`                                                                  | `contentDescription = "Open search"` para diferenciarla del icono interno del `SearchBar` (cuyo texto ya queda decorativo con `contentDescription = null`).                                                                                                                                                                                                                              |
| `Role.Tab` + `onClickLabel` en bottom nav y filter chips                        | `VinilosChrome.kt`                                                                  | Cada item del `BottomNavigationBar` se anuncia como pestaña con su estado `selected`. Los `VinilosFilterChip` exponen `Role.Tab` + `selected` + tamaño mínimo de 48dp.                                                                                                                                                                                                                   |
| `Role.Button` + `onClickLabel` con contexto por álbum / artista / coleccionista | `HomeScreen.kt`, `ArtistsScreen.kt`, `CollectorsScreen.kt`, `ArtistDetailScreen.kt` | Los `MiniActionPill` se anuncian como `"Edit album: <título>"` / `"Delete album: <título>"`. `FeaturedAlbumCard` y `AlbumTileCard` reciben `"Open album: <título> by <artista>"`. Las _list items_ de artistas y coleccionistas reciben `"Open artist: <nombre>"` / `"Open collector: <nombre>, <n> vinyls"`. Así cada elemento es semánticamente único aunque visualmente repita texto. |
| _Touch target_ del rating selector a 48dp                                       | `AlbumDetailScreen.kt`                                                              | Cada estrella pasa de 28dp a 48dp. Click con `role = Role.RadioButton` + `onClickLabel = "Rate $n out of 5"`. La fila se reorganiza en `Column` (label arriba, botones con `Arrangement.SpaceBetween` debajo) para que las 5 piezas a 48dp quepan sin overflow.                                                                                                                          |
| `CommentRow` como nodo único para TalkBack                                      | `AlbumDetailScreen.kt`                                                              | `semantics(mergeDescendants = true)` con descripción combinada `"Comment, <r> out of 5 stars: <descripción>"`, en lugar de leer rating y texto como nodos separados.                                                                                                                                                                                                                     |
| `MiniActionPill` rectangular y con texto centrado                               | `HomeScreen.kt`                                                                     | `RoundedCornerShape(14.dp)` (en vez de 999, que combinado con `heightIn(min = 48.dp)` los hacía ver circulares) + `Row(verticalAlignment = Alignment.CenterVertically)` con padding horizontal de 16dp para centrar el label "Edit"/"Delete".                                                                                                                                            |
| Paleta accesible en los `FilterChip` de _Create Album_                          | `CreateAlbumScreen.kt`                                                              | `FilterChipDefaults.filterChipColors` con `onPrimary/primary` cuando seleccionado y `onSurface/surfaceContainerHigh` cuando no, en vez de los defaults morado-sobre-morado de M3 que daban ratios 1.0–1.3.                                                                                                                                                                               |
| Paleta accesible en botones deshabilitados                                      | `CreateAlbumScreen.kt`, `AlbumDetailScreen.kt`                                      | Botones `Create Album`, `Post Comment` y `Add Track` reciben `disabledContainerColor = surfaceContainerHigh` y `disabledContentColor = onSurfaceVariant` (ratio ~6.4:1) en vez del default de M3 (~1.0:1). Adicionalmente, el `Text("Create Album")` queda sin `color` propio para que el `LocalContentColor` del `Button` fluya correctamente entre estados.                            |
| `Cancel` del AddTrackDialog sin color hard-codeado                              | `AlbumDetailScreen.kt`                                                              | Se elimina el `color = onSurfaceVariant` propio del `Text` para que `TextButton` aplique sus colores `enabled`/`disabled` por defecto.                                                                                                                                                                                                                                                   |
| _Auth_: `HI-FIDELITY AUDIO EXPERIENCE` legible                                  | `AuthScreen.kt`                                                                     | El label decorativo pasa de `onBackground.copy(alpha = 0.34f)` (ratio ~1:1 contra el `radialGradient` del fondo) a `onSurfaceVariant` sólido (ratio ≥6:1).                                                                                                                                                                                                                               |
| _Auth_: botón `Get Started` deshabilitado legible                               | `AuthScreen.kt`                                                                     | El gradiente morado oscuro del estado disabled se sustituye por `SolidColor(surfaceContainerHigh)` y el contentColor pasa de `onSurfaceVariant` a `onSurface`, llevando el ratio de ~1.8:1 a ~10:1.                                                                                                                                                                                      |
| Back button de _Create Album_ accesible                                         | `CreateAlbumScreen.kt`                                                              | El `Surface` con flecha pasa de un click pelado a 48dp + `clickable(role = Role.Button, onClickLabel = "Back")` + Icon centrado en un `Box(fillMaxSize)` interno.                                                                                                                                                                                                                        |
| Trailing icon 📅 del DatePicker con role accesible                              | `CreateAlbumScreen.kt`                                                              | `clickable(role = Role.Button, onClickLabel = "Open date picker")` para que TalkBack lo anuncie como botón y describa la acción.                                                                                                                                                                                                                                                         |
| `Mark <nombre> as favorite` en hero cards                                       | `AlbumDetailScreen.kt`, `ArtistDetailScreen.kt`                                     | `contentDescription` del icono `Favorite` enriquecido con el nombre del recurso. Tamaño del touch target a 48dp.                                                                                                                                                                                                                                                                         |
| FAB _+ Add Album_ accesible                                                     | `HomeScreen.kt`                                                                     | `Role.Button` + `onClickLabel = "Add new album"` + `sizeIn(minHeight = 48.dp)`.                                                                                                                                                                                                                                                                                                          |

> **Patrón aplicado:** para elementos clickables se prefiere `Modifier.clickable(role = …, onClickLabel = …)` (API idiomática de Compose, integrada con el `mergeDescendants` automático del `clickable`) sobre `Modifier.semantics(mergeDescendants = true) { contentDescription = … }` separado. La estructura visible (`Text` con `text`) queda intacta y los matchers `onNodeWithText` de los tests E2E siguen resolviendo los nodos; el lector de pantalla recibe el rol y la descripción de acción desde el propio `clickable`.

---

## Verificación de no-regresión

| Suite                                     | Antes del fix | Después del fix |
| ----------------------------------------- | ------------: | --------------: |
| `./gradlew test` (JVM)                    |       171/171 |     **171/171** |
| `:app:connectedDebugAndroidTest`          |         21/21 |       **21/21** |
| `:feature-home:connectedDebugAndroidTest` |         13/13 |       **13/13** |
| **Total automatizado**                    |   **205/205** |     **205/205** |

Cero regresiones funcionales y cero regresiones de pruebas. Funcionalmente la app se comporta idéntica: los cambios son de semántica de accesibilidad, _content description_ y tamaños mínimos de toque.

---

## Hallazgos no remediables en código

Algunos hallazgos del scanner no se corrigieron de forma intencional. Se documentan para trazabilidad:

| Hallazgo                                                                                                                                     | Por qué no se corrigió                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Unexposed Text` detectado mediante OCR sobre "Buscando América", "SALSA", "ROCK", "Rubén Blades y Seis del Solar", "Poeta del pueblo", etc. | El scanner aplica reconocimiento óptico de caracteres (OCR) sobre el texto **pintado dentro** del asset gráfico de la portada del álbum/artista que entrega el microservicio. No es un nodo Compose: es un mapa de bits servido por el backend. Solucionarlo requeriría re-renderizar todas las portadas o mantener un catálogo paralelo de descripciones; queda fuera del alcance del MVP. |
| `Image contrast` 1.17 entre la imagen del artista y el fondo                                                                                 | Mismo motivo: la imagen de origen es oscura. Forzar contraste implicaría aplicar un filtro/overlay artístico que no aporta al contenido — la portada ya está descrita textualmente por su `contentDescription` (`artist.name`), que es la información relevante para el screen reader.                                                                                                      |
| `Item label` sobre el strip vertical de 6×144 px al borde derecho de la fila de filter chips                                                 | Es un chip parcialmente clipeado por la `LazyRow` con `horizontalScroll`. Es affordance intencional ("hay más al deslizar"). El chip completo sí tiene label cuando el usuario hace scroll; el clip parcial no es accionable.                                                                                                                                                               |
| `Text contrast` 1.27–1.29 reportado por OCR sobre algunos chips ya corregidos                                                                | Falso positivo del análisis de píxeles del scanner. La paleta real es `onSurfaceVariant = #B8B4C4` sobre `surfaceContainerHigh = #2A2A2A`, ratio efectivo **6.4:1**. El scanner está midiendo bordes con antialiasing contra el background global `#131313`; verificado manualmente con un selector de color.                                                                               |
| Elementos "fantasma" dentro de la barra de estado (sobre el reloj/notch en algunas capturas)                                                 | Son elementos del sistema operativo que entran en el frame de captura pero no son parte del árbol Compose de la app. No son accionables ni controlables por el cliente.                                                                                                                                                                                                                     |

---

## Grabación posterior a las mejoras

Recorrido equivalente al inicial, ejecutado con **Accessibility Scanner** y **TalkBack** activo **después** de aplicar las correcciones — para evidenciar que los hallazgos remediables ya no se reportan y que TalkBack anuncia los nombres y roles correctos.

> _Pendiente embeber video._
