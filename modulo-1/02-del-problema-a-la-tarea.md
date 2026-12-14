# 02 · Del problema a la tarea

## El problema, como me lo pediría la dirección de la escuela donde trabajo

> "Queremos que a cada cierre de periodo nos entregues un reporte del desempeño de los alumnos y hallazgos relevantes, como patrones o áreas de oportunidad que podamos mejorar, así como un listado de alumnos en riesgo académico con los que debemos tomar medidas a la brevedad posible. Todo esto sustentado de manera estadística, para saber que no son casos aislados."

## La pregunta que los datos pueden responder

La petición tiene tres partes: un reporte descriptivo, un listado de alumnos en riesgo y el sustento estadístico. Me enfoco primero en el listado de riesgo, porque es la parte que requiere actuar a la brevedad y hay que priorizarla.

**¿Qué alumnos tienen mayor probabilidad de reprobar una materia al cierre del periodo, según sus calificaciones de exámenes y su contexto social, económico y familiar?**

**La decisión que apoya:** a qué alumnos y en qué materias canalizar primero el apoyo (asesorías, tutoría, contacto con la familia) desde los primeros exámenes, cuando todavía hay tiempo de cambiar el resultado.

## Los datos

| | Datos |
|---|---|
| **Necesito** | Calificaciones de exámenes y finales por alumno y materia, grupo y profesor, datos del alumno (sexo, edad, si es de nuevo ingreso), inasistencias, contexto social, económico y familiar, varios periodos de historia para aprender qué patrones anteceden a una reprobación |
| **Tengo** | Calificaciones por periodo, grupo, materia y profesor, datos básicos del alumno, inasistencias en algunos niveles |
| **Me faltan** | El contexto social, económico y familiar (habría que levantarlo con una encuesta, con aviso de privacidad y consentimiento) y suficientes calificaciones históricas para analizar |
| **Hay que transformar** | Unir las calificaciones con el catálogo de alumnos por matrícula, homologar escalas (0–100 y 0–10), juntar materias que vienen separadas por grupo |

## Tipo de tarea

**Clasificación (supervisado).** La pregunta es *¿a qué clase pertenece cada alumno?*: reprueba o no reprueba. Y sí conozco la respuesta en mis datos históricos: los periodos anteriores dicen quién reprobó, así que hay una variable objetivo para aprender.
