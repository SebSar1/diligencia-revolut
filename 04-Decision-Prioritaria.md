# Decisión Prioritaria: ¿Qué hacer primero, por qué y cómo comprobarlo?

Este documento responde a la pregunta central de la debida diligencia antes de que Revolut habilite cuentas para residentes en Ecuador, tomando como base el hallazgo crítico **[[03-Hallazgos#H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes|H1]]** y el precedente documentado en **[[05-Caso-Real]]**.

---

## 1. ¿Qué debe hacer primero Revolut?

Antes de permitir que usuarios en Ecuador se registren o envíen sus documentos de identidad, Revolut debe **asegurar los accesos internos de su equipo de atención al cliente (soporte) y adaptar su plan de respuesta ante incidentes a los plazos legales de Ecuador** (Acción A).

En concreto, esto implica ejecutar tres medidas inmediatas sobre el proceso **[[01-Caracterizacion-Empresa#P4 - Atención de derechos de privacidad, soporte y transferencia internacional de datos|P4 (Soporte y atención de privacidad)]]**:
1. **Limitar permisos por rol (principio de mínimo privilegio):** Configurar los paneles internos de soporte para que cada agente vea únicamente los datos indispensables para resolver un caso, ocultando por defecto cédulas, selfis biométricas y números de tarjeta, y exigiendo aprobación temporal auditada cuando realmente necesite ver un dato sensible.
2. **Exigir llaves de seguridad físicas o biométricas resistentes al engaño (FIDO2/WebAuthn):** Reemplazar los códigos por SMS o contraseñas simples por llaves de seguridad que no puedan ser robadas mediante correos o llamadas falsas (*phishing*).
3. **Actualizar el Procedimiento Operativo Estándar (SOP) de incidentes:** Incorporar los plazos obligatorios de notificación de Ecuador establecidos en la **LOPDP (art. 43 reformado en 2026)** y la **Ley Orgánica para el Fortalecimiento de la Ciberseguridad (mayo de 2026)**:
   * Del encargado al responsable: máximo **2 días término**.
   * A los usuarios afectados: máximo **3 días término**.
   * A la Superintendencia de Protección de Datos Personales (SPDP), regulador y CSIRT: máximo **5 días término** (y hasta **72 horas** ante MINTEL/CSIRT en incidentes críticos de ciberseguridad).

---

## 2. ¿Por qué esta decisión es prioritaria? (Comparación de dos acciones)

Para resolver el hallazgo **[[03-Hallazgos#H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes|H1]]**, se compararon dos alternativas posibles antes del lanzamiento en Ecuador:

| Criterio de evaluación | Acción A: Control preventivo de accesos en soporte + plan de notificación local (Elegida) | Acción B: Solo monitoreo de alertas y capacitación básica al personal (Descartada) |
| --- | --- | --- |
| **Enfoque de seguridad** | **Preventivo:** bloquea técnicamente el robo de credenciales y el acceso masivo a datos desde el primer día. | **Reactivo:** detecta el problema después de que el atacante ya entró a la base de datos. |
| **Protección contra el caso real (2022)** | Evita que se repita el incidente de septiembre de 2022 ([[05-Caso-Real]]), donde un engaño a soporte expuso datos de más de 50.000 clientes. | Deja abierta la misma puerta de entrada: si un agente cae en un engaño, sus permisos siguen permitiendo ver miles de registros. |
| **Cumplimiento legal en Ecuador** | Cumple con la obligación de seguridad desde el diseño (**LOPDP, arts. 37 y 39–42**) y garantiza avisar a tiempo a la SPDP (5 días término) y al CSIRT (72 horas). | No resuelve el incumplimiento de plazos legales en Ecuador ni sirve como atenuante sólido de cumplimiento ante el **COIP (art. 45.7.d)**. |
| **Impacto financiero y reputacional** | Evita multas graves de la LOPDP (**0,7 % al 1 %** del volumen de negocio, arts. 67–73) y protege la confianza en el lanzamiento. | Expone a la empresa a sanciones millonarias y bloqueo operativo apenas inicie actividades en el país. |
| **Viabilidad antes del lanzamiento** | Alta: Revolut ya cuenta con infraestructura en la nube (AWS/Google Cloud) que permite activar reglas de roles y llaves físicas sin rediseñar toda la app. | Alta, pero insuficiente por sí sola para cumplir los requisitos mínimos de entrada al mercado ecuatoriano. |

**Justificación de la prioridad sobre H2 y H3:** Aunque la biometría (**H2**) y los contratos internacionales (**H3**) también son obligatorios, de nada sirve ajustar formularios legales si la puerta interna por donde se filtran las bases de datos sigue abierta. Por eso **H1** se atiende primero.

---

## 3. ¿Cómo comprobaríamos que Revolut lo hizo? (Evidencia verificable)

Para dar luz verde al inicio de operaciones en Ecuador, el equipo auditor exigiría revisar cuatro pruebas concretas y verificables:

1. **Configuración de permisos y enmascaramiento en soporte:** Capturas de pantalla y matriz de roles (*RBAC*) del sistema interno que demuestren que un agente común tiene ocultos los datos biométricos y financieros, y que cada consulta queda registrada en una bitácora que no se puede borrar.
2. **Registros de inicio de sesión con llaves físicas/biométricas (FIDO2) y certificación vigente:** Reporte técnico del sistema de identidades (*IAM*) que confirme que el 100 % del personal de soporte usa llaves resistentes al engaño, respaldado por un informe de auditoría **SOC 2 Type II** o certificación **ISO/IEC 27001** vigente.
3. **Manual de respuesta a incidentes (SOP) adaptado a Ecuador:** Documento interno aprobado donde consten explícitamente los plazos de **2, 3 y 5 días término** (y **72 horas** para incidentes críticos), los responsables internos (CISO y Delegado de Protección de Datos) y los canales oficiales de reporte ante la SPDP y el CSIRT.
4. **Acta de simulacro de brecha de seguridad:** Informe de una prueba controlada con datos ficticios que demuestre que el equipo técnico y legal logra detectar un acceso indebido, aislar la cuenta y preparar las notificaciones dentro de los plazos exigidos por la ley ecuatoriana.
