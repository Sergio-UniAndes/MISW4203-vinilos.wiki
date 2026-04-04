<html><head></head><body><h1>Inception (Sprint 0)</h1>
<p><strong>Duración:</strong> Semanas 1 y 2
<strong>Objetivo:</strong> Definir backlog, estimar esfuerzo y diseñar UX/UI de las 8 historias de usuario del MVP.</p>
<hr>
<h2>Franja de reunión del equipo</h2>

| Campo      | Detalle                              |
| ---------- | ------------------------------------ |
| Día        | Martes y Sabado                      |
| Horario    | 21:00 – 22:00 (hora Colombia, GMT-5) |
| Plataforma | Zoom                                 |

---

## Reglas de trabajo y contrato de equipo

1. Todos los miembros deben estar disponibles en la franja de los lunes sin excepción.
2. Las decisiones técnicas se toman por consenso; en caso de empate decide el rol de Tech Lead rotativo.
3. Todo código debe pasar revisión de al menos un compañero antes del merge (Pull Request).
4. Los commits siguen la convención: `feat:`, `fix:`, `test:`, `docs:`, `chore:`.
5. Ningún integrante hace push directo a `develop` ni a `main`/`releases`.
6. Los issues deben actualizarse en el tablero a medida que avanza el trabajo.
7. Si un integrante tiene un bloqueo, debe comunicarlo antes de 24 horas al equipo.
8. Las retrospectivas son espacios seguros — se habla de procesos, no de personas.

> _Firma implícita al hacer el primer commit en el repositorio._

---

## Evidencia de reuniones

| Semana   | Fecha      | Participantes | Enlace / Descripción                                                                                                                          |
| -------- | ---------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Semana 1 | 27/03/2026 | Todos         | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/s_ruizp23_uniandes_edu_co/IQDYZpbwWmc2RqEpKQt4EClVAf3VZ0gYWg3AU-RHX3I0VQM?e=RouEcG) |
| Semana 2 | DD/MM/YYYY | Todos         | _Acta / video / captura_                                                                                                                      |

---

## Backlog de producto

### Historias de usuario seleccionadas para el MVP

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

> **Escala de estimación (Fibonacci):** 1 · 2 · 3 · 5 · 8 · 13

---

## Listado de tareas por historia de usuario

### HU01 — Consultar catálogo de álbumes

- [ ] Diseño UI: pantalla lista de álbumes
- [ ] Implementar llamada `GET /albums` a la API REST
- [ ] Implementar RecyclerView con cards de álbum
- [ ] Pruebas Espresso: listar álbumes
- [ ] Integración y PR

### HU02 — Consultar detalle de un álbum

- [ ] Diseño UI: pantalla detalle de álbum
- [ ] Implementar llamada `GET /albums/{id}`
- [ ] Implementar Fragment de detalle
- [ ] Pruebas Espresso: navegar al detalle
- [ ] Integración y PR

### HU03 — Consultar listado de artistas

- [ ] Diseño UI: pantalla lista de artistas
- [ ] Implementar llamada `GET /musicians` y `GET /bands`
- [ ] Implementar RecyclerView con cards de artista
- [ ] Pruebas Espresso: listar artistas
- [ ] Integración y PR

### HU04 — Consultar detalle de un artista

- [ ] Diseño UI: pantalla detalle de artista
- [ ] Implementar llamada `GET /musicians/{id}` o `GET /bands/{id}`
- [ ] Implementar Fragment de detalle de artista
- [ ] Pruebas Espresso: navegar al detalle
- [ ] Integración y PR

### HU05 — Consultar listado de coleccionistas

- [ ] Diseño UI: pantalla lista de coleccionistas
- [ ] Implementar llamada `GET /collectors`
- [ ] Implementar RecyclerView con cards de coleccionista
- [ ] Pruebas Espresso: listar coleccionistas
- [ ] Integración y PR

### HU07 — Crear un álbum

- [ ] Diseño UI: pantalla formulario nuevo álbum
- [ ] Implementar llamada `POST /albums`
- [ ] Validaciones de formulario
- [ ] Pruebas Espresso: crear álbum exitoso y con error
- [ ] Integración y PR

### HU08 — Asociar tracks con un álbum

- [ ] Diseño UI: pantalla agregar track
- [ ] Implementar llamada `POST /albums/{id}/tracks`
- [ ] Validaciones de formulario
- [ ] Pruebas Espresso: asociar track
- [ ] Integración y PR

### HU09 — Comentar un álbum

- [ ] Diseño UI: sección de comentarios en detalle de álbum
- [ ] Implementar llamada `POST /albums/{id}/comments`
- [ ] Validaciones (rating, comentario)
- [ ] Pruebas Espresso: agregar comentario
- [ ] Integración y PR

---

## Diseño UX/UI

| Campo                       | Detalle                                                                        |
| --------------------------- | ------------------------------------------------------------------------------ |
| Herramienta                 | _Figma / Adobe XD / Marvel_                                                    |
| Prototipo navegable Sergio  | [Ver prototipo 1](https://stitch.withgoogle.com/projects/9783787180103864604)  |
| Prototipo navegable Italo   | [Ver prototipo 2 **FINAL**](https://stitch.withgoogle.com/projects/13049344339032971858) |
| Prototipo navegable Juan    | [Ver prototipo 3](https://stitch.withgoogle.com/projects/2730579428676429314)  |
| Prototipo navegable Nicolas | [Ver prototipo 4](https://stitch.withgoogle.com/projects/14868414411332843306) |

### Pantallas diseñadas

| Pantalla                    | Historia(s) relacionada(s) |
| --------------------------- | -------------------------- |
| Home / navegación principal | Todas                      |
| Lista de álbumes            | HU01                       |
| Detalle de álbum            | HU02, HU09                 |
| Lista de artistas           | HU03                       |
| Detalle de artista          | HU04                       |
| Lista de coleccionistas     | HU05                       |
| Formulario nuevo álbum      | HU07                       |
| Formulario nuevo track      | HU08                       |
