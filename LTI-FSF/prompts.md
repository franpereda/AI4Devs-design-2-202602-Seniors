# Registro de Prompts — Ejercicio LTI Backlog
### AI4Devs Máster Seniors 2026 | Autor: FSF

---

## Índice

1. [Prompts utilizados en el proceso](#1-prompts-utilizados-en-el-proceso)
2. [Análisis de efectividad](#2-análisis-de-efectividad)
3. [Conclusiones sobre el uso de IA](#3-conclusiones-sobre-el-uso-de-ia)

---

## 1. Prompts Utilizados en el Proceso

### Prompt 1 — Generación inicial de User Stories (Exploración sin contexto)

**Fase**: Generación de User Stories  
**Resultado**: ⭐⭐⭐ (3/5) — Funcional pero genérico

```
Genera 5 user stories para un sistema ATS (Applicant Tracking System) 
usando el formato estándar "Como [usuario], quiero [acción] para [beneficio]". 
Incluye criterios de aceptación para cada una.
```

**Evaluación**: Generó historias correctas en formato pero demasiado genéricas. 
Las historias no capturaban los diferenciadores específicos de LTI (scoring semántico explicable, 
colaboración en tiempo real) y los criterios de aceptación eran demasiado superficiales.

---

### Prompt 2 — Generación de User Stories con contexto del PRD (Contextualizado)

**Fase**: Generación de User Stories  
**Resultado**: ⭐⭐⭐⭐⭐ (5/5) — **El prompt más efectivo de esta fase**

```
Actúa como Business Analyst senior especializado en HR Tech y sistemas SaaS B2B.

Dado el siguiente PRD del producto LTI (Applicant Tracking System):
[CONTEXTO DEL PRD — Módulos 1 al 4 con funcionalidades y diferenciadores]

Tu tarea:
1. Genera 8 User Stories distribuidas entre los módulos del PRD
2. Para cada historia usa el formato: "Como [rol de usuario del PRD], quiero [funcionalidad específica del módulo], para [beneficio medible citado en el PRD]"
3. Aplica los criterios INVEST a cada historia y justifica brevemente cada criterio
4. Para cada historia escribe 3 criterios de aceptación en formato BDD Given/When/Then: un happy path, un caso de error, y un edge case que un QA experimentado consideraría
5. Marca con 🚀 las historias que corresponden a los diferenciadores clave marcados en el PRD
6. Estima cada historia con la escala Fibonacci (1, 2, 3, 5, 8, 13) justificando la estimación

Roles de usuario disponibles: Reclutador, Hiring Manager, Candidato, Admin HR, Entrevistador
```

**Por qué fue efectivo**: 
- El rol explícito ("Business Analyst senior en HR Tech") estableció el marco de expertise correcto
- Citar los roles del PRD evitó que la IA inventara personas nuevas
- Pedir que el beneficio citara métricas del PRD (23h screening, >55 NPS) ancló las historias al modelo de negocio real
- La instrucción de marcar diferenciadores (🚀) generó consciencia sobre qué historias tenían mayor impacto estratégico
- Pedir justificación de cada criterio INVEST forzó a la IA a razonar sobre cada historia en lugar de marcar todo como ✅

---

### Prompt 3 — Priorización del Backlog (Metodología explícita)

**Fase**: Construcción del Product Backlog  
**Resultado**: ⭐⭐⭐⭐ (4/5) — Muy bueno; la justificación podría ser más profunda

```
Actúa como Product Owner con experiencia en startups SaaS B2B de HR Tech en etapa early-stage (Series A).

Dado el siguiente conjunto de User Stories para el producto LTI:
[LISTA DE 12 US CON IDs, TÍTULOS Y ESTIMACIONES]

Y dado el contexto de negocio del PRD:
- Target: empresas mid-market (200-5.000 empleados), 50+ contrataciones/año
- Early adopters: scale-ups tecnológicas Series B-D
- KPIs objetivo: time-to-hire <26 días (-40%), screening time <4h (-83%), NPS >55
- Diferenciadores clave del PRD: scoring semántico explicable (IA), colaboración en tiempo real, no-code automation

Prioriza el backlog usando:
1. Clasificación MoSCoW justificando cada categoría desde el modelo de negocio (no desde la complejidad técnica)
2. Ordenación dentro de cada categoría por ratio Valor/Esfuerzo (asigna valor 1-10 basado en impacto en KPIs del PRD)
3. Agrupa las historias por sprint estimado (asume velocidad de 20-25 SP por sprint de 2 semanas)
4. Incluye una sección de "Decisiones estratégicas destacadas" con 4-5 bullets que expliquen las decisiones de priorización más relevantes
5. Considera las dependencias entre historias (ej: no puedes tener scoring IA sin candidatos en el sistema)

Formato de salida: tabla markdown con columnas Posición, ID, Título, Épica, MoSCoW, Valor, Esfuerzo, Ratio, Sprint Est.
```

**Por qué fue efectivo**:
- Especificar el perfil del PO ("Serie A, HR Tech") evitó que priorizara desde una perspectiva enterprise demasiado conservadora
- Incluir los KPIs del PRD como criterio de valor ancló la priorización en el negocio, no en la preferencia técnica
- La instrucción explícita "no desde la complejidad técnica" evitó el sesgo habitual de subir las historias más sencillas independientemente de su valor
- Pedir "Decisiones estratégicas destacadas" generó el razonamiento explícito que hace el backlog auditable y justificable ante stakeholders

---

### Prompt 4 — Generación de Tickets de Trabajo (Ingeniería técnica con contexto de arquitectura)

**Fase**: Descomposición técnica en tickets  
**Resultado**: ⭐⭐⭐⭐⭐ (5/5) — **El prompt más efectivo de todo el ejercicio**

```
Actúa como Tech Lead con experiencia en sistemas SaaS multi-tenant y arquitecturas con componentes de IA/ML.

Dada la siguiente User Story de LTI:
[US-07 COMPLETA — incluyendo historia, criterios INVEST y criterios de aceptación BDD]

Y dado el modelo de datos del PRD (entidades: Application, Candidate, JobPosting, AIScore, WorkflowRule):
[EXTRACTO DEL DIAGRAMA ER DEL PRD]

Y la arquitectura de alto nivel del PRD (AWS, Kafka, Pinecone, PostgreSQL):
[EXTRACTO DE LA SECCIÓN 6 DEL PRD]

Tu tarea:
1. Descompón la User Story en tickets técnicos atómicos (cada uno realizable por una persona en < 4 días)
2. Para cada ticket incluye: tipo (Feature/Tarea Técnica/Spike/Bug), equipo (Backend/Frontend/IA-ML/QA/DevOps), estimación Fibonacci justificada, dependencias entre tickets
3. Identifica el camino crítico del conjunto de tickets
4. Al menos 1 ticket debe ser un Spike si hay incertidumbre técnica significativa
5. Al menos 1 ticket de testing/QA independiente
6. Los criterios de aceptación de cada ticket deben ser técnicos, específicos y verificables (no "funciona correctamente" sino "retorna HTTP 200 con payload X")
7. Incluye en las notas técnicas las referencias explícitas al modelo de datos del PRD cuando aplique

Regla: si la suma total de puntos de los tickets supera en >50% la estimación original de la US, justifica la diferencia.
```

**Por qué fue el más efectivo**:
- Proporcionar el extracto del modelo de datos del PRD generó tickets que referenciaban las entidades reales (AIScore, Application) en lugar de abstracciones genéricas
- Incluir la arquitectura tecnológica (Pinecone, Kafka) generó tickets técnicamente coherentes con las decisiones de diseño ya tomadas
- La instrucción "criterios de aceptación técnicos y específicos" fue la diferencia entre tickets accionables y tickets vagos
- Pedir el Spike explícitamente evitó que la IA asumiera que todo era conocido — el TICKET-01 identificó una decisión arquitectural real que necesita investigación previa
- La regla final sobre la diferencia de puntos forzó a documentar y justificar el detalle técnico adicional que emerge en el sprint planning

---

### Prompt 5 — Refinamiento de criterios de aceptación BDD (Iterativo)

**Fase**: Mejora de la calidad de User Stories  
**Resultado**: ⭐⭐⭐⭐ (4/5)

```
Revisa los criterios de aceptación de la siguiente User Story de LTI y mejóralos:

[US actual con sus criterios]

Criterios de evaluación para la mejora:
1. ¿Cada escenario tiene claramente definido el Given (precondición), When (acción) y Then (resultado verificable)?
2. ¿El happy path cubre el 80% de los casos de uso reales?
3. ¿El escenario de error cubre el fallo más probable en producción?
4. ¿El edge case es algo que un QA experimentado en HR Tech consideraría relevante?
5. ¿Los Then son lo suficientemente específicos para guiar el testing automatizado?

Genera criterios de aceptación mejorados. Para cada mejora, explica qué problema resolvía el criterio original 
y cómo el nuevo criterio lo soluciona.
```

**Por qué fue efectivo**:
- El checklist de 5 preguntas generó una auto-evaluación estructurada antes de mejorar
- Especificar el dominio "QA experimentado en HR Tech" generó edge cases más relevantes que un QA genérico
- Pedir explicación de cada mejora creó razonamiento explícito que facilita el refinamiento del equipo

---

### Prompt 6 — Validación INVEST de una User Story (Control de calidad)

**Fase**: Validación de calidad  
**Resultado**: ⭐⭐⭐ (3/5) — Útil para detectar problemas, menos para resolverlos

```
Evalúa la siguiente User Story contra los 6 criterios INVEST (Independent, Negotiable, 
Valuable, Estimable, Small, Testable). 

Para cada criterio:
1. Indica si cumple (✅), cumple con advertencia (⚠️) o no cumple (❌)
2. Explica brevemente el motivo (máx 1 frase)
3. Si no cumple, sugiere cómo reescribir la historia para que lo cumpla

User Story a evaluar:
[TEXTO DE LA USER STORY]
```

**Por qué fue útil pero no sobresaliente**: 
El prompt generó evaluaciones correctas pero las sugerencias de mejora tendían a ser conservadoras. Fue más útil como herramienta de detección de problemas que de resolución.

---

## 2. Análisis de Efectividad

### Ranking de prompts por efectividad

| Posición | Prompt | Fase | Puntuación | Factor clave de efectividad |
|----------|--------|------|------------|----------------------------|
| 🥇 1º | Prompt 4 — Tickets con arquitectura | Tickets | 5/5 | Contexto técnico del PRD incluido explícitamente |
| 🥇 1º | Prompt 2 — US con contexto PRD | User Stories | 5/5 | Rol experto + métricas de negocio + diferenciadores marcados |
| 🥈 3º | Prompt 3 — Backlog priorizado | Backlog | 4/5 | KPIs como criterio de valor + restricción "no desde complejidad técnica" |
| 🥈 3º | Prompt 5 — Refinamiento BDD | Refinamiento | 4/5 | Checklist estructurado de evaluación previo |
| 🥉 5º | Prompt 6 — Validación INVEST | Validación | 3/5 | Bueno para detectar, menos para resolver |
| 6º | Prompt 1 — Sin contexto | Exploración | 3/5 | Funcional pero genérico, sin anclaje al PRD |

### El prompt más efectivo: Prompt 4 (Tickets con Arquitectura)

El Prompt 4 fue el más efectivo por tres razones fundamentales:

1. **Contexto específico > rol genérico**: Proporcionar el modelo de datos real del PRD y la arquitectura tecnológica (Kafka, Pinecone, PostgreSQL) generó tickets que referenciaban entidades y sistemas reales del proyecto, en lugar de inventar abstracciones nuevas. La diferencia entre un ticket que dice "guardar el score en la base de datos" y uno que dice "persistir en la tabla `ai_scores` con campos `globalScore`, `scoreBreakdown` (JSONB) y `modelVersion`" es la diferencia entre ambigüedad y claridad accionable.

2. **Restricciones que generan calidad**: La instrucción "criterios de aceptación deben ser técnicos, específicos y verificables (no 'funciona correctamente' sino 'retorna HTTP 200 con payload X')" fue la instrucción que más impacto tuvo en la calidad. Sin ella, la IA tiende a generar criterios de aceptación narrativos que son difíciles de convertir en tests automáticos.

3. **El Spike como herramienta de honestidad**: Pedir explícitamente que "al menos 1 ticket sea un Spike si hay incertidumbre técnica" forzó a la IA a reconocer lo que no se sabe en lugar de asumir que todo es implementable directamente. El TICKET-01 resultante identificó una decisión real y no trivial (qué modelo de embeddings y qué vector DB usar) que en un equipo real habría costado tiempo sin una investigación previa.

---

## 3. Conclusiones sobre el Uso de IA para Generación de Backlogs

### Qué funciona bien con IA

**La IA es especialmente buena en**:
1. **Estructuración inicial**: La IA genera la estructura formal (INVEST, BDD, plantillas) con gran consistencia, eliminando el trabajo de formateo que consume tiempo en sesiones de refinamiento
2. **Coverage de edge cases**: Los LLMs tienen un conocimiento latente de patrones de error comunes que los humanos frecuentemente olviden (ej: pérdida de conexión durante la aplicación, servicios externos caídos, datos insuficientes para el modelo IA)
3. **Consistencia terminológica**: Una vez establecido el vocabulario del dominio (recruiting, pipeline, scoring, shortlist), la IA lo aplica de forma consistente en todas las historias
4. **Escala**: Generar 12 User Stories con criterios INVEST completos y 3 escenarios BDD cada una habría requerido horas de trabajo manual; con el prompt correcto se obtiene en minutos

### Qué requiere siempre revisión humana

**La IA necesita supervisión en**:
1. **Estimaciones de esfuerzo**: Las estimaciones Fibonacci generadas por la IA tienden a ser optimistas para componentes con incertidumbre técnica alta (US de IA/ML). El equipo de desarrollo debe recalibrar en el sprint planning con su conocimiento del stack específico.
2. **Priorización estratégica**: La IA puede priorizar por "valor técnico evidente" en lugar de "valor estratégico de negocio". La decisión de qué construir primero requiere conocimiento del mercado que la IA no posee (ej: que los early adopters de Series B-D valoran más la velocidad de onboarding que la riqueza de features).
3. **Detección de dependencias ocultas**: La IA identifica dependencias técnicas evidentes pero puede perder dependencias organizativas (ej: el módulo de analytics requiere tiempo para que los datos se acumulen — esto no es técnico, es de madurez de uso).
4. **Contexto regulatorio específico**: Aunque la IA conoce GDPR en general, la implementación específica para el contexto de LTI (retención de datos de candidatos, derecho al olvido con historial anonimizado) requiere revisión legal.

### El loop humano-IA óptimo

El proceso más efectivo no es "generar y usar" sino **generar → revisar → refinar → validar**:

1. **Generar** con prompt rico en contexto (PRD completo, roles reales, métricas de negocio)
2. **Revisar** con el checklist INVEST — la IA puede fallar criterios S (Small) sin que sea obvio
3. **Refinar** con prompts de mejora específicos para las historias que fallen criterios
4. **Validar** el conjunto completo contra las instrucciones del ejercicio antes de dar por bueno el documento

La IA no reemplaza al Product Manager ni al Business Analyst — los **amplifica**: un PM con IA puede cubrir en horas lo que sin IA requeriría días, pero la calidad del output depende críticamente de la calidad del input (el prompt y el contexto proporcionado).
