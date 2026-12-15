# Hallazgos de Debida Diligencia — Revolut en Ecuador

## Resumen de trazabilidad de hallazgos

| ID | Hallazgo | Proceso(s) | Marco normativo principal | Prioridad |
| --- | --- | --- | --- | --- |
| [[#H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes\|H1]] | Acceso privilegiado en soporte y brecha de notificación de incidentes | P4 (impacto sobre datos de P1 y P2) | Ciberseguridad (2026), LOPDP (arts. 37, 39–43, 46) y COIP (arts. 14, 178, 229, 234, 234.3) | **Crítica (Atender primero)** → [[04-Decision-Prioritaria]] |
| [[#H2 — Biometría en onboarding (KYC), decisiones automatizadas con IA y gobernanza local LOPDP\|H2]] | Biometría en onboarding (KYC), decisiones automatizadas con IA y gobernanza local LOPDP | P1 y P3 (impacto en P4) | LOPDP (arts. 2–3, 4, 7–10, 12–17, 20, 25–26, 48, 62), RGLOPDP (arts. 3, 29–32, 86) y Resoluciones SPDP 2025/2026 | **Alta** |
| [[#H3 — Flujos internacionales hacia subprocesadores y contratación electrónica B2C no localizada\|H3]] | Flujos internacionales hacia subprocesadores y contratación electrónica B2C no localizada | P2 y P4 (aceptación en P1) | LOPDP (arts. 34, 55–60), Resoluciones SPDP 2025-0006-R y 2026-0004-R, Ley de Comercio Electrónico y Ley de Defensa del Consumidor | **Alta** |

---

## H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes

> [!important] Hallazgo prioritario
> Este hallazgo se selecciona para atención inmediata antes de habilitar registros de residentes en Ecuador. Su priorización y la comparación de dos acciones posibles se desarrollan en [[04-Decision-Prioritaria]], respaldadas por el precedente real analizado en [[05-Caso-Real]].

* **Proceso de la empresa vinculado:**
  * [[01-Caracterizacion-Empresa#P4 - Atención de derechos de privacidad, soporte y transferencia internacional de datos|P4 — Atención de derechos de privacidad, soporte y transferencia internacional de datos]], con acceso directo a la información capturada en [[01-Caracterizacion-Empresa#P1 - Onboarding digital y verificación de identidad (KYC / KYB)|P1 (KYC/KYB)]] y [[01-Caracterizacion-Empresa#P2 - Procesamiento de dinero electrónico, pagos, tarjetas y transferencias transfronterizas|P2 (pagos y tarjetas)]].
  * *Hecho documentado:* Revolut opera un soporte remoto centralizado (`support@revolut.com` y chat en app) con empleados que acceden a sistemas internos de clientes; en septiembre de 2022 sufrió un acceso no autorizado vía ingeniería social según el informe preliminar de la autoridad lituana. La exposición a través de soporte es el escenario que evaluamos ([[05-Caso-Real]]).
  * *Condición pendiente de confirmar:* Clasificación exacta del servicio bajo la normativa de ciberseguridad de 2026 y supervisor sectorial aplicable según el modelo jurídico de entrada elegido ([[02-Marco-Regulatorio#7. Ciberseguridad y normativa ecuatoriana aplicable]]).

* **Obligación normativa aplicable:**
  * **Seguridad y notificación de vulneraciones ([[02-Marco-Regulatorio#7. Ciberseguridad y normativa ecuatoriana aplicable]]):**
    * **LOPDP, arts. 37 y 39–42:** exigir medidas de seguridad técnicas y organizativas acordes con el riesgo y protección desde el diseño.
    * **LOPDP, art. 43 (reformado el 22 de mayo de 2026) y art. 46:** respetar los plazos obligatorios de notificación de vulneraciones de datos personales: encargado al responsable en hasta **2 días término**; responsable a la SPDP, regulador competente y CSIRT en hasta **5 días término** (mediante el canal previsto en la **Resolución SPDP-SPD-2026-0040-R, art. 8**); y responsable a los titulares afectados en hasta **3 días término**.
    * **Ley Orgánica para el Fortalecimiento de la Ciberseguridad (mayo de 2026), arts. 20-A, 20-G, 20-I y 20-K:** gestión de riesgos y coordinación/reporte de incidentes críticos (incluyendo aviso inmediato al ente rector, hasta 72 horas desde la detección en los supuestos comprendidos por la clasificación y esfera de control del prestador digital).
  * **Delitos informáticos y responsabilidad corporativa ([[02-Marco-Regulatorio#1. Código Orgánico Integral Penal y delitos informáticos]]):**
    * **COIP, arts. 14, 178, 229 y 234:** jurisdicción por efectos en Ecuador y tipificación de vulneración a la intimidad, revelación ilegal de bases de datos y acceso no consentido a sistemas informáticos.
    * **COIP, arts. 234.3, 49, 71 y 45.7.d:** responsabilidad penal de personas jurídicas cuando concurren los requisitos legales y relevancia de los programas de cumplimiento como atenuante.
    * **COIP, art. 232 (inciso reformado en mayo de 2026):** cualquier prueba de seguridad o evaluación técnica (*pentesting* / *bug bounty*) requiere consentimiento expreso, finalidad verificable y observancia de los procedimientos aplicables.

* **Riesgo identificado:**
  * Compromiso de credenciales de agentes de soporte mediante ingeniería social o abuso de permisos excesivos, permitiendo la exfiltración de datos identificativos, biométricos y financieros de residentes ecuatorianos almacenados en la infraestructura global.
  * Incumplimiento de los plazos de notificación escalonados de Ecuador (2, 3 y 5 días término en la LOPDP y 72 horas si aplican los arts. 20-G y 20-K), lo que podría dar lugar, si se configura una infracción grave, a sanciones con multas del **0,7 % al 1 % del volumen de negocio** (LOPDP, arts. 67–73), exposición en investigaciones penales bajo el COIP y daño reputacional inmediato en el lanzamiento local.

* **Acción propuesta:**
  * Endurecer el control de acceso a las herramientas internas de soporte aplicando el **principio de mínimo privilegio (RBAC)**, enmascaramiento por defecto de campos sensibles (documentos, biometría, datos parciales de tarjeta) y elevación temporal auditable (*Just-in-Time*).
  * Exigir **autenticación multifactor resistente a phishing (llaves físicas o biométricas FIDO2/WebAuthn)** para todo acceso administrativo y de soporte.
  * Actualizar el **Procedimiento Operativo Estándar (SOP)** de respuesta a incidentes para incorporar los tres cómputos legales de Ecuador (2, 3 y 5 días término / 72 h), los destinatarios obligatorios (SPDP, CSIRT, regulador sectorial y titulares) y el protocolo de preservación de evidencia digital y cadena de custodia.

* **Responsable de ejecución:**
  * **CISO / Equipo de Seguridad de la Información (IAM y SOC)** para el endurecimiento técnico y el monitoreo, en coordinación con el **Área Jurídica / Cumplimiento y el DPO** para el SOP de notificación y la cadena de custodia.

* **Evidencia verificable de cumplimiento (qué revisaríamos):**
  1. **Matriz RBAC y configuración técnica** de las herramientas de soporte que demuestre separación de funciones, enmascaramiento de datos sensibles y registro inmutable de consultas por agente.
  2. **Política y registros de autenticación (logs IAM)** que acrediten uso obligatorio de MFA FIDO2/WebAuthn para el 100 % del personal de soporte, complementados con informe **SOC 2 Type II** o certificación **ISO/IEC 27001** vigente con alcance sobre gestión de identidades y accesos.
  3. **SOP de respuesta a incidentes localizado para Ecuador** con matriz de escalamiento, canales activos (incluido el portal de notificación de la SPDP) y flujos de cadena de custodia.
  4. **Informe de simulacro de vulneración con datos ficticios** donde se verifiquen los tres momentos de inicio de cómputo (2, 3 y 5 días término), la evaluación de riesgo, los acuses de recepción simulados/protocolizados y las medidas de contención.

---

## H2 — Biometría en onboarding (KYC), decisiones automatizadas con IA y gobernanza local LOPDP

* **Proceso de la empresa vinculado:**
  * [[01-Caracterizacion-Empresa#P1 - Onboarding digital y verificación de identidad (KYC / KYB)|P1 — Onboarding digital y verificación de identidad (KYC / KYB)]] (captura de rostro/voz para reconocimiento biométrico) y [[01-Caracterizacion-Empresa#P3 - Monitoreo antifraude, prevención de lavado (AML) y decisiones automatizadas con IA|P3 — Monitoreo antifraude, prevención de lavado (AML) y decisiones automatizadas con IA]] (biometría conductual, perfilamiento y bloqueos automáticos sin intervención humana inicial), con reflejo en [[01-Caracterizacion-Empresa#P4 - Atención de derechos de privacidad, soporte y transferencia internacional de datos|P4]] para el ejercicio de derechos.
  * *Hecho documentado:* El *Customer Privacy Notice* británico declara extracción de datos biométricos faciales, de voz y conductuales, toma de decisiones automatizadas con IA y un plazo de hasta **1 mes** para atender solicitudes de derechos ante `dpo@revolut.com`.
  * *Inferencia del grupo:* Replicar ese flujo y aviso sin adaptación en Ecuador infringiría de manera directa el régimen especial de biometría, IA y plazos de la SPDP.

* **Obligación normativa aplicable ([[02-Marco-Regulatorio#2. Protección de datos personales]]):**
  * **Alcance extraterritorial y representación:** **LOPDP, arts. 2 y 3.3**, y **RGLOPDP, art. 3** (designación de apoderado especial residente con poder suficiente cuando el tratamiento a residentes no es ocasional e involucra categorías especiales a gran escala).
  * **Datos biométricos (categoría especial):** **LOPDP, arts. 4, 7–10 y 25–26**, y **Resolución SPDP-SPD-2026-0039-R (arts. 6–15)**, que exige analizar necesidad y alternativas menos invasivas, ejecutar una **Evaluación de Impacto (EIPD)** previa y, cuando la base sea el consentimiento, obtenerlo de forma explícita ofreciendo una **alternativa equivalente sin biometría** salvo imposibilidad técnica debidamente sustentada.
  * **Gran escala, Delegado (DPO) y Registro Nacional:** **Resolución SPDP-SPD-2026-0005-R, art. 14** (califica directamente como gran escala el tratamiento biométrico dentro de su ámbito), **LOPDP, art. 48** y **Resolución SPDP-SPD-2025-0028-R** (designación y registro del DPO), y **RGLOPDP, art. 86** (10 días término a partir del día siguiente al inicio del tratamiento para reportar al Registro Nacional).
  * **IA, perfilamiento y plazos de derechos:** **LOPDP, art. 12** (deber de información), **arts. 13–16** (15 días para acceso, rectificación, eliminación y oposición), **art. 62** (10 días término para responder, notificar y ejecutar el requerimiento directo), **arts. 17 y 20** (portabilidad y garantías frente a decisiones automatizadas), junto con las Resoluciones **SPDP-SPD-2026-0037-R** (IA), **SPDP-SPD-2026-0051-R** (portabilidad) y **SPDP-SPD-2026-0052-R** (datos crediticios, si ofrece crédito). Si habilita cuentas `16-17` o *Kids & Teens*, aplican además **LOPDP, arts. 21, 24–25** y **RGLOPDP, art. 19**.

* **Riesgo identificado:**
  * Realizar tratamiento a gran escala de datos biométricos y decisiones automatizadas (como bloqueos o cierres de cuenta por IA) sin EIPD previa, sin alternativa no biométrica y sin gobernanza local registrada (DPO y apoderado especial).
  * Responder solicitudes de titulares en el plazo británico de 1 mes en lugar de los **10 días término / 15 días** exigidos en Ecuador, exponiendo a la empresa a sanciones administrativas de la SPDP (**0,1 % a 0,7 %** por infracciones leves y **0,7 % a 1 %** por graves sobre el volumen de negocio, arts. 67–73 LOPDP) y eventuales órdenes de cese del tratamiento biométrico.

* **Acción propuesta:**
  * Ejecutar y documentar la **Evaluación de Impacto en Protección de Datos (EIPD)** previa para los flujos de biometría (`P1`) y perfilamiento/IA (`P3`), siguiendo la guía de la SPDP (Resolución 2025-0003-R).
  * Rediseñar el flujo de *onboarding* para Ecuador incorporando consentimiento explícito separado para biometría y una **vía alternativa equivalente de verificación de identidad sin datos biométricos** (o documentar técnicamente la imposibilidad y la base legal habilitante si opera como sujeto obligado AML).
  * Designar e inscribir al **Delegado de Protección de Datos** y, si aplica el art. 3.3 LOPDP, otorgar poder a un **apoderado especial residente en Ecuador**; además, publicar un Aviso de Privacidad localizado y configurar acuerdos de nivel de servicio (SLA) internos para responder derechos ARCO+ y revisiones humanas de decisiones de IA dentro de los plazos legales ecuatorianos.

* **Responsable de ejecución:**
  * **Delegado de Protección de Datos (DPO) y Dirección Jurídica/Privacidad**, en conjunto con **Ingeniería de Producto (equipos de Onboarding/KYC e IA Antifraude)**.

* **Evidencia verificable de cumplimiento (qué revisaríamos):**
  1. **EIPD firmada y aprobada** para el módulo biométrico y los modelos de IA antifraude, junto con la matriz de finalidades y bases legitimadoras.
  2. **Capturas, especificaciones y prueba funcional con usuario ficticio** del flujo de alta en Ecuador verificando el consentimiento explícito y el funcionamiento de la alternativa no biométrica.
  3. **Nombramiento del DPO, instrumento del apoderado especial** (si opera desde el exterior) y **constancia de inscripción/reporte en el Registro Nacional ante la SPDP** dentro del término del art. 86 del RGLOPDP.
  4. **Aviso de Privacidad localizado para Ecuador** y registro de prueba operativa que acredite la respuesta a una solicitud de derechos y la revisión humana de una decisión automatizada dentro de los 10 días término / 15 días.

---

## H3 — Flujos internacionales hacia subprocesadores y contratación electrónica B2C no localizada

* **Proceso de la empresa vinculado:**
  * [[01-Caracterizacion-Empresa#P2 - Procesamiento de dinero electrónico, pagos, tarjetas y transferencias transfronterizas|P2 — Procesamiento de dinero electrónico, pagos, tarjetas y transferencias transfronterizas]] y [[01-Caracterizacion-Empresa#P4 - Atención de derechos de privacidad, soporte y transferencia internacional de datos|P4 — Atención de derechos de privacidad, soporte y transferencia internacional de datos]], junto con la aceptación electrónica de términos en [[01-Caracterizacion-Empresa#P1 - Onboarding digital y verificación de identidad (KYC / KYB)|P1]].
  * *Hecho documentado:* Revolut comparte datos con filiales del grupo y terceros externos globales (nube, proveedores e-KYC, Visa/Mastercard, bancos corresponsales, agencias crediticias y Google Maps) y utiliza *Personal Terms* redactados en inglés bajo jurisdicción del Reino Unido.
  * *Condición pendiente de confirmar:* País exacto de alojamiento de los servidores para clientes ecuatorianos y entidad societaria que contrataría formalmente en Ecuador ([[01-Caracterizacion-Empresa#5. Distinción entre Hechos Documentados, Inferencias e Información Pendiente de Confirmar]]).

* **Obligación normativa aplicable:**
  * **Encargos y transferencias internacionales ([[02-Marco-Regulatorio#2. Protección de datos personales]] y [[02-Marco-Regulatorio#6. Contratos de software - proveedor y contratante]]):**
    * **LOPDP, art. 34 y RGLOPDP, art. 41; Resolución SPDP-SPD-2025-0006-R:** formalización de contratos de encargo con instrucciones documentadas, medidas de seguridad, notificación de incidentes, subencargos y devolución o eliminación de datos.
    * **Resolución SPDP-SPD-2026-0004-R (art. 23) y LOPDP, arts. 55–60:** distinguir cuándo un proveedor extranjero actúa como encargado bajo instrucciones (regido por el encargo) frente a cuándo otro destinatario utiliza los datos con fines propios (transferencia internacional sujeta a mecanismos de los arts. 55–60 y registro previo del art. 59 cuando proceda).
  * **Contratación electrónica y protección al consumidor ([[02-Marco-Regulatorio#3. Comercio electrónico, firmas electrónicas y mensajes de datos]] y [[02-Marco-Regulatorio#6. Contratos de software - proveedor y contratante]]):**
    * **Ley de Comercio Electrónico, arts. 2–3, 8, 45–46, 48–50 y 52:** validez y conservación íntegra de mensajes de datos; acceso directo y aceptación expresa cuando los términos se incorporan por remisión; diferenciación entre abrir un mensaje y aceptar el contrato; deber de información previa y entrega recuperable.
    * **Ley Orgánica de Defensa del Consumidor, arts. 4.4, 41–43 y 70; Código Civil, arts. 1454, 1461, 1561–1562; Ley Fintech, arts. 3–6:** contratos de adhesión claros, legibles, en **castellano**, entrega de copia fidedigna en **3 días término**, prohibición de cláusulas abusivas (renuncia de derechos o modificaciones unilaterales de precios/condiciones) y multa general supletoria de USD 100 a 1.000 por infracciones de consumo sin sanción específica.

* **Riesgo identificado:**
  * Ejecutar transferencias transfronterizas de datos financieros y personales hacia proveedores de nube, e-KYC o filiales sin delimitar roles contractuales ni contar con cláusulas y registros válidos ante la SPDP, derivando en sanciones administrativas de la LOPDP (hasta 1 % del volumen de negocio).
  * Operar la app con los *Personal Terms* británicos sin localización al castellano ni trazabilidad probatoria de aceptación expresa, exponiendo a la empresa a la **nulidad de cláusulas abusivas** (art. 43 LODC), sanciones administrativas de consumo y pérdida de fuerza probatoria de los contratos electrónicos en disputas de pagos o reclamos de usuarios.

* **Acción propuesta:**
  * Elaborar el **mapa de flujos internacionales y roles** (responsable, encargado, subencargado y tercero con fines propios) por cada proveedor crítico (nube, e-KYC, redes de tarjetas y filiales), incorporar adendas alineadas con la **Resolución SPDP-SPD-2025-0006-R** y gestionar los mecanismos o registros de transferencia internacional ante la SPDP cuando corresponda (**Resolución SPDP-SPD-2026-0004-R**).
  * Redactar **Términos y Condiciones locales en castellano** depurados de cláusulas prohibidas (arts. 41–43 LODC) y desplegar en el flujo de alta (`P1`) un mecanismo de aceptación expresa (separado de la mera visualización) con almacenamiento inmutable de versión contractual y entrega descargable inmediata al usuario.

* **Responsable de ejecución:**
  * **Dirección Jurídica / Contratos y Gestión de Proveedores (Vendor Management)** junto con el **DPO** para los flujos internacionales y adendas, e **Ingeniería de Producto** para la instrumentación técnica de la aceptación y conservación en la app.

* **Evidencia verificable de cumplimiento (qué revisaríamos):**
  1. **Diagrama e inventario de flujos internacionales** por entidad, país destino y finalidad, acompañado de los **contratos o adendas firmadas** con encargados, lista actualizada de subencargados, SLAs de continuidad/salida y **constancias de registro ante la SPDP** cuando sean exigibles.
  2. **Texto final de Términos y Condiciones en castellano** con matriz de verificación de cumplimiento frente a los arts. 41–43 de la Ley Orgánica de Defensa del Consumidor.
  3. **Prueba funcional con cuenta ficticia** en la app que demuestre que abrir los términos deja la aceptación pendiente, y **registro de auditoría (log inmutable)** con fecha, hora, identificador de usuario, versión aceptada y comprobación de recuperación de la copia exacta después de publicar una versión nueva.
