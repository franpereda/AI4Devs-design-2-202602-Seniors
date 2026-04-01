# LTI — User Stories y Product Backlog
### Ejercicio Módulo 5 — AI4Devs Máster (Seniors 2026)
**Autor**: FSF | **Fecha**: 1 de abril de 2026 | **Versión**: 1.0

---

## Tabla de Contenidos

1. [Épicas del Producto](#1-épicas-del-producto)
2. [User Stories](#2-user-stories)
3. [Product Backlog Priorizado](#3-product-backlog-priorizado)
4. [Tickets de Trabajo](#4-tickets-de-trabajo)
5. [Resumen de Estimación](#5-resumen-de-estimación)

---

## 1. Épicas del Producto

Los 8 módulos funcionales del PRD de LTI mapean directamente a 8 épicas del backlog de producto:

| Épica | Módulo PRD | Descripción | Prioridad MVP |
|-------|-----------|-------------|---------------|
| **EPIC-01** | Módulo 1 — Job Management | Gestión del ciclo de vida completo de las ofertas de empleo | 🔴 Must Have |
| **EPIC-02** | Módulo 2 — Candidate Management | Captación, parsing y gestión del pool de talento | 🔴 Must Have |
| **EPIC-03** | Módulo 3 — Pipeline Management | Pipeline Kanban y workflow de selección con automatización | 🔴 Must Have |
| **EPIC-04** | Módulo 4 — AI Screening | Scoring semántico explicable y shortlisting con IA | 🔴 Must Have |
| **EPIC-05** | Módulo 5 — Team Collaboration | Workspace colaborativo en tiempo real para el hiring team | 🟡 Should Have |
| **EPIC-06** | Módulo 6 — Interview Management | Coordinación automatizada de entrevistas y scorecards | 🟡 Should Have |
| **EPIC-07** | Módulo 7 — Automation & Comms | Constructor no-code de workflows y comunicaciones automáticas | 🟢 Could Have |
| **EPIC-08** | Módulo 8 — Analytics | Dashboard de métricas en tiempo real y analytics predictivos | 🟢 Could Have |

---

## 2. User Stories

---

### US-01: 🚀 Generación de Job Description con asistente IA

**Épica**: EPIC-01 — Gestión de Ofertas  
**Prioridad**: Alta  
**Estimación**: 5 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **generar automáticamente un borrador de Job Description a partir del título del rol y 3-5 requisitos clave usando el asistente IA**
> para **reducir de 2 horas a menos de 5 minutos el tiempo de redacción de una oferta y asegurar un lenguaje inclusivo que amplíe el pool de candidatos**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | No depende de otras US para ejecutarse |
| Negotiable | ✅ | El modelo IA, el tono y los campos generados son negociables con el equipo |
| Valuable | ✅ | Diferenciador clave del PRD; elimina 23h/posición de trabajo manual |
| Estimable | ✅ | Integración con LLM bien definida, 5 SP es coherente |
| Small | ✅ | Acotada a la fase de creación del JD, no incluye publicación |
| Testable | ✅ | El borrador generado es verificable contra criterios de inclusividad y completitud |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Generación exitosa del JD**
```gherkin
Given soy un Reclutador con sesión activa y estoy en el formulario de nueva oferta
When ingreso el título "Senior Backend Engineer" y 4 requisitos clave (Python, AWS, 5+ años, liderazgo técnico)
  And hago clic en "Generar JD con IA"
Then el sistema genera un borrador completo en menos de 30 segundos
  And el borrador incluye: resumen del rol, responsabilidades (mínimo 5), requisitos técnicos, requisitos deseables y condiciones
  And el lenguaje usa términos neutros en género ("la persona candidata", "quien ocupe el puesto")
  And puedo editar cualquier campo del borrador directamente en el editor
```

**Escenario 2 — Caso de Error: Servicio IA no disponible**
```gherkin
Given el servicio LLM externo está temporalmente no disponible
When el Reclutador solicita la generación del JD
Then el sistema muestra un mensaje claro: "El asistente IA no está disponible en este momento. Puedes continuar con la plantilla manual."
  And ofrece la alternativa de usar una plantilla pre-existente del rol
  And no bloquea la creación de la oferta
```

**Escenario 3 — Edge Case: Input mínimo insuficiente**
```gherkin
Given el Reclutador solo ha introducido el título del rol sin ningún requisito
When hace clic en "Generar JD con IA"
Then el sistema muestra una advertencia: "Para un resultado de mayor calidad, añade al menos 3 requisitos"
  And permite continuar con solo el título, generando un borrador más genérico con campos a completar marcados
```

#### Notas Técnicas
- El modelo de lenguaje debe recibir como contexto también las plantillas existentes del mismo tipo de rol en la empresa.
- El texto generado debe ser auditable: guardar el prompt enviado al LLM junto al borrador para trazabilidad.
- Seguir las directrices de la [EEOC](https://www.eeoc.gov/) para lenguaje inclusivo en JDs.

---

### US-02: Publicación multi-canal de oferta de empleo

**Épica**: EPIC-01 — Gestión de Ofertas  
**Prioridad**: Alta  
**Estimación**: 8 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **publicar una oferta de empleo simultáneamente en LinkedIn Jobs, Indeed, Glassdoor y la página de empleo de la empresa desde un único formulario en LTI**
> para **eliminar la duplicación de trabajo de acceder a cada portal por separado y garantizar que todas las publicaciones estén sincronizadas**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Separada de la creación del JD (US-01) |
| Negotiable | ✅ | Los canales específicos y la frecuencia de sincronización son negociables |
| Valuable | ✅ | Elimina horas de trabajo manual por oferta |
| Estimable | ✅ | 8 SP por la complejidad de múltiples integraciones API |
| Small | ⚠️ | Es grande (8 SP) pero no divisible sin perder valor; un único canal no aporta suficiente valor |
| Testable | ✅ | Verificable comprobando que las publicaciones aparecen en cada canal externo |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Publicación simultánea exitosa**
```gherkin
Given tengo una oferta en estado "aprobada" y tengo credenciales de API configuradas para LinkedIn, Indeed y web propia
When selecciono los 3 canales y hago clic en "Publicar"
Then LTI publica la oferta en los 3 canales en menos de 60 segundos
  And cada publicación usa los campos mapeados correctamente (título, descripción, localización, tipo de contrato)
  And el estado de la oferta cambia a "Publicada" con timestamp y lista de canales donde está activa
  And recibo una confirmación con el enlace a la publicación en cada canal
```

**Escenario 2 — Error parcial: Un canal falla**
```gherkin
Given intento publicar en 3 canales pero las credenciales de Glassdoor han expirado
When ejecuto la publicación
Then LTI publica con éxito en LinkedIn e Indeed
  And muestra un aviso: "Glassdoor: publicación fallida — credenciales expiradas. Accede a Configuración > Canales para renovarlas."
  And la oferta queda en estado "Publicación parcial" indicando en qué canales está activa
```

**Escenario 3 — Edge Case: Oferta con campos requeridos por un canal pero no en LTI**
```gherkin
Given Indeed requiere el campo "rango salarial" que es opcional en LTI
When intento publicar en Indeed sin haber rellenado el rango salarial
Then LTI muestra una advertencia antes de publicar: "Indeed recomienda incluir el rango salarial para mayor visibilidad"
  And puedo publicar igualmente eligiendo "Continuar sin rango salarial" o "Añadir rango salarial antes de publicar"
```

#### Notas Técnicas
- Las credenciales de API de cada canal se almacenan cifradas en el vault de la empresa (no en texto plano).
- Las integraciones deben implementarse con retry automático (máx 3 intentos) ante errores transitorios.
- Implementar webhook o polling para detectar si una publicación es eliminada externamente.

---

### US-03: Aplicación a oferta con parseo automático de CV

**Épica**: EPIC-02 — Gestión de Candidatos  
**Prioridad**: Alta  
**Estimación**: 8 puntos de historia

#### Historia

> Como **Candidato**,
> quiero **aplicar a una oferta en menos de 5 pasos subiendo mi CV en PDF o conectando mi perfil de LinkedIn**
> para **completar mi candidatura rápidamente sin rellenar formularios repetitivos con información que ya está en mi CV**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | El flujo de aplicación es independiente del scoring IA (US-07) |
| Negotiable | ✅ | Los campos del formulario y la lógica de auto-relleno son negociables |
| Valuable | ✅ | Impacta directamente en el Candidate NPS objetivo (>55 vs 12 actual) |
| Estimable | ✅ | 8 SP por el parser de CV y la integración OAuth con LinkedIn |
| Small | ⚠️ | Límite superior de tamaño; podría dividirse en "aplicación básica" + "parsing IA" si fuera necesario |
| Testable | ✅ | El parseo se puede medir con tasa de precisión >92% especificada en el PRD |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Aplicación vía LinkedIn OAuth**
```gherkin
Given estoy en la página de detalle de una oferta publicada
When hago clic en "Aplicar con LinkedIn" y autorizo el acceso a mi perfil
Then LTI extrae automáticamente nombre, email, experiencia, educación y habilidades de mi perfil LinkedIn
  And los campos del formulario aparecen pre-rellenados para mi revisión
  And puedo modificar cualquier campo antes de enviar
  And al confirmar, recibo email de confirmación de recepción de mi candidatura en menos de 2 minutos
```

**Escenario 2 — Aplicación subiendo CV en PDF**
```gherkin
Given estoy en el formulario de aplicación
When subo un CV en formato PDF de hasta 5MB
Then el sistema extrae automáticamente la información estructurada (nombre, email, experiencia laboral, formación, habilidades)
  And presenta los campos extraídos para revisión antes de enviar
  And si la extracción tiene baja confianza en un campo, lo marca para revisión manual del candidato
```

**Escenario 3 — Edge Case: CV con formato poco estructurado**
```gherkin
Given subo un CV en formato de imagen (PDF escaneado) o con formato creativo sin estructura estándar
When el parser no puede extraer datos con confianza >60%
Then el sistema muestra el formulario vacío con aviso: "No hemos podido extraer la información de tu CV automáticamente"
  And el candidato puede rellenar manualmente los campos
  And el proceso de aplicación no queda bloqueado
```

#### Notas Técnicas
- GDPR: El candidato debe aceptar explícitamente la política de privacidad antes de enviar su candidatura.
- El CV original debe almacenarse en S3 con acceso restringido (solo usuarios con rol recruiter/hiring_manager de la empresa destino).
- El parseo se ejecuta de forma asíncrona; el candidato puede ver su candidatura mientras el parseo se procesa en background.

---

### US-04: Gestión del consentimiento GDPR del candidato

**Épica**: EPIC-02 — Gestión de Candidatos  
**Prioridad**: Alta  
**Estimación**: 3 puntos de historia

#### Historia

> Como **Candidato**,
> quiero **gestionar mi consentimiento GDPR para el tratamiento de mis datos personales, incluyendo la opción de solicitar su eliminación**
> para **tener control sobre mi información personal y confiar en que la empresa respeta mi privacidad**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Requisito legal independiente de otras funcionalidades |
| Negotiable | ✅ | El flujo de consentimiento y los plazos de retención son configurables |
| Valuable | ✅ | Requisito legal (GDPR) que protege a la empresa de sanciones y genera confianza |
| Estimable | ✅ | 3 SP — flujo bien definido por el RGPD |
| Small | ✅ | Acotada al ciclo de consentimiento, no incluye anonimización de datos históricos |
| Testable | ✅ | Verificable auditando el registro de consentimientos |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Obtención de consentimiento en aplicación**
```gherkin
Given soy un candidato en el paso final del formulario de aplicación
When llego a la sección de privacidad
Then veo un checkbox obligatorio (no pre-marcado) con enlace a la política de privacidad completa
  And si no marco el checkbox, el botón "Enviar candidatura" permanece deshabilitado
  And al marcar el checkbox y enviar, el sistema registra: fecha/hora, versión de política de privacidad, IP (anonimizada), método de aplicación
```

**Escenario 2 — Solicitud de eliminación de datos (derecho al olvido)**
```gherkin
Given soy un candidato con candidaturas activas o históricas en LTI
When accedo a "Mi perfil" y selecciono "Solicitar eliminación de mis datos"
Then el sistema elimina mis datos personales identificables (nombre, email, teléfono, CV) en un plazo máximo de 30 días
  And los registros históricos de decisiones del proceso se anonimizan (conservan el resultado sin datos identificativos)
  And recibo confirmación por email de que la solicitud ha sido registrada
```

**Escenario 3 — Edge Case: Renovación de consentimiento expirado**
```gherkin
Given soy un candidato en el talent pool cuyo consentimiento expira en 7 días (configurado como 2 años en el PRD)
When se cumple el plazo de recordatorio
Then recibo un email automático solicitando la renovación del consentimiento con enlace directo
  And si no renuevo en 30 días, mis datos se anonimizan automáticamente
  And el equipo de HR recibe notificación de la anonimización para actualizar el talent pool
```

#### Notas Técnicas
- El campo `gdprStatus` de la entidad `Candidate` (PRD sección 5) debe actualizarse en cada transición.
- La eliminación de datos debe ser soft delete en primera instancia, con hard delete diferido tras confirmación legal.
- Los logs de consentimiento son inmutables (append-only log).

---

### US-05: Vista Kanban del pipeline de candidatos

**Épica**: EPIC-03 — Pipeline Management  
**Prioridad**: Alta  
**Estimación**: 5 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **ver el estado de todos los candidatos de una oferta en un tablero Kanban con indicadores de tiempo en etapa y alertas de SLA**
> para **identificar de un vistazo los candidatos que requieren acción inmediata y evitar que ningún candidato quede bloqueado sin respuesta**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Vista de solo lectura + drag-and-drop, independiente de automatizaciones |
| Negotiable | ✅ | Las columnas, colores y alertas son configurables |
| Valuable | ✅ | Impacto directo en time-to-hire y candidate NPS |
| Estimable | ✅ | 5 SP — componente frontend bien definido |
| Small | ✅ | Acotada a la vista y el movimiento manual; automatizaciones son US-06 |
| Testable | ✅ | Verificable: el candidato aparece en la etapa correcta tras drag-and-drop |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Visualización y movimiento de candidato**
```gherkin
Given tengo una oferta con 15 candidatos en diferentes etapas del pipeline
When accedo a la vista Kanban de la oferta
Then veo todas las etapas configuradas como columnas con el conteo de candidatos en cada una
  And cada tarjeta de candidato muestra: nombre, score IA (si disponible), tiempo en etapa actual, y foto/avatar
  And las etapas que superan el SLA configurado (ej: >48h en CV Review) muestran una alerta visual en rojo
  And puedo arrastrar una tarjeta de candidato a otra columna para avanzarle de etapa
```

**Escenario 2 — Filtrado por condición**
```gherkin
Given tengo 30 candidatos en el pipeline de una oferta
When aplico el filtro "Solo candidatos con SLA vencido"
Then el Kanban muestra únicamente las tarjetas de candidatos cuyo tiempo en etapa supera el SLA definido
  And puedo limpiar el filtro para ver todos los candidatos de nuevo
```

**Escenario 3 — Edge Case: Candidato en etapa obsoleta**
```gherkin
Given un Admin HR elimina una etapa del pipeline mientras hay candidatos en ella
When un Reclutador accede al Kanban
Then los candidatos de la etapa eliminada aparecen en una columna especial "Sin etapa asignada" con indicador de alerta
  And el Reclutador puede moverlos manualmente a una etapa válida
  And no se produce pérdida de datos de la candidatura
```

#### Notas Técnicas
- Las actualizaciones del pipeline (drag-and-drop) deben reflejarse en tiempo real para otros usuarios del workspace (WebSocket).
- El historial de movimientos entre etapas queda registrado en la entidad `Application` con timestamp y usuario que realizó el cambio.
- Considerar paginación o scroll infinito para pipelines con >50 candidatos por etapa.

---

### US-06: Constructor visual de reglas de automatización

**Épica**: EPIC-03 — Pipeline Management  
**Prioridad**: Media  
**Estimación**: 13 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **configurar reglas de automatización mediante una interfaz visual sin código que definan acciones automáticas al avanzar un candidato de etapa**
> para **eliminar el 80% de las tareas administrativas repetitivas del proceso de selección y focalizarme en el trabajo de alto valor**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Las reglas son configuración adicional sobre el pipeline ya existente |
| Negotiable | ✅ | Los triggers y acciones disponibles se priorizan con el equipo |
| Valuable | ✅ | Diferenciador clave del PRD; impacto directo en eficiencia operativa |
| Estimable | ✅ | 13 SP — alto por la complejidad del motor de reglas no-code |
| Small | ⚠️ | Borderline — podría dividirse en "triggers" + "acciones de email" + "acciones de notificación" |
| Testable | ✅ | Verificable ejecutando el trigger y comprobando que la acción se ejecuta |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Crear regla de envío de email automático**
```gherkin
Given soy un Reclutador con permisos de admin en la oferta
When accedo al "Constructor de Automatizaciones" y selecciono "+ Nueva regla"
  And configuro: Trigger = "Candidato avanza a etapa Phone Screen" + Acción = "Enviar email de confirmación de avance al candidato"
  And guardo la regla
Then la regla queda activa y se muestra en la lista de automatizaciones de la oferta
  And la próxima vez que alguien mueva un candidato a Phone Screen, el email se envía automáticamente en menos de 5 minutos
```

**Escenario 2 — Regla en conflicto**
```gherkin
Given ya existe una regla que envía un email al candidato al pasar a "Oferta"
When intento crear otra regla con el mismo trigger "Candidato avanza a etapa Oferta"
Then el sistema detecta el posible conflicto y muestra un aviso: "Ya existe una acción para este trigger. ¿Quieres añadir esta acción adicional o reemplazar la existente?"
  And puedo elegir acumular acciones para el mismo trigger o reemplazar
```

**Escenario 3 — Edge Case: Acción fallida durante la ejecución**
```gherkin
Given hay una regla activa de envío de email pero el servicio de email está caído
When se dispara el trigger
Then el sistema registra el intento fallido con timestamp y código de error
  And realiza 3 reintentos automáticos con backoff exponencial
  And si los 3 reintentos fallan, notifica al Reclutador con el error para que actúe manualmente
  And el candidato no queda bloqueado — avanza de etapa igualmente aunque el email falle
```

#### Notas Técnicas
- Las `WorkflowRule` del modelo de datos del PRD (sección 5) mapean directamente a esta funcionalidad.
- El motor de ejecución de reglas debe desacoplarse del flujo principal (cola de mensajes asíncrona, ej: Kafka).
- Implementar log auditable de todas las ejecuciones de reglas (quién disparó el trigger, qué acciones se ejecutaron, resultado).

---

### US-07: 🚀 Scoring semántico automático de candidaturas con IA

**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 13 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **que el sistema genere automáticamente un score de 0 a 100 para cada candidatura con un desglose explicable de los factores que influyen en la puntuación**
> para **reducir el tiempo de screening de 23 horas a menos de 4 horas por posición y tomar decisiones fundamentadas en evidencia en lugar de lectura manual de CVs**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | El scoring es un proceso asíncrono que no bloquea otras operaciones |
| Negotiable | ✅ | Los pesos de los factores del score son configurables por empresa |
| Valuable | ✅ | Diferenciador principal del PRD; -83% tiempo de screening |
| Estimable | ✅ | 13 SP por la complejidad del modelo de embeddings y explicabilidad |
| Small | ⚠️ | Límite — podría dividirse en "score básico" + "explicabilidad" si fuera necesario en iteraciones |
| Testable | ✅ | Verificable midiendo precisión del score contra evaluaciones humanas en un set de prueba |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Score generado para nueva candidatura**
```gherkin
Given una nueva candidatura es recibida para la oferta "Senior Backend Engineer"
When el parser de CV ha completado la extracción de datos (US-03)
Then el sistema IA genera un score en menos de 60 segundos
  And el score incluye: puntuación global (0-100), sub-scores por dimensión (experiencia técnica, años de experiencia, fit cultural, competencias requeridas)
  And cada sub-score tiene una explicación en lenguaje natural ("El candidato tiene 7 años de experiencia en Python, el requisito era 5+")
  And el Reclutador ve el score en la tarjeta del candidato en el Kanban sin necesidad de refrescar
```

**Escenario 2 — Candidato con perfil atípico pero con potencial**
```gherkin
Given un candidato tiene experiencia en tecnologías equivalentes pero con nombres distintos (ej: "gestión de equipos" en lugar de "team management")
When el sistema IA evalúa la candidatura
Then el score reconoce la equivalencia semántica y no penaliza al candidato por diferencias de terminología
  And la explicación del score incluye: "Se ha detectado equivalencia semántica entre 'gestión de equipos' y 'team management' (requisito del puesto)"
```

**Escenario 3 — Edge Case: Candidatura con CV en blanco o sin datos suficientes**
```gherkin
Given un candidato envía una candidatura con un CV que no ha podido ser parseado (formato no soportado)
When el motor IA intenta generar el score
Then el sistema marca la candidatura con estado "Score pendiente — datos insuficientes"
  And muestra al Reclutador: "No ha sido posible generar el score automático. Revisa manualmente el CV adjunto."
  And la candidatura permanece visible en el pipeline sin score, permitiendo la revisión manual
```

#### Notas Técnicas
- Usar embeddings vectoriales (Pinecone como vector DB según el PRD) para la similitud semántica entre candidato y oferta.
- El `AIScore` del modelo de datos (PRD sección 5) almacena score, sub-scores y la explicación como JSON.
- El score debe regenerarse automáticamente si se modifica la descripción de la oferta.
- Cumplir con normativa de IA explicable (EU AI Act): el score nunca puede ser la única justificación para una decisión de descarte sin revisión humana.

---

### US-08: 🚀 Resumen ejecutivo IA del candidato para el Hiring Manager

**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 5 puntos de historia

#### Historia

> Como **Hiring Manager**,
> quiero **leer un resumen ejecutivo en un párrafo generado por IA para cada candidato destacado antes de entrar al proceso de entrevistas**
> para **evaluar el fit básico de los candidatos preseleccionados en menos de 2 minutos sin tener que leer el CV completo**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Complementa el score (US-07) pero puede existir sin él |
| Negotiable | ✅ | El formato del resumen y los campos destacados son configurables |
| Valuable | ✅ | Reduce la carga cognitiva del Hiring Manager; impacta en velocidad de decisión |
| Estimable | ✅ | 5 SP — generación de texto con LLM sobre datos estructurados del candidato |
| Small | ✅ | Acotada a la generación del resumen, no incluye la anotación de decisión |
| Testable | ✅ | Verificable: el resumen contiene puntos fuertes, gaps y fit percibido |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Resumen ejecutivo generado**
```gherkin
Given soy un Hiring Manager y el Reclutador me ha compartido un candidato con score >75
When accedo al perfil del candidato en el workspace colaborativo
Then veo un panel "Resumen IA" al inicio del perfil
  And el resumen es un párrafo de 100-150 palabras que incluye: 3 puntos fuertes relevantes para el puesto, 1-2 áreas de gap o incertidumbre, y una valoración del fit cultural percibido
  And puedo marcar el resumen como "útil" o "no útil" para mejorar el modelo
```

**Escenario 2 — Hiring Manager solicita regenerar el resumen**
```gherkin
Given el resumen generado inicialmente parece desactualizado (el candidato actualizó su perfil)
When el Hiring Manager hace clic en "Regenerar resumen"
Then el sistema genera un nuevo resumen en menos de 15 segundos usando los datos actualizados
  And el resumen anterior queda guardado en el historial con su fecha de generación
```

**Escenario 3 — Edge Case: Candidato con información muy limitada**
```gherkin
Given un candidato solo ha proporcionado nombre, email y CV de 1 página con poca información
When la IA intenta generar el resumen
Then el resumen generado indica explícitamente: "Información limitada disponible. Se recomienda entrevista exploratoria para evaluar [áreas específicas no cubiertas por el CV]."
  And el resumen no inventa ni infiere información no presente en los datos disponibles
```

#### Notas Técnicas
- Los resúmenes deben tener un disclaimer visible: "Generado por IA a partir de los datos del CV. Puede contener imprecisiones."
- No incluir datos sensibles (edad inferida, fotografía, nombre que pueda revelar género o etnia) en el resumen para reducir sesgo.

---

### US-09: Scorecards compartidos de entrevista en tiempo real

**Épica**: EPIC-05 — Team Collaboration  
**Prioridad**: Alta  
**Estimación**: 8 puntos de historia

#### Historia

> Como **Entrevistador**,
> quiero **completar un scorecard estructurado de evaluación tras cada entrevista y ver en tiempo real las evaluaciones de mis compañeros del panel**
> para **tomar decisiones de contratación basadas en datos de todo el equipo y eliminar los intercambios informales de opinión por email o Slack**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Los scorecards funcionan independientemente del scheduling (US-10) |
| Negotiable | ✅ | Los criterios del scorecard y su ponderación son configurables |
| Valuable | ✅ | Impacto directo en calidad de contratación y reducción del sesgo de panel |
| Estimable | ✅ | 8 SP por la sincronización en tiempo real y la agregación de puntuaciones |
| Small | ⚠️ | Justificado por la complejidad del tiempo real; no divisible sin perder valor |
| Testable | ✅ | Verificable: el scorecard del compañero aparece en mi vista en <3 segundos tras enviarlo |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Completar y compartir scorecard**
```gherkin
Given acabo de realizar una entrevista técnica y tengo el scorecard abierto en LTI
When evalúo al candidato en 5 criterios (habilidades técnicas, resolución de problemas, comunicación, cultura, potencial) con una escala 1-5
  And añado un comentario de texto libre y selecciono mi recomendación "Avanzar"
  And hago clic en "Enviar evaluación"
Then mi scorecard queda registrado con mi nombre, cargo y timestamp
  And el Reclutador y los demás entrevistadores del panel ven mi evaluación aparecer en tiempo real en su vista
  And aún no puedo ver las evaluaciones de mis compañeros hasta que todos hayan enviado la suya (para evitar ancoring bias)
```

**Escenario 2 — Entrevistador no completa el scorecard en 24h**
```gherkin
Given han pasado 24 horas desde la entrevista y un entrevistador no ha completado su scorecard
When se cumple el timeout de 24h
Then el sistema envía un recordatorio automático al entrevistador por email y notificación en LTI
  And el Reclutador recibe una alerta de "Scorecard pendiente: [nombre entrevistador]"
  And si en 48h total no hay respuesta, el Reclutador puede tomar la decisión con los scorecards disponibles, registrando el motivo
```

**Escenario 3 — Edge Case: Panel con resultado dividido (empate)**
```gherkin
Given el panel de 4 entrevistadores ha emitido 2 votos "Avanzar" y 2 votos "Descartar"
When el Reclutador accede al resumen consolidado del panel
Then el sistema muestra claramente el empate con los argumentos de ambas posiciones
  And sugiere como siguiente paso: "Panel dividido. Considera programar una entrevista de desempate o escalar al Hiring Manager."
  And el Reclutador puede registrar la decisión final con un campo de justificación obligatorio
```

#### Notas Técnicas
- Usar WebSocket para la sincronización en tiempo real de los scorecards.
- La visualización de scorecards de otros entrevistadores debe estar bloqueada hasta que todos hayan enviado el suyo (configurable por empresa).
- La entidad `Evaluation` del PRD (sección 5) almacena las puntuaciones por criterio y la recomendación.

---

### US-10: Scheduling automático de entrevistas con integración de calendario

**Épica**: EPIC-06 — Interview Management  
**Prioridad**: Media  
**Estimación**: 8 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **que LTI consulte automáticamente la disponibilidad de los entrevistadores y envíe al candidato un enlace para que elija su slot de entrevista**
> para **eliminar los intercambios de emails de coordinación de 2-3 días de duración y reducir el tiempo de programación de entrevistas a menos de 1 hora**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Funciona independientemente de los scorecards (US-09) |
| Negotiable | ✅ | Las integraciones de calendario y el número de slots ofrecidos son negociables |
| Valuable | ✅ | Punto de mayor fricción operativa según el PRD |
| Estimable | ✅ | 8 SP por las integraciones con Google Calendar, Outlook y Zoom/Meet |
| Small | ⚠️ | Justificado; podría separarse en "consulta de disponibilidad" + "notificación candidato" |
| Testable | ✅ | Verificable: el evento aparece en el calendario del entrevistador con el link de videollamada |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Scheduling con 3 entrevistadores**
```gherkin
Given tengo un candidato en etapa "Técnica" y 3 entrevistadores del panel con Google Calendar sincronizado
When selecciono "Programar entrevista técnica" y elijo los 3 entrevistadores y duración (60 min)
  And especifico la ventana de disponibilidad (próximos 5 días laborables)
Then LTI consulta Google Calendar de los 3 entrevistadores y encuentra los slots donde todos están disponibles
  And genera un enlace personalizado de auto-scheduling y se lo envía al candidato por email
  And el candidato ve 3-5 slots y selecciona uno
  And LTI crea el evento en los 4 calendarios (3 entrevistadores + candidato), incluye el link de Google Meet generado automáticamente y envía invitaciones
```

**Escenario 2 — Sin disponibilidad común en la ventana solicitada**
```gherkin
Given ninguno de los entrevistadores tiene una hora común libre en los próximos 5 días
When LTI busca disponibilidad
Then notifica al Reclutador: "No se ha encontrado disponibilidad común para todos los entrevistadores en el período seleccionado"
  And sugiere ampliar el período o excluir a algún entrevistador marcado como "opcional"
  And el Reclutador puede ajustar los parámetros y relanzar la búsqueda
```

**Escenario 3 — Edge Case: Candidato no selecciona slot en 48h**
```gherkin
Given se ha enviado el enlace de auto-scheduling al candidato hace 48 horas
When el candidato no ha seleccionado ningún slot
Then el sistema envía un recordatorio automático al candidato
  And notifica al Reclutador: "El candidato [nombre] no ha confirmado entrevista tras 48h"
  And si en 96h total no hay respuesta, el sistema sugiere al Reclutador contactar directamente o marcar la candidatura como "sin respuesta"
```

#### Notas Técnicas
- Las credenciales OAuth de Google Calendar / Outlook deben gestionarse a nivel de usuario (cada entrevistador autoriza su propio calendario).
- Los links de Zoom/Meet se generan via API; nunca reutilizar un link de videollamada entre entrevistas distintas.
- El modelo de datos usa la entidad `Interview` (PRD sección 5) para registrar la entrevista y sus participantes.

---

### US-11: Secuencias de comunicación automática al candidato

**Épica**: EPIC-07 — Automation & Comms  
**Prioridad**: Media  
**Estimación**: 5 puntos de historia

#### Historia

> Como **Reclutador**,
> quiero **configurar secuencias de emails automáticos que se envíen al candidato en cada hito del proceso (recepción, avance, descarte, oferta)**
> para **mantener al candidato informado en todo momento sin dedicar tiempo manual a cada comunicación y mejorar el Candidate NPS**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Complementa las automatizaciones de pipeline pero funciona de forma autónoma |
| Negotiable | ✅ | Plantillas, timing y contenido de los emails son completamente configurables |
| Valuable | ✅ | El 60% de candidatos abandona por falta de comunicación (dato del PRD) |
| Estimable | ✅ | 5 SP — configuración de plantillas + integración con SendGrid |
| Small | ✅ | Acotada a emails automáticos; SMS y chatbot son historias independientes |
| Testable | ✅ | Verificable: el email llega en el plazo configurado tras el trigger |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Email de confirmación de recepción**
```gherkin
Given un candidato envía su candidatura para la oferta "Product Designer"
When la candidatura queda registrada en LTI
Then el candidato recibe un email de confirmación en menos de 5 minutos
  And el email incluye: nombre personalizado del candidato, nombre de la oferta, empresa, y una estimación del plazo de respuesta (configurable por empresa)
  And el email está personalizado con la marca (logo, colores) de la empresa contratante
```

**Escenario 2 — Email de descarte con mensaje personalizable**
```gherkin
Given el Reclutador descarta a un candidato desde el pipeline
When confirma el descarte y selecciona la razón (opcional)
Then el sistema envía automáticamente el email de descarte configurado por la empresa
  And el email incluye un mensaje personalizable de agradecimiento y, opcionalmente, asesoramiento para futuras candidaturas
  And el Reclutador puede previsualizar el email antes de que se envíe si así está configurado
```

**Escenario 3 — Edge Case: Candidato con email inválido o rebotado**
```gherkin
Given el email del candidato rebota (error 550) tras el primer intento de envío
When el sistema detecta el rebote
Then marca la comunicación como "fallida" en el historial del candidato
  And notifica al Reclutador: "No se ha podido contactar con [candidato] — email inválido. Verifica el dato de contacto."
  And registra el intento en la entidad `Notification` del modelo de datos para trazabilidad
```

#### Notas Técnicas
- Integración con SendGrid (mencionado en el PRD en estructura de costes).
- Los emails deben incluir enlace de opt-out/unsubscribe para cumplir CAN-SPAM / GDPR.
- Las plantillas se gestionan a nivel empresa; pueden sobreescribirse por oferta si se requiere personalización adicional.

---

### US-12: Dashboard de métricas de recruiting en tiempo real

**Épica**: EPIC-08 — Analytics  
**Prioridad**: Baja  
**Estimación**: 8 puntos de historia

#### Historia

> Como **Talent Acquisition Manager**,
> quiero **ver un dashboard con los KPIs clave de mis procesos de selección activos (vacantes abiertas, time-to-hire, conversion rate por etapa, offer acceptance rate)**
> para **identificar cuellos de botella en tiempo real y poder reportar el ROI del proceso de selección al C-level con datos objetivos**

#### Criterios INVEST

| Criterio | ✅/⚠️ | Observación |
|----------|-------|-------------|
| Independent | ✅ | Depende de datos de otras épicas pero es una US de visualización independiente |
| Negotiable | ✅ | Las métricas mostradas, el período y los filtros son negociables |
| Valuable | ✅ | Habilita la demostración de ROI al C-level — pain point clave de la persona del PRD |
| Estimable | ✅ | 8 SP por la complejidad de las queries y la visualización en tiempo real |
| Small | ⚠️ | Puede pasar a un unico sprint pero cerca del límite; los predictive analytics son US separada |
| Testable | ✅ | Verificable comparando métricas del dashboard con datos raw de la BD |

#### Criterios de Aceptación

**Escenario 1 — Happy Path: Visualización de KPIs globales**
```gherkin
Given soy un Talent Acquisition Manager con 8 ofertas activas en LTI
When accedo al Dashboard de Analytics
Then veo un resumen global con: número de vacantes activas, total de candidatos activos, time-to-hire promedio del último mes, offer acceptance rate del último trimestre
  And las métricas se actualizan en tiempo real (máximo 5 minutos de delay)
  And puedo filtrar por departamento, reclutador asignado o período temporal
```

**Escenario 2 — Identificación de cuello de botella**
```gherkin
Given el 68% de los candidatos se caen en la etapa "Phone Screen" en los últimos 30 días
When visualizo el análisis de funnel en el dashboard
Then el sistema resalta la etapa con mayor tasa de descarte con un indicador visual de "posible cuello de botella"
  And permite hacer drill-down para ver las razones de descarte registradas por los reclutadores en esa etapa
```

**Escenario 3 — Edge Case: Dashboard con datos insuficientes (empresa nueva)**
```gherkin
Given soy un Talent Acquisition Manager de una empresa que lleva 1 semana usando LTI y tiene solo 2 candidatos
When accedo al Dashboard
Then el dashboard muestra los datos disponibles con un aviso: "Hay pocos datos para calcular métricas estadísticamente significativas. El dashboard se irá enriqueciendo a medida que avance el proceso."
  And los campos sin datos suficientes muestran "--" en lugar de ceros o valores engañosos
```

#### Notas Técnicas
- Los datos para el dashboard deben servirse desde una capa de analytics separada (read replicas o data warehouse) para no impactar el rendimiento de la BD operacional.
- El time-to-hire se calcula como promedio de `(fecha de contratación - fecha de publicación de oferta)` para candidaturas en estado `hired`.
- Considerar caché de métricas con TTL de 5 minutos para los KPIs del dashboard.

---

## 3. Product Backlog Priorizado

### Metodología de Priorización

Se ha aplicado la metodología **MoSCoW combinada con una Matriz Valor/Esfuerzo** en dos pasos:

**Paso 1 — Clasificación MoSCoW**: Cada User Story se clasifica según su impacto en la capacidad del producto para funcionar y generar valor desde el día 1. Las US de *Must Have* son aquellas sin las cuales el core loop del ATS (crear oferta → recibir candidatos → pipeline → decisión) no puede operar, o bien representan requisitos legales ineludibles (GDPR).

**Paso 2 — Ordenación por Ratio Valor/Esfuerzo**: Dentro de cada categoría MoSCoW, se ordenan las US según un ratio de valor de negocio (1-10) vs puntos de historia. Esto garantiza que los *quick wins* (alto valor, bajo esfuerzo) se implementen antes que los proyectos estratégicos complejos, maximizando el valor entregado en los primeros sprints.

**Decisiones estratégicas destacadas**:
- **US-04 (GDPR)** sube al top a pesar de su bajo impacto funcional porque sin ella el producto no puede operar legalmente en mercado europeo.
- **US-07 (Scoring IA)** es el diferenciador central del PRD pero tiene 13 SP. Se posiciona en Sprint 2 para que en Sprint 1 ya haya datos (candidatos en el sistema) sobre los que el scoring pueda operar.
- **US-01 (JD con IA)** tiene alta visibilidad y bajo esfuerzo relativo — es un "wow moment" para los early adopters en la demo inicial.
- **US-06 (Constructor de automatizaciones)** es diferenciador pero con 13 SP y dependencia en el pipeline estable (US-05), se desplaza a Sprint 3.
- **US-12 (Analytics)** se posiciona al final porque requiere acumulación de datos de los módulos anteriores para ser útil.

---

### Backlog Ordenado

| Pos | ID | Título | Épica | MoSCoW | Valor (1-10) | Esfuerzo (SP) | Ratio V/E | Sprint Est. |
|-----|----|--------|-------|--------|-------------|---------------|-----------|-------------|
| 1 | US-04 | Gestión del consentimiento GDPR | EPIC-02 | Must Have | 9 | 3 | 3.0 | Sprint 1 |
| 2 | US-01 | 🚀 Generación de JD con IA | EPIC-01 | Must Have | 9 | 5 | 1.8 | Sprint 1 |
| 3 | US-03 | Aplicación con parseo automático de CV | EPIC-02 | Must Have | 10 | 8 | 1.25 | Sprint 1 |
| 4 | US-05 | Vista Kanban del pipeline | EPIC-03 | Must Have | 8 | 5 | 1.6 | Sprint 2 |
| 5 | US-07 | 🚀 Scoring semántico IA de candidaturas | EPIC-04 | Must Have | 10 | 13 | 0.77 | Sprint 2 |
| 6 | US-02 | Publicación multi-canal de ofertas | EPIC-01 | Must Have | 8 | 8 | 1.0 | Sprint 2 |
| 7 | US-08 | 🚀 Resumen ejecutivo IA del candidato | EPIC-04 | Should Have | 8 | 5 | 1.6 | Sprint 3 |
| 8 | US-09 | Scorecards compartidos en tiempo real | EPIC-05 | Should Have | 9 | 8 | 1.1 | Sprint 3 |
| 9 | US-10 | Scheduling automático de entrevistas | EPIC-06 | Should Have | 8 | 8 | 1.0 | Sprint 3 |
| 10 | US-06 | Constructor visual de automatizaciones | EPIC-03 | Should Have | 9 | 13 | 0.69 | Sprint 4 |
| 11 | US-11 | Secuencias de email automáticas | EPIC-07 | Could Have | 7 | 5 | 1.4 | Sprint 4 |
| 12 | US-12 | Dashboard de métricas en tiempo real | EPIC-08 | Could Have | 7 | 8 | 0.88 | Sprint 5 |

---

### Agrupación por MoSCoW

#### 🔴 Must Have — MVP Funcional (Sprints 1–2)
| ID | Título | SP |
|----|--------|----|
| US-04 | Gestión del consentimiento GDPR | 3 |
| US-01 | Generación de JD con asistente IA | 5 |
| US-03 | Aplicación a oferta con parseo automático de CV | 8 |
| US-05 | Vista Kanban del pipeline de candidatos | 5 |
| US-07 | Scoring semántico automático de candidaturas con IA | 13 |
| US-02 | Publicación multi-canal de oferta de empleo | 8 |
| **Total** | | **42 SP** |

#### 🟡 Should Have — Product-Market Fit (Sprints 3–4)
| ID | Título | SP |
|----|--------|----|
| US-08 | Resumen ejecutivo IA del candidato | 5 |
| US-09 | Scorecards compartidos de entrevista en tiempo real | 8 |
| US-10 | Scheduling automático de entrevistas | 8 |
| US-06 | Constructor visual de reglas de automatización | 13 |
| **Total** | | **34 SP** |

#### 🟢 Could Have — Experiencia Completa (Sprint 4+)
| ID | Título | SP |
|----|--------|----|
| US-11 | Secuencias de comunicación automática al candidato | 5 |
| US-12 | Dashboard de métricas de recruiting en tiempo real | 8 |
| **Total** | | **13 SP** |

---

## 4. Tickets de Trabajo

Se descompone en tickets la **US-07: Scoring semántico automático de candidaturas con IA**, la User Story de mayor prioridad estratégica y mayor impacto diferenciador para LTI (aunque por su complejidad de 13 SP se ubica en Sprint 2 tras establecer el flujo de candidaturas en Sprint 1).

---

### Resumen de Tickets — US-07

| Ticket | Título | Tipo | Equipo | Puntos | Dependencias |
|--------|--------|------|--------|--------|-------------|
| TICKET-01 | Spike: Evaluar modelos de embeddings y vector DB | Spike | IA/ML | 3 | — |
| TICKET-02 | Diseño del esquema de la entidad AIScore en BD | Tarea Técnica | Backend | 2 | — |
| TICKET-03 | Pipeline de generación de embeddings del candidato | Feature | IA/ML | 5 | TICKET-01, TICKET-02 |
| TICKET-04 | Pipeline de generación de embeddings de la oferta | Feature | IA/ML | 3 | TICKET-01 |
| TICKET-05 | Servicio de scoring semántico y generación de sub-scores | Feature | IA/ML | 5 | TICKET-03, TICKET-04 |
| TICKET-06 | Servicio de generación de explicación en lenguaje natural | Feature | IA/ML | 3 | TICKET-05 |
| TICKET-07 | API endpoint para consultar score y explicación de una candidatura | Feature | Backend | 3 | TICKET-05, TICKET-06 |
| TICKET-08 | Componente UI de score en tarjeta Kanban y perfil candidato | Feature | Frontend | 3 | TICKET-07 |
| TICKET-09 | Tests de integración del pipeline de scoring end-to-end | Tarea Técnica | QA | 2 | TICKET-07 |

**Camino crítico**: TICKET-01 → TICKET-03/04 → TICKET-05 → TICKET-06 → TICKET-07 → TICKET-08  
**Capacidad total estimada**: **29 SP** *(el 13 SP original de la US se amplía al detallar los subtareas técnicas — normal en el proceso de sprint planning)*

---

### TICKET-01: Spike — Evaluación de modelos de embeddings y selección de vector DB

**Tipo**: Spike (Investigación)  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 3 puntos de historia  
**Talla**: S  
**Equipo asignado**: IA/ML  
**Dependencias**: Ninguna

#### Descripción

**Propósito**: Antes de implementar el scoring semántico, el equipo de IA/ML debe investigar y seleccionar el modelo de embeddings y la base de datos vectorial más adecuados para las características de LTI (textos en español/inglés, dominio de HR, volumetría esperada).

**Detalles de la investigación**:
- Comparar modelos de embeddings: `text-embedding-ada-002` (OpenAI), `text-embedding-3-small`, `all-MiniLM-L6-v2` (open source) para el dominio de HR (CVs y JDs)
- Evaluar opciones de vector DB: Pinecone (mencionado en PRD), Weaviate, pgvector (extensión de PostgreSQL)
- Benchmarking de precisión con un dataset de muestra de 50 pares CV-JD con labels manuales de relevancia
- Evaluar latencia, coste por query y escalabilidad para el volumen esperado (1M+ embeddings en 18 meses)
- Definir la estrategia de chunking de textos largos (CVs con >2.000 tokens)

#### Criterios de Aceptación

- [ ] Informe técnico (1-2 páginas) con la comparativa de las opciones evaluadas
- [ ] Decisión documentada y justificada sobre el modelo de embeddings a usar
- [ ] Decisión documentada sobre la vector DB (o justificación de usar pgvector en la instancia de PostgreSQL existente)
- [ ] Estimación de coste mensual de la solución elegida para 10.000 candidaturas/mes
- [ ] ADR (Architecture Decision Record) creado y mergeado en el repositorio

#### Definición de Hecho (DoD)

- [ ] Informe revisado y aprobado por el Tech Lead
- [ ] ADR creado con el resultado de la decisión
- [ ] US-07 estimación revisada tras los hallazgos del spike (si aplica)

#### Notas Técnicas
El PRD menciona explícitamente **Pinecone** como vector DB en la estructura de costes (sección 3.1). El spike debe confirmar si Pinecone es la opción óptima o si pgvector puede cubrir las necesidades con menor complejidad operativa.

---

### TICKET-02: Diseño e implementación del esquema de entidad AIScore en base de datos

**Tipo**: Tarea Técnica  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 2 puntos de historia  
**Talla**: XS  
**Equipo asignado**: Backend  
**Dependencias**: Ninguna (puede ejecutarse en paralelo con TICKET-01)

#### Descripción

**Propósito**: Crear la migración de base de datos para la entidad `AIScore` definida en el modelo de datos del PRD (sección 5).

**Detalles técnicos**:
- Implementar la tabla `ai_scores` con los campos del PRD: `id`, `applicationId` (FK a `applications`), `globalScore` (integer 0-100), `scoreBreakdown` (JSONB con sub-scores por dimensión), `explanation` (TEXT), `modelVersion` (STRING para trazabilidad del modelo usado), `generatedAt` (timestamp)
- Relación 1:1 con `Application` (una candidatura tiene como máximo un AIScore activo)
- Implementar índice en `applicationId` para queries frecuentes
- Implementar versionado del score para permitir regeneraciones (campo `version` integer + `supersededBy` FK opcional)

#### Criterios de Aceptación

- [ ] Migración de base de datos creada y ejecutada en el entorno de staging
- [ ] La tabla `ai_scores` contiene todos los campos especificados en el PRD con los tipos de datos correctos
- [ ] El campo `scoreBreakdown` acepta un objeto JSON con sub-scores (validación de esquema a nivel de aplicación)
- [ ] La FK con `applications` tiene constraint de integridad referencial con `ON DELETE CASCADE`
- [ ] Los índices están creados y validados con EXPLAIN ANALYZE en un dataset de prueba de 10.000 filas

#### Definición de Hecho (DoD)

- [ ] Migración revisada y aprobada en PR
- [ ] Tests unitarios para el modelo de datos passing
- [ ] Documentación del esquema actualizada en el wiki técnico del proyecto

---

### TICKET-03: Pipeline de generación de embeddings del perfil del candidato

**Tipo**: Feature  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 5 puntos de historia  
**Talla**: M  
**Equipo asignado**: IA/ML  
**Dependencias**: TICKET-01 (modelo de embeddings seleccionado), TICKET-02 (tabla AIScore disponible)

#### Descripción

**Propósito**: Implementar el microservicio que toma los datos estructurados del CV parseado (campo `resumeParsedJson` de la entidad `Candidate`) y genera el embedding vectorial del perfil del candidato para su almacenamiento en la vector DB.

**Detalles técnicos**:
- El input es el JSON estructurado del CV del candidato (experiencia laboral, habilidades, formación, logros)
- Pre-procesamiento: normalización de texto, eliminación de información PII que pueda introducir sesgo (nombre, género aparente, edad derivada de fechas)
- Generación del embedding con el modelo seleccionado en TICKET-01
- Estrategia de chunking para CVs extensos (>2.000 tokens): generar embedding por sección y combinar mediante pooling
- Almacenamiento del embedding en la vector DB con el `candidateId` y `applicationId` como metadata
- El pipeline es asíncrono: se dispara como job cuando llega una nueva candidatura; no bloquea al candidato durante el proceso de aplicación

#### Criterios de Aceptación

- [ ] El pipeline procesa una candidatura nueva en menos de 30 segundos desde la recepción del CV parseado
- [ ] Los embeddings se almacenan correctamente en la vector DB con los metadatos `candidateId` y `applicationId`
- [ ] El ingreso de PII sensible (nombre, dirección) está excluido del embedding para reducir sesgo
- [ ] El pipeline maneja correctamente CVs sin sección de habilidades (campo opcional), generando un embedding parcial con los datos disponibles
- [ ] Existe un mecanismo de retry (máx 3 intentos) ante fallos del modelo de embeddings externo

#### Definición de Hecho (DoD)

- [ ] Código con cobertura de tests unitarios >80%
- [ ] Test de integración con vector DB en entorno de staging passing
- [ ] Performance validada: P95 de latencia < 15 segundos para CVs estándar
- [ ] PR revisada y aprobada
- [ ] Logs de auditoría del pipeline disponibles en el sistema de observabilidad

---

### TICKET-04: Pipeline de generación de embeddings de la oferta de empleo

**Tipo**: Feature  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 3 puntos de historia  
**Talla**: S  
**Equipo asignado**: IA/ML  
**Dependencias**: TICKET-01

#### Descripción

**Propósito**: Implementar el pipeline de generación de embeddings para las ofertas de empleo, simétrico al de candidatos (TICKET-03).

**Detalles técnicos**:
- El input es la oferta de empleo: `title` + `description` + `requirements` de la entidad `JobPosting`
- Se genera el embedding al publicar la oferta y se regenera automáticamente si se edita la descripción o los requisitos
- Almacenamiento en vector DB con `jobPostingId` como clave
- Las ofertas en estado `draft` también generan embedding (para pre-scoring de candidaturas del talent pool)

#### Criterios de Aceptación

- [ ] El embedding se genera automáticamente al publicar una oferta o al guardar cambios en la descripción/requisitos
- [ ] El embedding actualizado reemplaza al anterior en la vector DB sin crear duplicados
- [ ] Una oferta en estado `closed` conserva su embedding para búsquedas históricas en el talent pool
- [ ] El pipeline se ejecuta en menos de 10 segundos para una oferta estándar

#### Definición de Hecho (DoD)

- [ ] Cobertura de tests >80%
- [ ] Test de integración con vector DB passing
- [ ] PR revisada y aprobada

---

### TICKET-05: Servicio de cálculo de scoring semántico y sub-scores por dimensión

**Tipo**: Feature  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 5 puntos de historia  
**Talla**: M  
**Equipo asignado**: IA/ML  
**Dependencias**: TICKET-03, TICKET-04

#### Descripción

**Propósito**: Implementar el servicio que calcula el score global 0-100 de una candidatura usando la similitud coseno entre los embeddings del candidato y de la oferta, más los sub-scores por dimensión.

**Detalles técnicos**:
- **Score global**: similitud coseno entre embedding del candidato y embedding de la oferta, normalizada a rango 0-100
- **Sub-scores por dimensión** (configurable por empresa, defaults):
  - Experiencia técnica (40%): similitud entre habilidades del candidato y requisitos técnicos de la oferta
  - Años de experiencia (20%): match entre años indicados en la oferta y años calculados del CV
  - Formación académica (10%): match de nivel educativo y área de conocimiento
  - Fit cultural (15%): similitud semántica entre valores/cultura de la empresa y perfil del candidato
  - Logros/impacto (15%): presencia de indicadores cuantificados de impacto en el CV ("reducé el time-to-hire un 40%")
- El resultado se persiste en la tabla `ai_scores` (TICKET-02)

#### Criterios de Aceptación

- [ ] El servicio calcula el score completo (global + 5 sub-scores) en menos de 500ms dado que los embeddings ya están generados
- [ ] El score global está siempre en el rango 0-100 (sin overflow ni valores negativos)
- [ ] Los sub-scores son coherentes con el score global (no puede haber score global de 90 con todos los sub-scores bajos)
- [ ] El servicio expone métricas de latencia P50/P95/P99 en el sistema de observabilidad
- [ ] El resultado del cálculo se persiste correctamente en `ai_scores` con `modelVersion` registrado

#### Definición de Hecho (DoD)

- [ ] Cobertura de tests >80% incluyendo tests de regresión con 20 pares CV-JD de referencia
- [ ] Validación manual de 10 casos representativos por el equipo de producto
- [ ] PR revisada y aprobada
- [ ] Documentación de la fórmula de cálculo del score en el wiki técnico

---

### TICKET-06: Servicio de generación de explicación del score en lenguaje natural

**Tipo**: Feature  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 3 puntos de historia  
**Talla**: S  
**Equipo asignado**: IA/ML  
**Dependencias**: TICKET-05

#### Descripción

**Propósito**: Generar una explicación en lenguaje natural de los factores que más han influido (positiva y negativamente) en el score del candidato, de forma que el Reclutador pueda entender y auditar la recomendación de la IA.

**Detalles técnicos**:
- Input: los sub-scores y los datos estructurados del CV + la oferta
- Output: un texto de 2-4 oraciones que explica los 2-3 factores más determinantes (positivos) y 1-2 gaps detectados
- Usar el LLM (OpenAI/Anthropic según el PRD) con un prompt estructurado para generar la explicación
- La explicación se almacena en el campo `explanation` de la tabla `ai_scores`
- El texto debe estar en el idioma configurado para la empresa (español o inglés)
- Guardar el prompt enviado al LLM junto a la explicación (trazabilidad para auditorías)

#### Criterios de Aceptación

- [ ] La explicación generada menciona al menos 2 factores positivos y 1 gap cuando existan
- [ ] El texto no incluye información PII del candidato que no deba verse (solo referencias a competencias/experiencia, no nombre ni datos identificativos)
- [ ] La explicación se genera en menos de 5 segundos
- [ ] El prompt enviado al LLM queda registrado en la BD para trazabilidad de auditorías de sesgo
- [ ] Si el LLM devuelve un error o timeout, el scorecard se guarda con `explanation = null` sin bloquear el score

#### Definición de Hecho (DoD)

- [ ] Cobertura de tests >80%
- [ ] Revisión manual de la calidad de 20 explicaciones generadas por un miembro del equipo de producto
- [ ] PR revisada y aprobada

---

### TICKET-07: API endpoint REST para consultar score y explicación de una candidatura

**Tipo**: Feature  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 3 puntos de historia  
**Talla**: S  
**Equipo asignado**: Backend  
**Dependencias**: TICKET-05, TICKET-06

#### Descripción

**Propósito**: Exponer el score y la explicación de la IA a través de la API REST de LTI para que el frontend y otros servicios puedan consumirlo.

**Detalles técnicos**:
- **Endpoint**: `GET /api/v1/applications/{applicationId}/ai-score`
- **Autenticación**: Bearer token JWT con validación de que el usuario pertenece a la empresa propietaria de la candidatura (autorización multi-tenant)
- **Respuesta**: payload JSON con `globalScore`, `scoreBreakdown` (sub-scores con etiquetas), `explanation`, `generatedAt`, `modelVersion`
- **Autorización**: Solo usuarios con roles `recruiter`, `hiring_manager`, `admin` pueden consultar el score; los candidatos NO tienen acceso a su propio score
- **Cache**: Implementar cache de 60 segundos en Redis para evitar re-cálculos ante múltiples consultas simultáneas del same `applicationId`
- Si el score aún no ha sido calculado, devuelve HTTP 202 (Accepted) con body `{"status": "processing"}`

#### Criterios de Aceptación

- [ ] `GET /api/v1/applications/{applicationId}/ai-score` devuelve HTTP 200 con el payload completo cuando el score existe
- [ ] Devuelve HTTP 202 con `{"status": "processing"}` cuando el score está en cálculo
- [ ] Devuelve HTTP 404 si la candidatura no existe o pertenece a otra empresa (prevención de tenant leakage)
- [ ] Devuelve HTTP 403 si el usuario tiene rol candidato o no tiene permiso sobre la candidatura
- [ ] El tiempo de respuesta (cache hit) es < 50ms; sin cache < 200ms

#### Definición de Hecho (DoD)

- [ ] Tests unitarios y de integración con cobertura >80%
- [ ] Tests de seguridad: verificar que no hay tenant leakage entre empresas
- [ ] Documentación de la API en OpenAPI 3.0 actualizada
- [ ] PR revisada y aprobada

---

### TICKET-08: Componente UI de visualización del score en tarjeta Kanban y perfil del candidato

**Tipo**: Feature  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 3 puntos de historia  
**Talla**: S  
**Equipo asignado**: Frontend  
**Dependencias**: TICKET-07

#### Descripción

**Propósito**: Implementar los componentes de UI que muestran el score IA al Reclutador en dos contextos: la tarjeta Kanban y el perfil completo del candidato.

**Detalles técnicos**:
- **En la tarjeta Kanban**: mostrar el score como un badge circular con el número (0-100) y un color semafórico (verde >75, amarillo 50-74, rojo <50)
- **En el perfil del candidato**: panel expandible "Score IA" con score global prominente, barra de progreso por sub-score con etiqueta y valor, y la explicación en texto natural
- Estado de carga: mientras el score está procesando, mostrar un spinner con texto "Analizando candidatura..."
- Si el score es null (datos insuficientes), mostrar "Sin score disponible" con icono informativo
- El panel de score debe incluir un tooltip o enlace "¿Cómo se calcula este score?" que explique brevemente la metodología

#### Criterios de Aceptación

- [ ] El badge de score aparece en todas las tarjetas del Kanban un máximo de 5 segundos tras la carga de la vista
- [ ] El panel de score en el perfil muestra global + 5 sub-scores con sus etiquetas y la explicación en texto
- [ ] Los colores semafóricos son accesibles (contraste WCAG AA mínimo): no depender solo del color, incluir texto/icono
- [ ] El componente gestiona correctamente el estado "procesando" sin mostrar contenido vacío ni errores en cascada
- [ ] El componente es responsive y funciona en resoluciones a partir de 768px de ancho

#### Definición de Hecho (DoD)

- [ ] Tests de componente (Jest + Testing Library) passing
- [ ] Revisión de accesibilidad (axe-core) sin errores críticos
- [ ] Revisión visual en Storybook aprobada por diseño
- [ ] PR revisada y aprobada

---

### TICKET-09: Tests de integración end-to-end del pipeline de scoring

**Tipo**: Tarea Técnica  
**User Story**: US-07 — Scoring semántico automático de candidaturas con IA  
**Épica**: EPIC-04 — AI Screening  
**Prioridad**: Alta  
**Estimación**: 2 puntos de historia  
**Talla**: XS  
**Equipo asignado**: QA  
**Dependencias**: TICKET-07, TICKET-08

#### Descripción

**Propósito**: Implementar tests E2E que validen el pipeline completo de scoring desde la recepción de una candidatura hasta la visualización del score en la UI.

**Detalles técnicos**:
- Escenario 1 (Happy Path): candidatura nueva → parseo CV → generación embeddings → scoring → score visible en Kanban
- Escenario 2 (CV sin parsear): candidatura con CV no parseado → estado "Sin score disponible" en UI
- Escenario 3 (Tenant isolation): usuario de empresa A no puede ver score de candidatura de empresa B
- Tests de regresión con un conjunto de 15 pares CV-JD de referencia (golden dataset) donde el score esperado es conocido; validar que el score generado no difiere en más de ±10 puntos de la referencia

#### Criterios de Aceptación

- [ ] Los 3 escenarios E2E están implementados y pasan en CI/CD
- [ ] El golden dataset de 15 pares está documentado y el test de regresión pasa con tolerancia ±10 puntos
- [ ] El test de tenant isolation pasa sin excepción
- [ ] Los tests se ejecutan en menos de 5 minutos en el pipeline CI

#### Definición de Hecho (DoD)

- [ ] Tests integrados en el pipeline CI/CD (GitHub Actions o equivalente)
- [ ] PR revisada y aprobada

---

## 5. Resumen de Estimación

### Estimación del MVP (Must Have — Sprints 1–2)

| Sprint | User Stories | Puntos de historia |
|--------|-------------|-------------------|
| Sprint 1 | US-04, US-01, US-03 | 16 SP |
| Sprint 2 | US-05, US-07, US-02 | 26 SP |
| **Total MVP** | **6 User Stories** | **42 SP** |

### Estimación Detallada — US-07 (Sprint 2)

| Ticket | Equipo | SP | Sprint |
|--------|--------|----|--------|
| TICKET-01 (Spike embeddings) | IA/ML | 3 | Sprint 2 — Semana 1 |
| TICKET-02 (Esquema AIScore BD) | Backend | 2 | Sprint 2 — Semana 1 |
| TICKET-03 (Embeddings candidato) | IA/ML | 5 | Sprint 2 — Semana 1-2 |
| TICKET-04 (Embeddings oferta) | IA/ML | 3 | Sprint 2 — Semana 1 |
| TICKET-05 (Servicio scoring) | IA/ML | 5 | Sprint 2 — Semana 2 |
| TICKET-06 (Explicación NL) | IA/ML | 3 | Sprint 2 — Semana 2 |
| TICKET-07 (API endpoint) | Backend | 3 | Sprint 2 — Semana 2 |
| TICKET-08 (UI score) | Frontend | 3 | Sprint 2 — Semana 2 |
| TICKET-09 (Tests E2E) | QA | 2 | Sprint 2 — Semana 2 |
| **Total** | | **29 SP** | |

> **Nota**: La US-07 se estima en 13 SP a nivel de backlog (granularidad de historia). Al descomponer en tickets durante el sprint planning se identifican 29 SP de trabajo técnico — la diferencia refleja el nivel natural de detalle adicional que emerge en la planificación técnica y es un resultado esperado y aceptable en la metodología ágil.

### Estimación Total del Backlog

| Categoría | User Stories | Puntos totales |
|-----------|-------------|----------------|
| Must Have | 6 | 42 SP |
| Should Have | 4 | 34 SP |
| Could Have | 2 | 13 SP |
| **Total Backlog** | **12** | **89 SP** |

Asumiendo una velocidad de equipo de ~20-25 SP/sprint (equipo de 4-5 developers) y sprints de 2 semanas, el MVP funcional estaría disponible en **aproximadamente 8 semanas (4 sprints)** con todas las historias Must Have y Should Have implementadas.
