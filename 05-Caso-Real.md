# Caso Real Comparable: Filtración de datos en Revolut (septiembre de 2022)

## 1. Resumen del incidente
En septiembre de 2022, Revolut sufrió un ataque informático en el que una persona externa logró engañar a empleados del área de atención al cliente (técnica conocida como **ingeniería social**) para obtener sus credenciales de acceso a las herramientas internas de soporte[cite: 1, 3].

Con esos accesos, el atacante ingresó sin autorización a la base de datos de clientes durante un tiempo limitado y expuso información personal de **más de 50.000 usuarios** a nivel mundial[cite: 1, 3]. Entre los datos comprometidos estuvieron:
* Nombres completos y direcciones físicas[cite: 3].
* Correos electrónicos y números de teléfono[cite: 3].
* Datos parciales de tarjetas de pago (aunque no se robaron contraseñas ni códigos PIN)[cite: 3].

Tras detectar el acceso irregular, Revolut aisló las cuentas comprometidas y notificó a los usuarios afectados y a las autoridades europeas de protección de datos.

---

## 2. ¿Por qué este caso es comparable con la posible operación en Ecuador?
Este incidente sirve como referencia directa para nuestro análisis en [[03-Hallazgos]] y [[04-Decision-Prioritaria]] por tres razones técnicas y operativas:

1. **Misma arquitectura de soporte y bases de datos:** Si Revolut habilita cuentas para residentes en Ecuador, los usuarios ecuatorianos serán atendidos mediante la misma plataforma centralizada de soporte y sus datos se almacenarán en la misma infraestructura global (nube en AWS y Google Cloud) donde ocurrió el incidente[cite: 1, 3].
2. **Mismo punto débil (factor humano en soporte):** El ataque no ocurrió por una falla en el cifrado de la aplicación móvil, sino porque un agente de soporte tenía permisos amplios para consultar datos sensibles y cayó en un engaño para entregar su clave[cite: 3]. En Ecuador, los datos de identidad (cédula, selfi biométrica e historial financiero) estarían expuestos exactamente al mismo riesgo operativo si no se restringen esos accesos[cite: 1, 3].
3. **Obligación de notificación temprana:** En 2022 Revolut tuvo que reportar la brecha de seguridad en un plazo estricto. En Ecuador, un incidente idéntico activaría de inmediato las obligaciones de reporte ante las autoridades locales.

---

## 3. Límites de la comparación (Diferencias entre Europa 2022 y Ecuador 2026)
Aunque el problema técnico es el mismo, el caso de 2022 no puede aplicarse de forma idéntica a Ecuador por dos diferencias principales:

* **Marco legal distinto:** El ataque de 2022 se juzgó bajo las leyes de Europa y Reino Unido (GDPR), donde la autoridad supervisora ya estaba consolidada. En cambio, si Revolut opera en Ecuador, debe cumplir con la **Ley Orgánica de Protección de Datos Personales (LOPDP)** —que exige notificar brechas en un máximo de **5 días** a la Superintendencia de Protección de Datos Personales (SPDP)— y con la **Ley Orgánica para el Fortalecimiento de la Ciberseguridad (mayo de 2026)**, que obliga a reportar incidentes críticos en **72 horas** al MINTEL y al CSIRT[cite: 2, 3].
* **Tipo de datos requeridos en Ecuador:** Para cumplir con controles locales contra lavado de activos en Ecuador, el registro de nuevos usuarios exige validar documentos nacionales y datos biométricos faciales, lo que hace que una filtración hoy tenga un impacto mayor que en 2022[cite: 1, 2].

---

## 4. ¿Qué decisión de nuestro expediente refuerza este caso?
La evidencia de este ataque demuestra que **el mayor riesgo inicial de Revolut no está en su aplicación móvil, sino en los permisos internos de su personal de soporte**[cite: 3].

Por lo tanto, este caso respalda directamente la prioridad definida en [[04-Decision-Prioritaria]]: antes de abrir el registro de cuentas en Ecuador, Revolut debe **restringir los accesos de soporte al mínimo necesario** (que cada agente vea solo los datos estrictamente indispensables para resolver un caso) y exigir **llaves de seguridad físicas o biométricas resistentes al engaño** para iniciar sesión en sus sistemas internos[cite: 3].

---

## 5. Fuentes consultadas
* Comunicados oficiales y centro de privacidad de Revolut: `https://www.revolut.com/legal/`[cite: 1]
* Reportes públicos de notificación de brecha de seguridad de Revolut ante reguladores europeos (septiembre de 2022).  