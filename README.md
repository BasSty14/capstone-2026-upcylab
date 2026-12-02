# Circularidad y manejo de residuos de fabricación digital

## Capstone Intermedio 2026

**Equipo:** Upcylab
**Desafío:** Circularidad y manejo de residuos de fabricación digital (Desafío 05 - Sostenibilidad)  
**Contraparte:** Municipalidad de Providencia / Hub Providencia · Lab881  
**Estado actual:** En desarrollo

![Foto del equipo](imagenes/S01/Foto_Grupo.jpeg)

## Descripción

Este proyecto aborda la gestión de residuos críticos generados por la fabricación digital en el laboratorio Lab881 de la Municipalidad de Providencia (Hub Providencia). Específicamente, se concentra en los flujos no resueltos actualmente: los residuos derivados de la impresión 3D en resina (fotopolímeros, soportes, piezas defectuosas y residuos de curado/limpieza) y los descartes asociados a la cortadora láser. El objetivo es diseñar e implementar una alternativa técnicamente viable que reduzca, segregue, reutilice, valorice o gestione de manera segura estos materiales, integrándose armónicamente al funcionamiento real del laboratorio y beneficiando a sus operadores, usuarios y gestores de residuos.

## Equipo

| Integrante | Carrera o especialidad | Usuario de GitHub |
|---|---|---|
| Juan Perez | Ingeniería Civil en Computación e Informática | @JuanPerezC893 |
| Maria Pino | Ingeniería Civil en Computación e Informática |  @panther314 |
| Martina Pérez | Ingeniería Civil en Computación e Informática | @mrtnariela |
| Bastian Cárcamo | Ingeniería Civil Industrial | @bassty14 |

## Valores del equipo

- **Rigurosidad técnica:** Fundamentar cada propuesta en datos cuantificados, evidencias de campo y criterios de seguridad ambiental.
- **Empatía y colaboración:** Diseñar soluciones considerando las necesidades operativas reales de los encargados y usuarios del Lab881.
- **Compromiso sustentable:** Promover la economía circular y la reducción del impacto ambiental de la tecnología de fabricación digital.

## Normas de funcionamiento

1. **Asistencia y puntualidad:** Asistir a las reuniones semanales de equipo y sesiones con la contraparte, avisando con al menos 12 horas de anticipación en caso de imprevistos.
2. **Comunicación transparente:** Mantener una comunicación activa y centralizada en los canales oficiales acordados (Slack/WhatsApp y GitHub).
3. **Responsabilidad individual:** Cumplir con los entregables asignados en las fechas pactadas en el plan inicial.
4. **Resolución de desacuerdos:** Los desacuerdos se discutirán abiertamente basándose en criterios técnicos, viabilidad operativa e impacto. Si no hay consenso, se definirá por votación de mayoría simple o consulta con el equipo docente/contraparte.
5. **Registro de decisiones:** Todas las decisiones estratégicas o modificaciones al proyecto se registrarán en la bitácora del repositorio dentro de las 24 horas posteriores a la reunión.

## Desafío inicial

El desafío consiste en abordar la problemática de los residuos de fabricación digital en Lab881 que actualmente no cuentan con un circuito de valorización o disposición adecuada, enfocándose en la impresión 3D de resina y los residuos de la cortadora láser (dado que el PLA ya es gestionado mediante convenio con REBASE). 

* **Lo que sabemos:** La resina fotopolimérica representa un riesgo por su toxicidad y manipulación, mientras que los descartes del corte láser carecen de un protocolo claro de separación y reciclaje.
* **Lo que no sabemos:** El volumen mensual exacto y la composición detallada de los residuos de resina y materiales de corte láser generados en el Lab881.
* **Supuestos a comprobar:** Es factible implementar un procedimiento de segregación/tratamiento in situ de resina que sea seguro y práctico para los usuarios, y existen alternativas viables de valorización o gestión limpia para los descartes de corte láser dentro del ecosistema del Hub Providencia.

## Objetivo SMART del equipo

Diseñar, validar y pilotar una alternativa técnicamente viable para la segregación, reducción, valorización o gestión segura de los residuos de impresión 3D en resina y/o cortadora láser en el Lab881 de Providencia, logrando un diagnóstico cuantificado del 100% del flujo seleccionado e implementando un prototipo o procedimiento demostrable funcional antes del 20 de noviembre de 2026.

## Compromisos individuales

| Integrante | Compromiso |
|---|---|
| María Ignacia Pino | Liderar 1 reunión de seguimiento/semana y documentar en Docs en 24h. | 
| Juan Perez | Responder WhatsApp en <24h y coordinar reuniones con 48h de anticipación. | 
| Martina Pérez | Presentar 2 referentes de soluciones de residuos (resina/láser). | 
| Bastián Cárcamo | Realizar al menos un commit documentado por semana. |

## Usuarios y contexto

* **¿Quiénes viven el problema?** El equipo operador del Lab881 (quienes manipulan y acopian los desechos diario), las personas usuarias del laboratorio (emprendedores, estudiantes y creativos que generan los residuos) y los gestores de residuos finales.
* **¿Dónde ocurre?** En las instalaciones del laboratorio de fabricación digital Lab881, ubicado en el Hub Providencia de la Municipalidad de Providencia.
* **Evidencia actual:** Existe un convenio activo con REBASE exclusivamente para PLA, pero los residuos de resina (soportes, cubetas, baños de alcohol isopropílico/resina) y retazos/residuos del corte láser se acumulan o se desechan sin un tratamiento estandarizado ni circuito circular.

## Plan inicial

| Actividad | Responsable(s) | Fecha | Estado |
|---|---|---|---|
| Visita técnica al Lab881 y entrevistas a operadores | Martina Pérez | 05-09-2026 | Completado |
| Levantamiento cuantitativo y caracterización de residuos (resina/láser) | Juan Pérez | 12-09-2026 | Completado |
| Definición del flujo prioritario y benchmarking de soluciones | Todo el equipo | 19-09-2026 | Completado |
| Diseño conceptual y desarrollo del prototipo / procedimiento | María Ignacia Pino, Bastián Cárcamo | 03-10-2026 | Completado |
| Pruebas piloto y validación en terreno con contraparte | Todo el equipo | 17-10-2026 | Completado |

## Prototipo de registro y dashboard

El código de la estación ESP32 y del dashboard está en [software/upcylab](software/upcylab/README.md). Incluye instrucciones de configuración, API y pruebas. El prototipo actual simula el peso con un potenciómetro y representa el ciclo con un LED; no valida curado UV.

**Dashboard:** https://upcylab-dashboard.vercel.app

## Índice de la bitácora

- [S01 - Inicio del Ramo e Introducción al Proyecto Capstone](bitacora/S01.md)
- [S02 - Identidad del equipo y desafío](bitacora/S02.md)
- [S03 - Mapa Conceptual y Mapa de Empatía](bitacora/S03.md)
- [S04 - Suspensión por Torneo Deportivo "Trofeo Mayor" y Continuidad de Empatía](bitacora/S04.md)
- [S05 - Presentación de Pitch del Problema y Enfoque del Proyecto](bitacora/S05.md)
- [S06 - Receso Académico por Fiestas Patrias y Preparación de Terreno](bitacora/S06.md)
- [S07 - Visita a Terreno y Validación de Supuestos (Lab881)](bitacora/S07%20%28visita%20al%20hub%29.md)
- [S08 - Suspensión por Paro Nacional y Sistematización de Visita a Lab881](bitacora/S08%20%28paro%29.md)
- [S09 - Paralización de la Carrera de Informática y Análisis de Referentes](bitacora/S09%20%28paro%29.md)
- [S10 - Tutoría Docente y Reorganización General de la Bitácora en GitHub](bitacora/S10%20%28paro%29.md)
- [S11 - Seguimiento del equipo y actividad de observación](bitacora/S11.md)
- [S13 - Planificación del prototipo, presentación de la solución y desafío del marshmallow](bitacora/S13.md)
- [S14 - Presentación de avance, plan de pruebas y preparación del stand](bitacora/S14.md)
- [S15 - Implementación del prototipo ESP32, registro por Wi-Fi y dashboard en Vercel](bitacora/S15.md)
- [S16 - Integración del circuito en la caja y cierre del prototipo demostrativo](bitacora/S16.md)

## Decisiones relevantes

| Fecha | Decisión | Evidencia o criterio utilizado |
|---|---|---|
| 27-08-2026 | Exclusión del material PLA del alcance del proyecto | La ficha del desafío especifica que el PLA ya cuenta con canal de gestión mediante convenio con REBASE. |
| 27-08-2026 | Priorización de los flujos de impresión en resina y cortadora láser | Definido según los criterios de la contraparte por presentar mayores dificultades ambientales y de gestión. |

## Próximo hito

Presentar el diagnóstico cuantificado del flujo de residuos seleccionado en el Lab881 y la caracterización de las necesidades de los operadores. Se comprobará el éxito del hito mediante la entrega del informe de diagnóstico y la aprobación técnica del mapa de flujo por parte de la contraparte (Hub Providencia).

## Uso y licencia

Por definir con el equipo docente y la contraparte (Municipalidad de Providencia / Hub Providencia · Lab881). No reutilizar ni publicar información reservada sin autorización.
