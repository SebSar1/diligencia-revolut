# Decisión Prioritaria: ¿Qué hacer primero, por qué y cómo comprobarlo?

Este documento responde a la pregunta central de la debida diligencia antes de que Revolut habilite cuentas para residentes en Ecuador, tomando como base el hallazgo crítico **[[03-Hallazgos#H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes|H1]]** y el precedente documentado en **[[05-Caso-Real]]**.

---

## 1. ¿Qué debe hacer primero Revolut?

Antes de permitir que usuarios en Ecuador se registren o envíen sus documentos de identidad, Revolut debe **asegurar los accesos internos de su equipo de atención al cliente (soporte) y adaptar su plan de respuesta ante incidentes a los plazos legales de Ecuador** (Acción A).

En concreto, esto implica ejecutar tres medidas inmediatas sobre el proceso **[[01-Caracterizacion-Empresa#P4 - Atención de derechos de privacidad, soporte y transferencia internacional de datos|P4 (Soporte y atención de privacidad)]]**:
1. **Limitar permisos por rol (principio de mínimo privilegio):** Configurar los paneles internos de soporte para que cada agente vea únicamente los datos indispensables para resolver un caso, ocultando por defecto cédulas, selfis biométricas y números de tarjeta, y exigiendo aprobación temporal auditada cuando realmente necesite ver un dato sensible.
2. **Exigir llaves de seguridad físicas o biométricas resistentes al engaño (FIDO2/WebAuthn):** Reemplazar los códigos por SMS o contraseñas simples por llaves de seguridad que reduzcan la exposición a la suplantación (*phishing*).
3. **Actualizar el Procedimiento Operativo Estándar (SOP) de incidentes:** Incorporar los plazos obligatorios de notificación de Ecuador establecidos en la **LOPDP (art. 43 reformado en 2026)** y la **Ley Orgánica para el Fortalecimiento de la Ciberseguridad (mayo de 2026)**:
   * Aplicar la [[02-Marco-Regulatorio#Rutas de notificación de una vulneración de datos personales|matriz de destinatarios, condiciones e inicio de cada plazo]] de los arts. 43 y 46 de la LOPDP.
   * Evaluar por separado si corresponde el aviso inmediato al ente rector en los supuestos de los arts. 20-G y 20-K, con máximo de 72 horas desde la detección.

---

## 2. ¿Por qué esta decisión es prioritaria? (Comparación de dos acciones)

Para resolver el hallazgo **[[03-Hallazgos#H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes|H1]]**, se compararon dos alternativas posibles antes del lanzamiento en Ecuador:

| Criterio de evaluación | Acción A: Control preventivo de accesos en soporte + plan de notificación local (Elegida) | Acción B: Solo monitoreo de alertas y capacitación básica al personal (Descartada) |
| --- | --- | --- |
| **Enfoque de seguridad** | **Preventivo:** limita la exposición de credenciales y el acceso masivo a datos desde el primer día. | La formación ayuda a reconocer engaños y las alertas ayudan a detectar consultas anómalas. |
| **Protección contra el caso real (2022)** | Reduce el impacto de un incidente similar al de septiembre de 2022 ([[05-Caso-Real]]), con unos 50.150 clientes potencialmente afectados. | Si un agente cae en un engaño, el alcance del acceso sigue dependiendo de sus permisos previos. |
| **Cumplimiento legal en Ecuador** | Contribuye a cumplir la obligación de seguridad desde el diseño (**LOPDP, arts. 37 y 39–42**) y permite ensayar los avisos que correspondan. | Queda por definir quién evalúa el incidente, quién debe recibir el aviso y cuándo empieza cada plazo. |
| **Impacto financiero y reputacional** | Reduce la exposición a multas graves de la LOPDP (**0,7 % al 1 %** del volumen de negocio, arts. 67–73) y protege la confianza en el lanzamiento. | Si los permisos son amplios, se mantiene el riesgo de exposición de datos y de costos de respuesta. |
| **Viabilidad antes del lanzamiento** | Por confirmar con Ingeniería mediante una prueba de roles y llaves en las herramientas actuales. | Comprobar la cobertura de las alertas y la disponibilidad del equipo que las atendería. |

**Justificación de la prioridad sobre H2 y H3:** Un permiso excesivo en soporte podría exponer datos procedentes tanto del registro como de los pagos. Por eso **H1** se atiende primero.

---

## 3. ¿Cómo comprobaríamos que Revolut lo hizo? (Evidencia verificable)

Para dar luz verde al inicio de operaciones en Ecuador, el equipo auditor exigiría revisar cuatro pruebas concretas y verificables:

1. **Configuración de permisos y enmascaramiento en soporte:** Capturas de pantalla y matriz de roles (*RBAC*) del sistema interno que demuestren que un agente común tiene ocultos los datos biométricos y financieros, y que cada consulta queda registrada en una bitácora que no se puede borrar.
2. **Registros de inicio de sesión con llaves físicas/biométricas (FIDO2) y certificación vigente:** Reporte técnico del sistema de identidades (*IAM*) que confirme que el 100 % del personal de soporte usa llaves resistentes al engaño, respaldado por un informe de auditoría **SOC 2 Type II** o certificación **ISO/IEC 27001** vigente.
3. **Manual de respuesta a incidentes (SOP) adaptado a Ecuador:** Documento interno aprobado donde consten explícitamente los plazos de **2, 3 y 5 días término** (y **72 horas** cuando apliquen los arts. 20-G y 20-K), los responsables internos (CISO y Delegado de Protección de Datos) y los canales oficiales de reporte ante la SPDP y el CSIRT.
4. **Acta de simulacro de brecha de seguridad:** Informe de una prueba controlada con datos ficticios que demuestre que el equipo técnico y legal logra detectar un acceso indebido, aislar la cuenta y preparar las notificaciones dentro de los plazos exigidos por la ley ecuatoriana.
