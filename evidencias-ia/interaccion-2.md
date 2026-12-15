# Evidencia técnica de IA #2: Análisis del caso real de Revolut y priorización de acciones para el hallazgo H1

## 1. Objetivo

Analizar el incidente de ciberseguridad ocurrido en Revolut en septiembre de 2022, identificando sus características, similitudes y diferencias con una posible operación de la empresa en Ecuador.

Además, comparar dos alternativas de solución para el hallazgo H1, relacionado con los accesos privilegiados del personal de soporte y la notificación de incidentes de seguridad.

La finalidad de esta interacción fue determinar qué acción debería implementar primero Revolut, justificar su prioridad y establecer las evidencias necesarias para comprobar su cumplimiento.

## 2. Herramienta, modelo y fecha

- **Herramienta:** Google Gemini (interfaz web).
- **Modelo declarado:** Hydrogen.
- **Configuración:** Nivel alto.
- **Fecha de inicio de la conversación:** 13 de diciembre de 2026.
- **Fecha de consulta registrada:** 14 de diciembre de 2026.
- **Responsable de la consulta:** Salma.
- **Responsable de la revisión de la evidencia:** Priscila.

## 3. Configuración y contexto

Se utilizaron las funciones de consulta conversacional, análisis de documentos PDF y Markdown y búsqueda de fuentes relacionadas con el caso real de Revolut.

No se registraron instrucciones personalizadas adicionales a los prompts de la conversación.

La interacción tomó como referencia los avances realizados por los integrantes del equipo, especialmente los hallazgos identificados en el expediente y las disposiciones del marco regulatorio ecuatoriano.

### Documentos proporcionados

1. `Propuesta de Debida Diligencia Regulatoria - Revolut (Ecuador).pdf`: propuesta inicial del caso de estudio y marco normativo.
2. `Planificación de Taller - Debida Diligencia Revolut.pdf`: distribución de responsabilidades, entregables y estructura del expediente.
3. [[03-Hallazgos]]: documento que contiene los tres hallazgos identificados por el equipo.
4. [[evidencias-ia/interaccion-1|Interacción 1]]: referencia para la organización de la evidencia técnica de IA.

## 4. Prompts ejecutados

Se seleccionaron las consultas directamente relacionadas con el alcance de la investigación, el análisis del caso real y la comparación de acciones.

Se excluyeron las consultas exclusivamente operativas sobre GitHub y Obsidian. Las síntesis se identifican como tales para distinguirlas de los prompts originales.

### Prompt 1. Identificación del alcance y dependencias de la investigación

> Necesito que me ayudes con lo que tiene que realizar la persona numero 4, primero necesito que me ayudes con que es lo que necesitaria de documentos de las otras personas para poder realizar la parte de la persona numero 4 o si solamente es una tarea independiente, además necesito que me ayudes con los pasos que debo de realizar para utilizar el obsidian.


### Prompt 2. Análisis del caso real de Revolut

> bien entonces comencemos solamente con el 05-Caso-Real.md, dame toda la información que debo de considerar para analizarla y poner en el documento sobre el caso. además ayudame a tener una idea de como debo redactar el .md 

### Prompt 3. Comparación de acciones y decisión prioritaria

> Bien ahora con la siguiente informacion que es el de 03 hallazgo, lo perteneciente a la persona 3, necesito que me des una síntesis de la desicion prioritaria, adem[as de realzar la comparativa de acciones que se coordina con la persona 6, necesito que me de los enlaces oficiales de las fuentes utilizadas para el caso real de Revolut.

## 5. Respuesta obtenida

Se presentan los fragmentos relevantes de las respuestas de Gemini registrados por Salma

### Respuesta al prompt 1

> Tu tarea es parcialmente dependiente: puedes adelantar 05-Caso-Real.md de forma 100 % independiente ahora mismo, pero para cerrar 04-Decision-Prioritaria.md necesitas alinearte con Persona 3 y coordinar un registro con Persona 6.

La respuesta permitió identificar la relación entre el caso real, los hallazgos y la decisión prioritaria dentro del expediente.

### Respuesta al prompt 2

Fragmento registrado por Salma:

> En septiembre de 2022, Revolut sufrió un ataque informático en el que una persona externa logró engañar a empleados del área de atención al cliente (técnica conocida como ingeniería social) para obtener sus credenciales de acceso a las herramientas internas de soporte. Con esos accesos, el atacante ingresó sin autorización a la base de datos de clientes durante un tiempo limitado y expuso información personal de más de 50.000 usuarios a nivel mundial 

La respuesta permitió relacionar el incidente con los riesgos de acceso a información personal y la necesidad de implementar controles de seguridad.

La atribución específica del incidente al personal de soporte fue revisada posteriormente, debido a que la fuente oficial no confirma ese detalle.

### Respuesta al prompt 3

Fragmento registrado por Salma:

> Antes de permitir que usuarios en Ecuador se registren o envíen sus documentos de identidad, Revolut debe asegurar los accesos internos de su equipo de atención al cliente (soporte) y adaptar su plan de respuesta ante incidentes a los plazos legales de Ecuador (Acción A). 

**Síntesis de la respuesta:** Gemini propuso comparar una alternativa preventiva, basada en la restricción de accesos y la preparación de procedimientos de respuesta, con una alternativa centrada en el monitoreo de alertas y la capacitación del personal.

### Comparación de las alternativas identificadas

| Criterio | Acción A: Control preventivo de accesos y respuesta ante incidentes | Acción B: Monitoreo de alertas y capacitación |
| --- | --- | --- |
| Enfoque | Prevención y reducción de la exposición de información. | Detección de comportamientos anómalos y concientización del personal. |
| Control de accesos | Limita los permisos de los trabajadores según sus funciones. | No modifica directamente los permisos existentes. |
| Protección de datos | Reduce la cantidad de información que podría quedar expuesta. | Depende de la detección oportuna y de la actuación del personal. |
| Cumplimiento normativo | Contribuye a establecer controles de seguridad y procedimientos de notificación. | Requiere medidas adicionales para atender las obligaciones identificadas. |
| Viabilidad | Requiere confirmar la infraestructura disponible y realizar pruebas técnicas. | Requiere comprobar la cobertura de alertas y la capacidad del equipo de respuesta. |

La comparación favoreció la Acción A como medida prioritaria, considerando que permite reducir la exposición de datos desde el inicio de las operaciones.

La Acción B se consideró una medida complementaria, debido a que la capacitación y el monitoreo también contribuyen a la seguridad de la información.

## 6. Verificación

El análisis generado mediante inteligencia artificial se contrastó con los documentos del expediente, las referencias normativas recopiladas y las fuentes públicas relacionadas con Revolut.

| Afirmación o propuesta revisada | Fuente y disposición contrastada | Resultado |
| --- | --- | --- |
| Revolut sufrió un incidente de seguridad en septiembre de 2022 relacionado con ingeniería social. | Comunicado de la Autoridad de Protección de Datos de Lituania (VDAI), publicado el 20 de septiembre de 2022. | **Contrastado:** La autoridad informó sobre el inicio de una investigación relacionada con un acceso no autorizado mediante ingeniería social, según la información preliminar. |
| El incidente afectó a más de 50.000 clientes. | Comunicado de la VDAI, apartado sobre información preliminar de la vulneración. | **Precisado:** Aproximadamente 50.150 clientes pudieron verse afectados. No debe presentarse esta cifra como un número definitivo de víctimas confirmadas. |
| El incidente se originó específicamente en el área de soporte al cliente. | Comunicado de la VDAI y revisión de [[05-Caso-Real]]. | **Corregido:** La fuente oficial no identifica el área de trabajo de la persona involucrada. El acceso privilegiado en soporte se mantiene como un escenario de riesgo planteado por el grupo. |
| Los incidentes de seguridad deben notificarse dentro de los términos establecidos por la normativa ecuatoriana. | LOPDP, artículos 43 y 46; Resolución SPDP-SPD-2026-0040-R, artículo 8; [[02-Marco-Regulatorio]]. | **Contrastado:** Se diferenciaron las obligaciones de notificación según los responsables, destinatarios, condiciones y términos aplicables. |
| Todos los incidentes deben notificarse en un máximo de 72 horas. | Ley Orgánica para el Fortalecimiento de la Ciberseguridad, artículos 20-G y 20-K. | **Corregido:** El plazo de 72 horas no se aplica automáticamente a todos los incidentes. Deben evaluarse las condiciones establecidas en la normativa. |
| Las infracciones graves de protección de datos pueden generar multas económicas. | LOPDP, artículos 68 y 72. | **Contrastado:** Para las entidades privadas, las infracciones graves pueden generar multas del 0,7 % al 1 % del volumen de negocio, según las condiciones legales correspondientes. |
| La restricción de accesos es una medida prioritaria para reducir el riesgo identificado en H1. | LOPDP, artículos 37 y 39 al 42; [[03-Hallazgos]] y [[04-Decision-Prioritaria]]. | **Aceptado:** La medida contribuye a reducir la exposición de información y permite establecer controles preventivos verificables. |
| El monitoreo y la capacitación son suficientes como única medida de seguridad. | Comparación de alternativas en [[04-Decision-Prioritaria]]. | **Descartado como medida única:** Aunque contribuyen a prevenir y detectar incidentes, no sustituyen la restricción de permisos ni los procedimientos de respuesta. |

### 6.1. Revisión complementaria del expediente

Durante la integración y revisión de la evidencia técnica se identificaron dos aspectos que requerían mayor precisión.

**Primero: diferenciación entre hechos documentados e inferencias.**

El comunicado de la autoridad lituana menciona un incidente relacionado con ingeniería social y aproximadamente 50.150 clientes potencialmente afectados.

Sin embargo, no identifica específicamente al personal de soporte como origen del incidente ni confirma el alcance exacto de los permisos utilizados.

Por esta razón, el acceso privilegiado en soporte se presenta como una hipótesis de riesgo para una posible operación de Revolut en Ecuador, y no como un hecho confirmado del incidente de 2022.

**Segundo: condiciones de notificación de incidentes de seguridad.**

Los artículos 20-G y 20-K de la Ley Orgánica para el Fortalecimiento de la Ciberseguridad establecen condiciones específicas para determinar cuándo corresponde realizar una notificación al ente rector.

Para el sector privado, debe evaluarse si la entidad presta servicios esenciales u opera infraestructura crítica y si el incidente cumple los criterios establecidos en la normativa.

Cuando corresponda, el aviso debe realizarse de manera inmediata, con un máximo de 72 horas desde la detección.

Esta obligación debe distinguirse de las notificaciones de vulneraciones de datos personales contempladas en los artículos 43 y 46 de la LOPDP.

Las precisiones incorporadas permiten mantener la coherencia entre [[05-Caso-Real]], [[03-Hallazgos]], [[02-Marco-Regulatorio]] y [[04-Decision-Prioritaria]].

### 6.2. Evidencias verificables de cumplimiento

Para comprobar la implementación de la Acción A, se identificaron cuatro evidencias que deberían solicitarse a Revolut:

1. **Matriz de roles y permisos:** permite comprobar que cada trabajador accede únicamente a la información necesaria para realizar sus funciones.
2. **Registros de autenticación:** permiten verificar el uso de mecanismos de acceso resistentes a la suplantación de identidad, como FIDO2/WebAuthn.
3. **Procedimiento de respuesta ante incidentes:** permite comprobar que existen responsables, destinatarios, condiciones y términos de notificación definidos conforme a la normativa ecuatoriana.
4. **Informe de simulacro de seguridad:** permite evaluar la capacidad del equipo para detectar, contener y gestionar un incidente, utilizando datos ficticios.

Estas evidencias constituyen mecanismos de comprobación propuestos por el grupo. No representan controles cuya implementación en Ecuador haya sido confirmada por Revolut.

### 6.3. Fuentes institucionales y empresariales

- [Autoridad de Protección de Datos de Lituania - Comunicado sobre el incidente de Revolut de 2022](https://vdai.lrv.lt/en/news/the-state-data-protection-inspectorate-has-initiated-an-investigation-regarding-personal-data-breach-in-revolut/).
- [Revolut - Aviso de privacidad del cliente](https://www.revolut.com/legal/privacy/).
- [Revolut - Portal de documentación legal](https://www.revolut.com/legal/).
- [Revolut - Centro de ayuda sobre seguridad y privacidad](https://help.revolut.com/en-IT/help/more/security-data-privacy/).
- [Ley Orgánica de Protección de Datos Personales](https://www.gob.ec/sites/default/files/regulations/2022-08/Ley-Org%C3%A1nica-Protecci%C3%B3n-Datos-Personales.pdf).
- [Registro Oficial N.º 290, del 22 de mayo de 2026](https://www.registroficial.gob.ec/quinto-suplemento-no-290/).

Las referencias adicionales se encuentran consolidadas en [[Fuentes]].

### 6.4. Registro de la revisión complementaria

- **Herramienta de apoyo:** ChatGPT.
- **Modelo:** GPT-6.2.
- **Fecha:** 15 de diciembre de 2026.
- **Contexto:** Documentos del expediente, registro original de Salma, exportación de la conversación de Gemini y correcciones incorporadas durante la integración del repositorio.
- **Finalidad:** Revisar la consistencia de la evidencia técnica, diferenciar los hechos documentados de las inferencias y mantener la coherencia con la decisión prioritaria del equipo.

## 7. Decisión del grupo

### Información aceptada

Se aceptó la comparación de las alternativas propuestas para resolver el hallazgo H1 y se seleccionó la Acción A como medida prioritaria antes de una posible operación de Revolut en Ecuador.

Esta acción comprende:

- Restricción de permisos según las funciones del personal.
- Ocultamiento de información sensible cuando no sea necesaria.
- Implementación de mecanismos de autenticación resistentes a la suplantación.
- Adaptación de los procedimientos de respuesta y notificación de incidentes.

### Información corregida

Se precisaron las afirmaciones relacionadas con:

- La cantidad de clientes potencialmente afectados por el incidente de 2022.
- La falta de confirmación sobre la participación específica del personal de soporte.
- Las condiciones de aplicación del plazo de 72 horas para la notificación de incidentes.
- La diferenciación entre hechos documentados, riesgos hipotéticos y recomendaciones del grupo.

### Información descartada

Se descartó la Acción B como única medida prioritaria, debido a que el monitoreo de alertas y la capacitación del personal no reducen directamente el alcance de los permisos de acceso existentes.

No obstante, estas medidas se mantienen como controles complementarios dentro de una estrategia integral de seguridad.

También se descartaron las afirmaciones que atribuían características específicas al incidente de 2022 sin contar con respaldo suficiente en la fuente oficial.

### Justificación

La Acción A se considera prioritaria porque permite reducir la exposición de información personal y financiera procedente de distintos procesos de Revolut.

La restricción de accesos contribuye a limitar el impacto de posibles incidentes, mientras que los procedimientos de respuesta permiten organizar las actuaciones y notificaciones que correspondan.

El caso de 2022 refuerza la importancia de implementar controles preventivos antes del lanzamiento de nuevos servicios.

La inteligencia artificial facilitó la organización del análisis y la comparación de alternativas. La revisión de las fuentes y de los documentos del expediente permitió corregir imprecisiones y establecer una decisión coherente con los riesgos identificados.

### Notas del expediente relacionadas

- [[01-Caracterizacion-Empresa]]
- [[02-Marco-Regulatorio]]
- [[03-Hallazgos]]
- [[04-Decision-Prioritaria]]
- [[05-Caso-Real]]
- [[Fuentes]]
- [[Uso-de-IA]]
