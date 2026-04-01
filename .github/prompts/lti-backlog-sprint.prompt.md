---
description: "Desencadena el proceso completo de generación del backlog de LTI para el ejercicio del máster AI4Devs. Genera User Stories, Backlog priorizado y Tickets de trabajo usando el agente lti-product-manager como orquestador."
name: "LTI Backlog Sprint"
agent: "lti-product-manager"
argument-hint: "Opcional: 'completo' para todo el ejercicio, o especifica un módulo de LTI"
---

# Ejecutar Ejercicio LTI — Backlog Completo

Activa el agente **LTI Product Manager** para ejecutar el ejercicio completo del módulo 5 del máster AI4Devs.

## Contexto

Soy estudiante del máster AI4Devs y debo entregar:
1. **User Stories** (mínimo 10, cubrir todos los módulos del PRD)
2. **Product Backlog priorizado** con metodología explícita
3. **Tickets de trabajo** para la US de mayor prioridad (con estimación Fibonacci)
4. **Registro de prompts** utilizados con análisis de efectividad

## Documentos Disponibles

- **PRD fuente**: [docs/LTI-PRD.md](../docs/LTI-PRD.md)
- **Instrucciones**: [docs/Instrucciones-ejercicio.md](../docs/Instrucciones-ejercicio.md)
- **Metodología US**: [docs/Gestion-producto-User-Stories.md](../docs/Gestion-producto-User-Stories.md)
- **Metodología Tickets**: [docs/Tickets-trabajo.md](../docs/Tickets-trabajo.md)

## Entregables Esperados

Genera los siguientes archivos:

### `LTI-FSF/UserStories-FSF.md`

Con esta estructura:
1. Épicas del Producto (tabla de los 8 módulos)
2. User Stories completas (US-01 a US-NN), usando la skill `lti-exercise` como referencia de plantillas
3. Product Backlog Priorizado (tabla + justificación MoSCoW)
4. Tickets de Trabajo para la US de mayor prioridad
5. Resumen de estimación total del sprint

### `LTI-FSF/prompts.md`

Con:
- Los prompts usados en cada fase
- Cuál fue el más efectivo y por qué
- Conclusiones sobre el uso de IA para generación de backlogs

## Instrucción de Ejecución

Procede en este orden:
1. Lee el PRD completo
2. Usa el subagente `lti-user-story-writer` para generar las User Stories
3. Usa el subagente `lti-backlog-prioritizer` para ordenar el backlog
4. Usa el subagente `lti-ticket-generator` para la US de mayor prioridad
5. Compila todo en `LTI-FSF/UserStories-FSF.md`
6. Crea `LTI-FSF/prompts.md` con el registro de prompts

**Comienza ahora. Notifica cuando cada fase esté completa antes de pasar a la siguiente.**
