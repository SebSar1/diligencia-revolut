![Revolut en Ecuador · Debida diligencia de software · Escuela Politécnica Nacional · Grupo 5](adjuntos/portada-academica.svg)

**Profesionalismo en Informática** · 15 de diciembre de 2026

| Equipo · Grupo 5 | Aporte al expediente |
| :--- | :--- |
| Sebastián Alexander Sarasti Larrea | [Empresa y procesos](01-Caracterizacion-Empresa.md) · Temas 1, 2 y 7 |
| Saúl Gonzalo Tualombo Benavides | [Marco regulatorio](02-Marco-Regulatorio.md) · Temas 3 a 6 y [fuentes](Fuentes.md) |
| Doménica Judith Cárdenas Fonseca | [Hallazgos y pruebas de cumplimiento](03-Hallazgos.md) |
| Salma Yossie Morales Ojeda | [Decisión prioritaria](04-Decision-Prioritaria.md) y [caso real](05-Caso-Real.md) |
| Javier Esteban Quilumba Lema | [Canvas](Mapa-de-debida-diligencia.canvas), integración y entrega |
| Priscila Salomé Pazmiño Santacruz | [Evidencias de IA](Uso-de-IA.md), difusión y defensa |

[**Abrir el mapa en Obsidian**](Mapa-de-debida-diligencia.canvas) · [Revisar la decisión](04-Decision-Prioritaria.md) · [Consultar las fuentes](Fuentes.md)

## ¿Qué estamos evaluando?

El grupo estudia qué tendría que resolver Revolut para ofrecer **cuentas personales y pagos a residentes en Ecuador**. La [documentación revisada](01-Caracterizacion-Empresa.md) describe envíos de dinero desde España a Ecuador. Abrir una cuenta con residencia en Ecuador es el escenario que proponemos evaluar. Quedan por confirmar la entidad contratante, el producto, los proveedores y la autorización aplicable.

## ¿Qué debería hacer primero Revolut?

> **H1 · Primer control operativo.** Antes de habilitar el registro, proponemos limitar los permisos de soporte y ensayar la respuesta a incidentes. Un agente que confirma un pago necesita consultar su estado. Si también puede ver la cédula completa, una sola cuenta comprometida podría exponer datos de identidad y de pagos.

**Por qué tiene prioridad.** Las alertas y la capacitación ayudan a detectar consultas anómalas y reconocer engaños. Reducir los permisos también limita qué datos quedarían expuestos si el engaño tiene éxito. [Comparación de las dos acciones](04-Decision-Prioritaria.md)

**Cómo comprobarlo.** Con un perfil ordinario y datos ficticios, el agente debe poder confirmar el pago con la cédula oculta. Comprobaríamos que la bitácora identifica al agente, la consulta y su hora. En el simulacro compararíamos los destinatarios y plazos aplicables con las horas de detección y los acuses simulados. Si el agente ve la cédula sin justificación o falta el registro de su consulta, pediríamos corregir el control y repetir la prueba.

## Hallazgos y evidencias

![7 temas regulatorios · 3 hallazgos · 2 verificaciones de IA](adjuntos/alcance.svg)

En el [incidente de 2022](05-Caso-Real.md), la autoridad lituana señaló preliminarmente el uso de ingeniería social. El grupo eligió soporte como escenario para evaluar el alcance de los permisos. Revolut tendría que confirmar qué datos puede consultar cada perfil.

| Hallazgo y prioridad | Pregunta de verificación | Evidencia solicitada |
| :--- | :--- | :--- |
| **H1 · Soporte** (crítica) | ¿Puede el agente resolver la consulta con los datos mínimos? | Matriz de permisos, bitácora y acta del simulacro. |
| **H2 · Biometría e IA** (alta) | ¿Cómo se revisa un rechazo automático del registro? | Evaluación de impacto y registro de una revisión humana. |
| **H3 · Contratos y transferencias** (alta) | ¿Quién recibe los datos y qué términos aceptó el cliente? | Inventario de destinos, contratos y copia de la versión aceptada. |

## Los siete temas regulatorios

La [matriz de aplicabilidad](02-Marco-Regulatorio.md) explica qué aplica al escenario planteado, qué depende de información pendiente y qué queda fuera del alcance. Estas preguntas permiten localizar el análisis de cada tema.

| Tema | Pregunta aplicada a Revolut |
| :--- | :--- |
| 1. Código Orgánico Integral Penal y delitos informáticos | ¿Qué conducta se investiga y qué relación tiene el hecho con Ecuador? |
| 2. Protección de datos personales | ¿Quién decide para qué se usa la biometría y qué justifica su tratamiento? |
| 3. Comercio electrónico, firmas electrónicas y mensajes de datos | ¿Cómo probar qué términos vio y aceptó el cliente en la aplicación? |
| 4. Transparencia y acceso a la información pública | ¿Qué cambiaría si una entidad pública delegara un servicio a Revolut? |
| 5. Propiedad intelectual | ¿Quién tiene los derechos sobre el código y qué licencias permiten usarlo? |
| 6. Contratos de software | ¿Qué ofrece Revolut al cliente y qué exige a sus proveedores tecnológicos? |
| 7. Ciberseguridad | ¿Qué incidente exige un aviso, quién lo recibe y cuándo empieza a correr el plazo? |

## Documentos consultados

- **Operación de Revolut.** Los términos personales, los avisos de privacidad y la lista de países admitidos ayudan a distinguir prácticas documentadas de supuestos sobre Ecuador.
- **Contexto ecuatoriano.** Los boletines del Banco Central del Ecuador sobre remesas y pagos explican por qué el grupo eligió este mercado.
- **Obligaciones.** El Registro Oficial, las resoluciones de la Superintendencia de Protección de Datos Personales y la normativa sectorial sustentan el análisis de aplicabilidad.
- **Caso comparable.** El comunicado de la autoridad lituana permite contrastar los hechos del incidente de 2022 con el escenario de soporte que plantea el grupo.

El [índice de fuentes](Fuentes.md) reúne las referencias, los enlaces oficiales y las copias locales. Para consultar una disposición, revisa también el control de vigencia y las reformas indicadas en esa nota.

## Cómo recorrer el expediente

1. Descomprime el ZIP y abre en Obsidian la carpeta que contiene este README. En GitHub puedes leer las notas desde la tabla del equipo.
2. Abre el [Canvas](Mapa-de-debida-diligencia.canvas) y sigue una fila de izquierda a derecha. Pulsa **Mayús + 2** para ampliar la tarjeta seleccionada y **Mayús + 1** para volver al mapa completo.
3. En la fila azul, abre **Consultar la ley** para revisar la protección desde el diseño. Sigue **Plazos y destinatarios** para contrastar los avisos con la reforma de 2026. En [H1](03-Hallazgos.md) encontrarás los responsables y las pruebas propuestas.

**Evidencias de IA** · [Índice y método](Uso-de-IA.md) · [Contraste normativo](evidencias-ia/interaccion-1.md) · [Comparación de acciones](evidencias-ia/interaccion-2.md)

## Difusión en redes sociales

Como parte del taller de Debida Diligencia en la Industria del Software, se publicó en LinkedIn una infografía sobre el hallazgo prioritario H1, diferenciando los hechos documentados, los riesgos hipotéticos y las recomendaciones del grupo.

- **Red social:** LinkedIn.
- **Hallazgo:** H1 - Acceso privilegiado y respuesta ante incidentes.
- **Fecha de publicación:** 15 de diciembre de 2026.
- **Publicación:** [Revolut en Ecuador: la importancia de prevenir antes de operar](https://lnkd.in/p/eycXzCmy).

**Notas relacionadas:** [Hallazgos](03-Hallazgos.md) · [Decisión prioritaria](04-Decision-Prioritaria.md) · [Caso real](05-Caso-Real.md) · [Fuentes](Fuentes.md).
