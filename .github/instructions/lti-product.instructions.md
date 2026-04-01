---
applyTo: "**"
---

# Reglas del Proyecto LTI — AI4Devs Máster

## Contexto del Ejercicio

Este workspace corresponde al ejercicio del módulo 5 del máster AI4Devs (Seniors, 2026).
El estudiante actúa como **Product Manager y Business Analyst** para el producto LTI.

## Convenciones del Documento de Salida

- El archivo principal de entrega se llama `UserStories-FSF.md` y debe ubicarse en la carpeta `LTI-FSF/`
- El archivo de prompts se llama `prompts.md` y debe ubicarse también en `LTI-FSF/`
- Idioma: **español** para toda la documentación
- Todos los IDs de User Stories siguen el patrón `US-XX` (ej: US-01, US-02...)
- Todos los tickets siguen el patrón `TICKET-XX` (ej: TICKET-01, TICKET-02...)

## Reglas de Calidad

1. Toda User Story DEBE cumplir los 6 criterios INVEST
2. Toda User Story DEBE tener al menos 2 escenarios BDD (happy path + error)
3. Todo Ticket de trabajo DEBE incluir estimación Fibonacci y equipo asignado
4. El Backlog DEBE estar ordenado con metodología explícita (MoSCoW o similar)
5. El Backlog DEBE incluir mínimo 10 User Stories (el ejercicio pide mínimo 2, pero para ser representativo del sistema LTI se requieren más)

## Roles Disponibles en LTI

Los personajes que pueden aparecer como sujetos de User Stories son:
- **Reclutador**: usuario principal del ATS, gestiona pipelines
- **Hiring Manager**: aprueba candidatos, da feedback
- **Candidato**: aplica a ofertas, recibe comunicaciones
- **Admin HR**: configura el sistema, gestiona permisos
- **Entrevistador**: completa scorecards post-entrevista

## Estructura de Carpetas Esperada

```
LTI-FSF/
├── UserStories-FSF.md    ← Documento principal de entrega
└── prompts.md            ← Registro de prompts usados
```
