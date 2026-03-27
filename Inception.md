<h1 data-heading="Inception (Sprint 0)">Inception (Sprint 0)</h1>
<p><strong>Duración:</strong> Semanas 1 y 2<br>
<strong>Objetivo:</strong> Definir backlog, estimar esfuerzo y diseñar UX/UI de las 8 historias de usuario del MVP.</p>
<hr>
<h2 data-heading="Franja de reunión del equipo">Franja de reunión del equipo</h2>
<p><strong>Día:</strong> Lunes<br>
<strong>Horario:</strong> HH:MM – HH:MM (hora Colombia, GMT-5)<br>
<strong>Canal/Plataforma:</strong> <em>ej. Google Meet / Discord</em></p>
<hr>
<h2 data-heading="Reglas de trabajo y contrato de equipo">Reglas de trabajo y contrato de equipo</h2>
<ol>
<li>Todos los miembros deben estar disponibles en la franja de los lunes sin excepción.</li>
<li>Las decisiones técnicas se toman por consenso; en caso de empate decide el rol de Tech Lead rotativo.</li>
<li>Todo código debe pasar revisión de al menos un compañero antes del merge (Pull Request).</li>
<li>Los commits siguen la convención: <code>feat:</code>, <code>fix:</code>, <code>test:</code>, <code>docs:</code>, <code>chore:</code>.</li>
<li>Ningún integrante hace push directo a <code>develop</code> ni a <code>main</code>/<code>releases</code>.</li>
<li>Los issues deben actualizarse en el tablero a medida que avanza el trabajo.</li>
<li>Si un integrante tiene un bloqueo, debe comunicarlo antes de 24 horas al equipo.</li>
<li>Las retrospectivas son espacios seguros — se habla de procesos, no de personas.</li>
</ol>
<blockquote>
<p><em>Firma implícita al hacer el primer commit en el repositorio.</em></p>
</blockquote>
<hr>
<h2 data-heading="Evidencia de reuniones">Evidencia de reuniones</h2>

Semana | Fecha | Participantes | Enlace / Descripción
-- | -- | -- | --
Semana 1 | DD/MM/YYYY | Todos | Acta / video / captura
Semana 2 | DD/MM/YYYY | Todos | Acta / video / captura

# Inception (Sprint 0)

**Duración:** Semanas 1 y 2
**Objetivo:** Definir backlog, estimar esfuerzo y diseñar UX/UI de las 8 historias de usuario del MVP.

---

## Franja de reunión del equipo

**Día:** Lunes
**Horario:** HH:MM – HH:MM (hora Colombia, GMT-5)
**Canal/Plataforma:** _ej. Google Meet / Discord_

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

| Semana | Fecha | Participantes | Enlace / Descripción |
|---|---|---|---|
| Semana 1 | DD/MM/YYYY | Todos | _Acta / video / captura_ |
| Semana 2 | DD/MM/YYYY | Todos | _Acta / video / captura_ |

---

## Backlog de producto

### Historias de usuario seleccionadas para el MVP

| Id | Nombre | Rol | Puntos | Sprint |
|---|---|---|---|---|
| HU01 | Consultar catálogo de álbumes | Visitante | _ | Sprint 1 |
| HU02 | Consultar detalle de un álbum | Visitante | _ | Sprint 1 |
| HU03 | Consultar listado de artistas | Visitante | _ | Sprint 2 |
| HU04 | Consultar detalle de un artista | Visitante | _ | Sprint 2 |
| HU07 | Crear un álbum | Coleccionista | _ | Sprint 2 |
| HU05 | Consultar listado de coleccionistas | Visitante | _ | Sprint 3 |
| HU08 | Asociar tracks con un álbum | Coleccionista | _ | Sprint 3 |
| HU09 | Comentar un álbum | Coleccionista | _ | Sprint 3 |

> **Escala de estimación sugerida (Fibonacci):** 1 · 2 · 3 · 5 · 8 · 13

---

## Listado de tareas por historia de usuario

### HU01 — Consultar catálogo de álbumes
- [ ] Diseño UI: pantalla lista de álbumes
- [ ] Implementar llamada GET `/albums` a la API REST
- [ ] Implementar RecyclerView con cards de álbum
- [ ] Pruebas Espresso: listar álbumes
- [ ] Integración y PR

### HU02 — Consultar detalle de un álbum
- [ ] Diseño UI: pantalla detalle de álbum
- [ ] Implementar llamada GET `/albums/{id}`
- [ ] Implementar Fragment de detalle
- [ ] Pruebas Espresso: navegar al detalle
- [ ] Integración y PR

### HU03 — Consultar listado de artistas
- [ ] Diseño UI: pantalla lista de artistas
- [ ] Implementar llamada GET `/musicians` y `/bands`
- [ ] Implementar RecyclerView con cards de artista
- [ ] Pruebas Espresso: listar artistas
- [ ] Integración y PR

### HU04 — Consultar detalle de un artista
- [ ] Diseño UI: pantalla detalle de artista
- [ ] Implementar llamada GET `/musicians/{id}` o `/bands/{id}`
- [ ] Implementar Fragment de detalle de artista
- [ ] Pruebas Espresso: navegar al detalle
- [ ] Integración y PR

### HU05 — Consultar listado de coleccionistas
- [ ] Diseño UI: pantalla lista de coleccionistas
- [ ] Implementar llamada GET `/collectors`
- [ ] Implementar RecyclerView con cards de coleccionista
- [ ] Pruebas Espresso: listar coleccionistas
- [ ] Integración y PR

### HU07 — Crear un álbum
- [ ] Diseño UI: pantalla formulario nuevo álbum
- [ ] Implementar llamada POST `/albums`
- [ ] Validaciones de formulario
- [ ] Pruebas Espresso: crear álbum exitoso y con error
- [ ] Integración y PR

### HU08 — Asociar tracks con un álbum
- [ ] Diseño UI: pantalla agregar track
- [ ] Implementar llamada POST `/albums/{id}/tracks`
- [ ] Validaciones de formulario
- [ ] Pruebas Espresso: asociar track
- [ ] Integración y PR

### HU09 — Comentar un álbum
- [ ] Diseño UI: sección de comentarios en detalle de álbum
- [ ] Implementar llamada POST `/albums/{id}/comments`
- [ ] Validaciones (rating, comentario)
- [ ] Pruebas Espresso: agregar comentario
- [ ] Integración y PR

---

## Diseño UX/UI

**Herramienta utilizada:** _Figma / Adobe XD / Marvel_
**Enlace al prototipo navegable:** [[Ver prototipo](https://github.com/Sergio-UniAndes/MISW4203-vinilos/wiki/_URL_)](_URL_)

### Pantallas diseñadas

| Pantalla | Historia(s) relacionada(s) |
|---|---|
| Home / navegación principal | Todas |
| Lista de álbumes | HU01 |
| Detalle de álbum | HU02, HU09 |
| Lista de artistas | HU03 |
| Detalle de artista | HU04 |
| Lista de coleccionistas | HU05 |
| Formulario nuevo álbum | HU07 |
| Formulario nuevo track | HU08 |