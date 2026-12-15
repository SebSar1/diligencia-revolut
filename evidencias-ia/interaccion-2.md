# Evidencia Técnica de IA #2: Análisis del Caso Real Comparable (Revolut 2022) y Priorización de Acciones para el Hallazgo Crítico #1

## 1. Objetivo

Documentar el incidente real de ciberseguridad sufrido por **Revolut** en septiembre de 2022 (similitudes operativas, límites jurisdiccionales frente a Ecuador 2026 y lecciones aplicables) y comparar dos alternativas concretas de remediación para el **Hallazgo Crítico #1** (acceso privilegiado en soporte y plazos de notificación de incidentes), definiendo qué acción ejecutar primero, su sustento normativo y las evidencias verificables de cumplimiento con lenguaje claro y defendible en exposición oral.

## 2. Herramienta, modelo y fecha

* **Herramienta / Interfaz:** Google Gemini (interfaz web).

* **Modelo mostrado en la interfaz:** Hydrogen (configuración: nivel **Alto**).

* **Fecha de consulta:** 14 de diciembre de 2026.

## 3. Configuración y contexto

* **Funciones habilitadas:** Chat multimodal con lectura y análisis de archivos PDF y Markdown adjuntos, y búsqueda web para localización de enlaces oficiales verificados.

* **Instrucciones personalizadas configuradas:** Ninguna instrucción personalizada externa fuera de los prompts literales de la sesión.

* **Documentos proporcionados en el contexto (4 archivos del expediente):**

  1. `Propuesta de Debida Diligencia Regulatoria - Revolut (Ecuador).pdf` (propuesta base del caso de estudio y marco normativo).

  2. `Planificación de Taller - Debida Diligencia Revolut.pdf` (distribución de roles, estructura de bóveda y cronograma).

  3. `03-Hallazgos.md` (hallazgos H1, H2 y H3 redactados por la Persona 3).

  4. `interaccion-1.md` (plantilla de referencia de evidencia técnica de IA del grupo).

## 4. Prompts ejecutados (literales y en orden)

1. **Prompt 1 (identificación de dependencias y alcance del rol de Persona 4 con los documentos base):**

   > *"Necesito que me ayudes con lo que tiene que realizar la persona numero 4, primero necesito que me ayudes con que es lo que necesitaria de documentos de las otras personas para poder realizar la parte de la persona numero 4 o si solamente es una tarea independiente, adem[as necesito que me ayudes con los pasos que debo de realizar para subir al repo y para utilizar el obsidian."*

2. **Prompt 2 (análisis y redacción de `05-Caso-Real.md` con términos comprensibles):**

   > *"bien entonces comencemos solamente con el 05-Caso-Real.md, dame paso a paso, desde abrir el obsidean, clonar repo si necesito, y toda la información que debo de poner en el documento sobre el caso. además el .md debe de tener palabras comprensibles y coherentes, (Una de las reglas que por ejemplo nos dijo el profe es que no debemos de poner términos que no sepamos)"*

3. **Prompt 3 (generación de prompt estructurado y reproducible sobre el caso real):**

   > *"Necesito que me ayudes generando un promt el cual genere lo mismo que me acabas de generar porfis."*

4. **Prompt 4 (redacción de `04-Decision-Prioritaria.md` a partir de `03-Hallazgos.md`, comparativa de acciones y enlaces oficiales):**

   > *"Bien ahora con la siguiente informaci[on que es el de 03 hallazgo, lo perteneciente a la persona 3, necesito que realices el documento de 04 desicion prioritaria, adem[as de realzar la comparativa de acciones que se coordina con la persona 6, necesito que me de los enlaces oficiales de las fuentes utilizadas para el caso real de Revolut."*

## 5. Respuesta obtenida

* **Fragmento relevante — Respuesta al Prompt 2 (análisis del caso real de Revolut y límites frente a Ecuador):**

  > *"En septiembre de 2022, Revolut sufrió un ataque informático en el que una persona externa logró engañar a empleados del área de atención al cliente (técnica conocida como ingeniería social) para obtener sus credenciales de acceso a las herramientas internas de soporte. Con esos accesos, el atacante ingresó sin autorización a la base de datos de clientes durante un tiempo limitado y expuso información personal de más de 50.000 usuarios a nivel mundial [...] El ataque de 2022 se juzgó bajo las leyes de Europa y Reino Unido (GDPR) [...] En cambio, si Revolut opera en Ecuador, debe cumplir con la Ley Orgánica de Protección de Datos Personales (LOPDP) —que exige notificar brechas en un máximo de 5 días a la Superintendencia de Protección de Datos Personales (SPDP)— y con la Ley Orgánica para el Fortalecimiento de la Ciberseguridad (mayo de 2026), que obliga a reportar incidentes críticos en 72 horas al MINTEL y al CSIRT."* *(Se omitieron las instrucciones operativas de Obsidian/Git y el glosario de términos).*

* **Fragmento relevante — Respuesta al Prompt 4 (priorización sobre H1, tabla comparativa de acciones y evidencias verificables):**

  > *"Antes de permitir que usuarios en Ecuador se registren o envíen sus documentos de identidad, Revolut debe asegurar los accesos internos de su equipo de atención al cliente (soporte) y adaptar su plan de respuesta ante incidentes a los plazos legales de Ecuador (Acción A). [...] Acción A: Control preventivo de accesos en soporte + plan de notificación local (Elegida) vs. Acción B: Solo monitoreo de alertas y capacitación básica al personal (Descartada) [...] Aunque la biometría (H2) y los contratos internacionales (H3) también son obligatorios, de nada sirve ajustar formularios legales si la puerta interna por donde se filtran las bases de datos sigue abierta. Por eso H1 se atiende primero."* *(Se omitió la tabla completa y el detalle de las cuatro evidencias ya integradas en `04-Decision-Prioritaria.md`).*

## 6. Verificación

Cada propuesta de análisis y priorización generada por el modelo se contrastó contra los documentos del equipo (`03-Hallazgos.md` y la propuesta base del caso) y contra los portales oficiales de Revolut y la autoridad supervisora europea:

| Afirmación o propuesta revisada | Fuente oficial y disposición contrastada | Resultado de la verificación |
| :--- | :--- | :--- |
| Hechos técnicos del incidente de Revolut de septiembre de 2022 (ingeniería social en soporte y exposición de más de 50.000 clientes sin comprometer contraseñas ni PIN). | **Autoridad de Protección de Datos de Lituania (VDAI)**, comunicado oficial de investigación del 20-IX-2022; **Revolut Help Centre** (*Security and data privacy*). | **Verificado:** Se confirmó el vector de ataque en herramientas de soporte, el volumen de afectados y las categorías de datos expuestos. |
| Plazos escalonados de notificación de vulneraciones de datos personales e incidentes críticos en Ecuador. | **03-Hallazgos.md (H1)**; **LOPDP**, arts. 43 (reformado el 22-V-2026) y 46; **Resolución SPDP-SPD-2026-0040-R**, art. 8; **Ley Orgánica para el Fortalecimiento de la Ciberseguridad (2026)**, arts. 20-A, 20-I y 20-K. | **Verificado y alineado:** Se precisaron los tres cómputos legales en `04-Decision-Prioritaria.md`: **2 días término** (encargado a responsable), **3 días término** (a titulares), **5 días término** (a SPDP, regulador y CSIRT) y ventana de **72 horas** ante MINTEL/CSIRT en incidentes críticos. |
| Sanciones administrativas por incumplimiento de seguridad y responsabilidad penal corporativa. | **03-Hallazgos.md (H1)**; **LOPDP**, arts. 67–73; **COIP**, arts. 45 num. 7 lit. d, 229 y 234.3. | **Verificado:** Confirmado el rango de multa grave del **0,7 % al 1 %** del volumen de negocio en la LOPDP y la relevancia del programa de cumplimiento como atenuante en el COIP. |
| Claridad terminológica de los entregables para defensa oral sin tecnicismos no comprendidos. | Regla metodológica del taller y revisión directa de `04-Decision-Prioritaria.md` y `05-Caso-Real.md`. | **Ajustado:** Se redactaron ambos archivos en lenguaje directo y se incorporaron explicaciones claras entre paréntesis para cada término técnico (ingeniería social, mínimo privilegio, llaves FIDO2/WebAuthn y días término). |

## 7. Decisión del grupo

* **Qué se descartó:** Se descartó la **Acción B** (basada únicamente en monitoreo reactivo de alertas y capacitación básica del personal), por resultar insuficiente para frenar ataques de ingeniería social en soporte y por no garantizar el cumplimiento de los plazos legales de notificación en Ecuador; asimismo, se evitaron tecnicismos innecesarios sin explicación.

* **Qué se aceptó y corrigió:** Se adoptó la **Acción A** como medida prioritaria previa al lanzamiento en Ecuador (restricción de permisos por rol con enmascaramiento de datos sensibles, autenticación resistente al engaño FIDO2/WebAuthn y actualización del SOP de incidentes con los plazos de 2, 3 y 5 días término / 72 horas), respaldada por cuatro evidencias verificables de auditoría y los enlaces oficiales del caso real de 2022.

* **Notas del expediente donde se refleja la decisión:**

  * [[04-Decision-Prioritaria]]

  * [[05-Caso-Real]]

  * [[Fuentes]]



## Contraste adicional al integrar el expediente · 15 de diciembre de 2026

El registro anterior conserva las respuestas aportadas por el equipo. Para la decisión final se aplican dos precisiones.

- El [comunicado de Lituania](https://vdai.lrv.lt/en/news/the-state-data-protection-inspectorate-has-initiated-an-investigation-regarding-personal-data-breach-in-revolut/) describe ingeniería social según datos preliminares y clientes potencialmente afectados. No identifica al trabajador como agente de soporte ni precisa el estado de las contraseñas y PIN. En [[05-Caso-Real]] tratamos soporte como escenario de análisis.
- **Cuándo se activa el aviso de ciberseguridad.** Para el sector privado, comprobar primero si la entidad presta servicios esenciales u opera infraestructura crítica y si el incidente cumple los criterios del art. 20-G. En ese supuesto, el aviso al ente rector es inmediato, con un máximo de 72 horas desde la detección. El art. 20-K, literal c, remite al 20-G. La notificación de vulneraciones de datos personales sigue su propio análisis. [Art. 20-G](https://esacc.corteconstitucional.gob.ec/storage/api/v1/10_DWL_FL/eyJjYXJwZXRhIjoicm8iLCJ1dWlkIjoiYTU2YzBiOTQtNzU3ZC00YzQ3LTk2NTItMTJiNjFkZGZiMDQzLnBkZiJ9#page=40) · [Art. 20-K](https://esacc.corteconstitucional.gob.ec/storage/api/v1/10_DWL_FL/eyJjYXJwZXRhIjoicm8iLCJ1dWlkIjoiYTU2YzBiOTQtNzU3ZC00YzQ3LTk2NTItMTJiNjFkZGZiMDQzLnBkZiJ9#page=43) Véase [[04-Decision-Prioritaria]].
