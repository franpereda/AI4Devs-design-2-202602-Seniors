---
name: lti-exercise
description: "Skill de metodología ágil para el ejercicio LTI. Contiene plantillas INVEST, criterios de aceptación BDD (Given/When/Then), plantilla de User Story, plantilla de Ticket de trabajo con estimación Fibonacci, y conocimiento del PRD de LTI. Úsala cuando generes User Stories, Backlog o Tickets de trabajo para LTI."
argument-hint: "Tarea a realizar: generar user stories, priorizar backlog, crear tickets..."
user-invocable: true
---

# Skill: LTI Exercise — Metodología Ágil

## Propósito
Esta skill contiene todas las reglas, plantillas y criterios de calidad para generar la documentación ágil del ejercicio LTI del máster AI4Devs.

## Contexto del Proyecto
- **Producto**: LTI — Applicant Tracking System de nueva generación
- **PRD fuente**: [LTI-PRD.md](../../docs/LTI-PRD.md)
- **Documentación metodológica**: [Gestion-producto-User-Stories.md](../../docs/Gestion-producto-User-Stories.md), [Historias-usuarios.md](../../docs/Historias-usuarios.md), [Tickets-trabajo.md](../../docs/Tickets-trabajo.md)
- **Output esperado**: Carpeta `LTI-FSF/` con archivos `UserStories-FSF.md` y `prompts.md`

---

## Plantilla de User Story

```markdown
## US-[NÚMERO]: [Título descriptivo]

**Épica**: [Módulo/Épica al que pertenece]
**Prioridad**: [Alta / Media / Baja]
**Estimación**: [Fibonacci: 1, 2, 3, 5, 8, 13, 21] puntos de historia

### Historia

> Como **[tipo de usuario]**,
> quiero **[acción o funcionalidad]**
> para **[beneficio o valor obtenido]**

### Criterios INVEST

| Criterio | ¿Cumple? | Observación |
|----------|----------|-------------|
| Independent (Independiente) | ✅/⚠️ | |
| Negotiable (Negociable) | ✅/⚠️ | |
| Valuable (Valiosa) | ✅/⚠️ | |
| Estimable (Estimable) | ✅/⚠️ | |
| Small (Pequeña) | ✅/⚠️ | |
| Testable (Testeable) | ✅/⚠️ | |

### Criterios de Aceptación (BDD — Gherkin)

**Escenario 1: [Happy path]**
```gherkin
Given [precondición o estado inicial]
When [acción que realiza el usuario]
Then [resultado esperado]
```

**Escenario 2: [Caso alternativo / error]**
```gherkin
Given [precondición]
When [acción que desencadena el error]
Then [resultado esperado del sistema ante el error]
```

**Escenario 3: [Edge case]**
```gherkin
Given [precondición de borde]
When [acción límite]
Then [resultado esperado]
```

### Notas técnicas
[Restricciones, dependencias, contexto arquitectural relevante]

### Tareas de desarrollo (alto nivel)
- [ ] [Tarea de desarrollo 1]
- [ ] [Tarea de desarrollo 2]
```

---

## Plantilla de Ticket de Trabajo

```markdown
## TICKET-[NÚMERO]: [Título claro y conciso]

**Tipo**: [Feature / Bug / Tarea Técnica / Spike]
**User Story relacionada**: US-[NÚMERO]
**Épica**: [Nombre de la épica]
**Prioridad**: [Alta / Media / Baja]
**Estimación**: [Fibonacci] puntos de historia
**Talla**: [XS / S / M / L / XL]

### Descripción

**Propósito**: [Por qué es necesaria esta tarea y qué problema resuelve]

**Detalles específicos**: [Información técnica, restricciones, condiciones]

### Criterios de Aceptación

- [ ] [Condición 1 que debe cumplirse]
- [ ] [Condición 2 que debe cumplirse]
- [ ] [Condición 3 — prueba de validación]

### Definición de Hecho (DoD)
- [ ] Código implementado y revisado
- [ ] Tests unitarios escritos y pasando (cobertura >80%)
- [ ] Tests de integración passing
- [ ] Documentación técnica actualizada
- [ ] Revisión de PR aprobada por al menos 1 compañero

### Asignación
**Equipo**: [Frontend / Backend / IA/ML / QA / DevOps / Full-stack]

### Etiquetas
[Área técnica], [Sprint], [Módulo LTI]

### Notas y Comentarios
[Información adicional relevante para el equipo técnico]

### Historial de Cambios
- [Fecha]: Creado
```

---

## Escala de Puntos Fibonacci

| Puntos | Significado | Tiempo estimado (referencia) |
|--------|-------------|------------------------------|
| 1 | Trivial — cambio mínimo, sin incertidumbre | < 2 horas |
| 2 | Pequeño — bien definido, bajo riesgo | 2–4 horas |
| 3 | Moderado — algo de complejidad | Medio día |
| 5 | Mediano — requiere análisis y coordinación | 1–2 días |
| 8 | Grande — complejo o con incertidumbre significativa | 2–4 días |
| 13 | Muy grande — debe dividirse en stories más pequeñas | > 4 días |
| 21 | Epic — demasiado grande, dividir obligatoriamente | Sprint completo |

---

## Checklist INVEST (aplicar a cada User Story)

Antes de dar por ready una US, verificar:

1. **I — Independent**: ¿Puede desarrollarse sin requerir otra US simultánea?
2. **N — Negotiable**: ¿El equipo puede discutir el "cómo" sin cambiar el "qué"?
3. **V — Valuable**: ¿Entrega valor directo al usuario o al negocio?
4. **E — Estimable**: ¿El equipo puede estimar el esfuerzo con confianza?
5. **S — Small**: ¿Cabe en un sprint de 2 semanas (≤ 8 puntos idealmente)?
6. **T — Testable**: ¿Tienen criterios de aceptación concretos y verificables?

---

## Criterios de Priorización del Backlog (MoSCoW + Valor/Esfuerzo)

Metodología combinada:

### MoSCoW
- **Must Have**: Funcionalidad crítica para el MVP — sin ella el producto no funciona
- **Should Have**: Importante pero no bloqueante para el lanzamiento
- **Could Have**: Mejora deseable si hay capacidad
- **Won't Have (now)**: Descartado para este ciclo

### Matriz Valor/Esfuerzo
Priorizar elementos con **alto valor y bajo esfuerzo** primero (quick wins).
Secundariamente, los de **alto valor y alto esfuerzo** (proyectos estratégicos).

---

## Módulos LTI y sus Épicas

Los 8 módulos del PRD mapean directamente a épicas del backlog:

| Módulo | Épica | Prioridad MVP |
|--------|-------|---------------|
| Módulo 1 — Job Management | EPIC-01: Gestión de Ofertas | Must Have |
| Módulo 2 — Candidate Management | EPIC-02: Gestión de Candidatos | Must Have |
| Módulo 3 — Pipeline Management | EPIC-03: Pipeline y Workflow | Must Have |
| Módulo 4 — AI Screening | EPIC-04: Screening con IA | Must Have (diferenciador) |
| Módulo 5 — Team Collaboration | EPIC-05: Colaboración en Tiempo Real | Should Have |
| Módulo 6 — Interview Management | EPIC-06: Gestión de Entrevistas | Should Have |
| Módulo 7 — Automation & Comms | EPIC-07: Automatización y Comunicaciones | Could Have |
| Módulo 8 — Analytics | EPIC-08: Analytics e Insights | Could Have |

---

## Procedimiento de Generación

### Paso 1: Leer el PRD
Leer [LTI-PRD.md](../../docs/LTI-PRD.md) para extraer las funcionalidades de cada módulo.

### Paso 2: Generar User Stories
Para cada módulo, generar mínimo 1-2 User Stories siguiendo la plantilla de esta skill.
Aplicar el checklist INVEST a cada una antes de considerarla completa.

### Paso 3: Construir el Backlog Priorizado
Ordenar las User Stories usando MoSCoW + Valor/Esfuerzo.
Incluir tabla resumen con todas las US, su épica, prioridad y estimación.

### Paso 4: Generar Tickets de Trabajo para la US seleccionada
Descomponer la US elegida en tickets técnicos atómicos.
Estimar cada ticket con Fibonacci.
Asignar equipo responsable.

### Paso 5: Registrar Prompts
Documentar en `prompts.md` los prompts usados con valoración de efectividad.
