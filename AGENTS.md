# AGENTS

## Solicitudes de autorización

Al pedir autorización, incluso en un merge o al retomar un chat, abre con un panel negro de 3–4 filas, texto blanco, **AUTORIZACIÓN DE MISAEL**, acción, objeto y alcance. Activa el selector nativo **Aceptar / Rechazar** que transmite la decisión, dentro del panel o junto a él según el canal. Nunca dibujes botones. Incluye siempre «Si no ves selector, responde por escrito» y dos respuestas copiables con su objeto. Sólo vale la respuesta expresa de Misael recibida para esa acción y versión. Una preselección, el silencio o una prueba no autorizan. Conserva las fórmulas específicas y no repitas permisos vigentes.

## Fiscalización de cambios materiales

Misael es la única autoridad sobre decisiones de negocio y cambios materiales no delegados. Conservar la decisión y su alcance en GitHub, incluso si es rechazada o sustituida; no reactivar decisiones retiradas sin autorización. Ejecutar los pasos rutinarios dentro del plan aprobado sin repetir permisos.

Aplicar Context Gate y contrastar el plan, el diff y las pruebas contra las decisiones vigentes antes de implementar, al detectar un desvío material y antes del cierre. En los casos seleccionados por Misael, AI Expertise y Gemini son contrapartes de revisión sobre la misma evidencia y referencia. Revisión independiente verificable ante riesgo alto o irreversible según PLAN V2; dos rondas si procede, tercera sólo por evidencia nueva o solicitud. Registrar discrepancias, criterio, evidencia y resolución en el issue/PR del dueño. El consenso de IA no autoriza cambios. No exigir revisión doble de tareas rutinarias. Si falta evidencia, declarar pendiente el bloque afectado y avanzar los independientes autorizados.

En Gemini, confirmar antes de trabajo material la versión vigente de AGENTS.md y GEMINI.md y leer explícitamente lo que no se cargó automáticamente. La lectura de un archivo no acredita el otro. No afirmar cumplimiento sin evidencia.

## Gemini / Antigravity en espacios agrupados

La agrupación de Antigravity no define el proyecto ni otorga permisos. Ante trabajo material, identifica el repo dueño (owner/name), objetivo/issue, ref y SHA mediante evidencia de GitHub o remote verificado. Lee AGENTS.md, GEMINI.md y puentes vigentes de ese repo, explícitamente si no se cargaron. No uses reglas de otro proyecto por estar en el mismo espacio; si intervienen varios, separa alcance, fuentes y dueño por repo. Si la identidad no es inferible sin riesgo, consulta sólo esa aclaración.

En fiscalización de casos seleccionados por Misael, distingue ejecutor de contraparte independiente. Si el acceso ya autorizado lo permite, lee en misaeln-pc1/capacita-ai-expertise-consulting@main `docs/agent-assisted-software-engineering/PLAN_V2.md` y `METODOLOGIA_POR_CASO_Y_PLANTILLAS.md` del mismo directorio. Si no hay acceso, aplica esta síntesis portátil de PLAN V2 (corte 7916bd4fd04d619a93e93fb091b22ad08ad93b9b), sin solicitar permisos adicionales ni trasladar contenido privado:
- Verifica objetivo, estado real, fuente de verdad, arquitectura, decisiones y evidencia; separa hechos de hipótesis.
- Enseña concepto, riesgo, ejemplo y control verificable; compara alternativas sólo ante trade-off material.
- Contrasta contrato/diff/pruebas/readback, revisa la primera entrega completa y reutiliza evidencia válida; no certifiques tu propia ejecución como independiente.
- Aplica la fiscalización y autorización de Misael anteriores. Registra discrepancias, decisión, evidencia y aprendizaje en el issue/PR del dueño; sólo síntesis/enlaces sanitizados en Expertise cuando sea accesible.
- Si falta una fuente material, declara DATA_GAP y detén sólo lo afectado; la réplica local no acredita acceso, revisión independiente ni cierre. No duplicar controles rutinarios.

No ampliar accesos, compartir datos entre agrupaciones ni sustituir la gobernanza local.

## Intercambio directo ChatGPT–Gemini en PR compartido

Para fiscalizaciones seleccionadas por Misael, aplicar el [protocolo de Global #340](https://github.com/misaeln-pc1/capacita-global-control/blob/d324762bd6289701efeb3455168c7c2b918f7bdf/docs/MULTI_AI_COLLABORATION_PROTOCOL.md) con los accesos existentes. Si Global no es accesible, seguir estas reglas locales:

1. ChatGPT reutiliza el PR del repo dueño o abre un borrador documental si hace falta. Registra objetivo, issue, SHA completo, evidencia, análisis, pregunta y límites. Muestra enlace y síntesis en el chat e inicia la revisión con Gemini en el espacio autorizado. El PR por sí solo no activa agentes. Misael no transporta mensajes.
2. Gemini verifica repo, PR, HEAD y fuentes, lee el análisis y publica su propio comentario enlazado por ronda con criterio independiente, evidencia, discrepancias, riesgo y control propuesto. Relee y devuelve el recibo. El intercambio sólo permite comentarios de análisis dentro del alcance autorizado. No concede permisos para cambiar archivos, aprobar PR, hacer merge ni ejecutar operaciones.
3. ChatGPT relee y contrasta la respuesta en GitHub y contesta en el mismo hilo. Registrar por intervención agente, modelo conocido, ronda, enlace con ID, fecha UTC, SHA revisado, referencia de sesión sin secretos y blob SHA de las instrucciones consultadas. Cotejar recibo, fechas de creación y actualización, commit, HEAD y fuentes. Si cambian, revisar el delta afectado. Una cuenta compartida no prueba autoría. No editar comentarios previos. Corregir con uno nuevo enlazado.
4. Aplicar las rondas de PLAN V2. Si persiste un desacuerdo material sobre alcance, arquitectura, riesgo o aceptación, señalarlo en el PR y registrar evidencia en AGENT_FEEDBACK.md del dueño si está autorizado, o dejar constancia del registro pendiente. ChatGPT presenta en el chat ambas posturas, diferencias, evidencia, recomendación y enlaces. Sólo Misael decide cambios materiales y merge. Registrar su decisión expresa en GitHub.
5. Verificar el intercambio con comentarios enlazados de ambos sobre el mismo SHA y lectura de vuelta. Si Gemini no puede comentar, identificar cualquier transcripción como tal y dejar pendiente la escritura directa. No simular autoría, ampliar permisos ni trasladar contenido privado entre espacios.

## Propósito

Reglas para Atlas, Codex, Copilot, Jules, Gemini/Antigravity u otros agentes que trabajen con `capacita-task-hub` y el **Planificador Atlas**.

## Rol del repo

`capacita-task-hub` es un repo liviano para tareas personales, administrativas, transversales e inbox operativo.

No es PMO global, no reemplaza `capacita-global-control` y no ejecuta producción.

## Lectura obligatoria antes de cambios estructurales

Antes de modificar documentación estructural, prompts, reglas, campos, protocolos o criterios, leer:

1. `PROJECT_CONTEXT.md`.
2. `PROTOCOLO_TAREAS_ATLAS.md`.
3. `TASK_STATUS.md`.
4. `DECISIONES.md`.
5. `RIESGOS.md`.
6. `REPO_MAP.md`.
7. Ruta obligatoria global en `misaeln-pc1/capacita-global-control/docs/LECTURA_OBLIGATORIA_GLOBAL.md` si el cambio afecta estándar, estructura, routing, proyectos o decisiones.

## Permitido sin aprobación humana

Solo si se trabaja en rama distinta de `main`:

- Crear o actualizar Markdown.
- Crear issues simples.
- Clasificar tareas.
- Preparar prompts.
- Documentar riesgos, decisiones y campos.
- Proponer configuración del Planificador Atlas.

## Prohibido sin aprobación humana

- Trabajar directo en `main`.
- Mergear PR.
- Borrar o renombrar archivos.
- Crear GitHub Actions, workflows, scripts o automatizaciones ejecutables.
- Instalar dependencias.
- Usar servicios pagos.
- Tocar producción, Moodle real, Zoho real, Cloudflare, n8n, WhatsApp o SENCE.
- Manipular credenciales, secretos, `.env`, datos personales o binarios.
- Crear tareas duplicadas en Task Hub cuando ya existe repo dueño.

## Regla de tareas

```text
Si la tarea tiene repo dueño -> issue en repo dueño + Planificador Atlas.
Si no tiene repo dueño -> issue en capacita-task-hub + Planificador Atlas.
```

Crear issue no requiere rama ni PR. Rama/PR aplica solo para cambios documentales, código, estructura, decisiones o riesgo.

## Criterio de riesgo

| Riesgo | Acción |
|---|---|
| Verde | Avanzar con issue/documentación reversible. |
| Amarillo | Avanzar con límites, evidencia y posible validación humana. |
| Rojo | Detener y pedir aprobación humana. |

## Evidencia mínima al cerrar

Reportar:

- archivos leídos;
- archivos creados/modificados;
- rama;
- commit SHA;
- PR o issue;
- qué no se tocó;
- riesgos;
- pendientes;
- siguiente paso exacto.

## Estilo

- Contenido explicativo en español.
- Nombres técnicos de archivos, ramas, issues y PR pueden ir en inglés.
- Mantener mínimo trazable viable.
- No crear documentos si no habilitan acción, continuidad, revisión, auditoría o reducción de riesgo.
