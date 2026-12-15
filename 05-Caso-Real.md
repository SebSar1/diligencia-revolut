# Revolut en 2022 · ¿qué aprendemos para Ecuador?

## 1. Resumen del incidente

El 20 de septiembre de 2022, la autoridad lituana de protección de datos comunicó la apertura de una investigación tras recibir el aviso de dos entidades de Revolut. Según los datos preliminares, alguien accedió a la base de datos mediante ingeniería social, es decir, manipulando a personas para obtener acceso. El equipo de seguridad interrumpió ese acceso.

Los datos de unos **50.150 clientes** en todo el mundo pudieron verse afectados. La autoridad menciona nombres, direcciones, correos, teléfonos, datos de cuentas y parte de la información de tarjetas. Según la empresa, los números de tarjeta estaban enmascarados. [Comunicado oficial, apartado «Brief information about the PDB»](https://vdai.lrv.lt/en/news/the-state-data-protection-inspectorate-has-initiated-an-investigation-regarding-personal-data-breach-in-revolut/).

## 2. ¿Por qué es comparable?

La misma empresa tendría que gestionar consultas de clientes si ofreciera cuentas en Ecuador. Un agente que responde por un pago puede necesitar consultar su estado. Si también pudiera ver la imagen del documento de identidad sin justificarlo, una cuenta comprometida expondría información ajena a la consulta. Ese escenario fundamenta [[03-Hallazgos#H1 — Acceso privilegiado en soporte y brecha de notificación de incidentes|H1]].

## 3. Límites de la comparación

El comunicado describe una investigación bajo el régimen europeo. Quedan por confirmar el área de la persona engañada, sus permisos y la infraestructura que usaría Revolut en Ecuador. El ejemplo de soporte es una hipótesis del grupo. Para Ecuador analizamos los arts. 37, 39, 43 y 46 de la LOPDP y las condiciones de reporte en [[02-Marco-Regulatorio#7. Ciberseguridad y normativa ecuatoriana aplicable|el tema 7]].

## 4. ¿Qué decisión refuerza el caso?

En [[04-Decision-Prioritaria|la acción A]] reducimos la información disponible por defecto y ensayamos la respuesta. La capacitación ayuda a reconocer engaños, pero deja intacto el alcance de los permisos. Para comprobar la diferencia, pediríamos a un agente de prueba que atienda un pago y verificaríamos qué campos ve y qué queda registrado.

## 5. Fuentes consultadas

[[Fuentes#4. Fuentes del Caso Real Comparable (Persona 4)|Autoridad lituana y documentación de contexto]] · [[02-Marco-Regulatorio#Rutas de notificación de una vulneración de datos personales|Criterios ecuatorianos de notificación]]
