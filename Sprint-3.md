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

_Incluir diagrama de componentes final, cambios respecto al Sprint 2 y decisiones de diseño relevantes._

---

## Estrategia de pruebas

_Describir la estrategia completa: pruebas funcionales (Espresso), reconocimiento aleatorio (Monkey), exploración sistemática, accesibilidad y regresión sobre todas las HU anteriores._

---

## Artefactos de prueba

### Inventario de pruebas

| Id   | Historia | Tipo     | Descripción                                                  | Resultado |
| ---- | -------- | -------- | ------------------------------------------------------------ | --------- |
| TC11 | HU05     | Espresso | Verificar que la lista de coleccionistas carga correctamente | \_        |
| TC12 | HU05     | Espresso | Verificar datos mostrados por coleccionista                  | \_        |
| TC13 | HU08     | Espresso | Asociar un track válido a un álbum                           | \_        |
| TC14 | HU08     | Espresso | Validar errores en formulario de track                       | \_        |
| TC15 | HU09     | Espresso | Agregar un comentario con rating a un álbum                  | \_        |
| TC16 | HU09     | Espresso | Verificar que el comentario aparece en el detalle            | \_        |

### Script / Casos de prueba en Espresso

_Enlace a los archivos de prueba en el repositorio._

### Pruebas de reconocimiento aleatorio (Monkey)

_Resultados de la ejecución de Android Monkey: número de eventos, crashes encontrados, logs._

### Pruebas de exploración sistemática

_Resultados de exploración manual o con herramienta (ej. Firebase Test Lab): flujos cubiertos, hallazgos._

### Revisión de accesibilidad

_Resultados del análisis con Accessibility Scanner: elementos sin content description, contraste de colores, tamaños de toque._

### Reporte de defectos

| Id  | Descripción | Severidad | Estado |
| --- | ----------- | --------- | ------ |
| —   | —           | —         | —      |

### Análisis de desempeño

_Resultados finales de profiling: comparativa entre sprints, tiempos de carga, uso de memoria y consumo de batería._

---

## APK

_Enlace al APK final del MVP._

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
| Semana 8 | DD/MM/YYYY | Todos         | [Link video]()                                                                                                                                     |
