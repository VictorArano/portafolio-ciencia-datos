# 12 · Ética

## Parte 1 · Checklist aplicado a mi proyecto

| # | Pregunta | ¿Sí o no? | En una línea |
|---|---|---|---|
| 1 | ¿Tiene datos personales? ¿Y sensibles? | Sí | No trae nombres, pero son datos de alumnos, traía salud, que es sensible, y la quité. |
| 2 | ¿Se podría reidentificar a alguien cruzando columnas? | Sí | Escuela + sexo + edad + trabajo de los padres distinguen a muchos alumnos, sobre todo en la escuela pequeña. |
| 3 | ¿Qué grupos están sub o sobrerrepresentados? | Sí | Hay 772 registros de una escuela y 272 de la otra, y casi no hay alumnos de 20 años o más. |
| 4 | ¿Alguna variable es proxy de un atributo sensible? | Sí | La escolaridad y el trabajo de los padres funcionan como proxy del nivel socioeconómico. |
| 5 | ¿Quién podría salir perjudicado por una decisión tomada con mi dashboard? | Sí | Un alumno etiquetado "en riesgo" por su contexto familiar y no por su desempeño. |
| 6 | ¿Podría explicarle el resultado a esa persona? | Sí | Son porcentajes por grupo y promedios, fáciles de explicar. |
| 7 | Si se automatizara, ¿a cuántas personas afectaría? | No aplica hoy | Hoy no se automatiza nada: es un análisis de datos públicos, si una escuela lo automatizara, afectaría a todos sus alumnos. |
| 8 | ¿Habría forma de corregir un error o apelar? | No | Los datos son anónimos, en un uso real, el tutor tendría que revisar cada caso con el alumno. |

## Parte 2 · Un caso de O'Neil: los maestros de Washington D. C.

En Washington D. C. se calificó a los maestros con un modelo que medía cuánto avanzaban las calificaciones de sus alumnos en exámenes estandarizados, y con ese puntaje se despidió a cientos. Era **opaco**: maestras como Sarah Wysocki, con buenas evaluaciones de su director y de los padres, fueron despedidas sin que nadie les explicara su puntaje ni cómo apelarlo. Tenía **escala**: se aplicó a todos los maestros del distrito. Y hacía **daño**: decidía empleos con un número que dependía de pocos alumnos por grupo y de factores que el maestro no controla, como el contexto de sus alumnos o si sus calificaciones del año anterior estaban infladas. Un cambio que lo haría menos dañino: usar el modelo solo como una señal para revisar el caso, nunca para despedir en automático, explicarle a cada maestro de dónde sale su puntaje y darle un canal para apelar con una persona.

Se relaciona con mi proyecto: el análisis que hago en mi trabajo también podría usarse para juzgar a profesores, y por eso lo presento por materia y grupo, como apoyo para decidir, y no como una calificación del profesor.

## Parte 3 · Ficha de datos

- **Origen y periodo:** Student Performance (Cortez, 2008, UCI, CC BY 4.0), encuesta y calificaciones de dos escuelas públicas de Portugal, ciclo 2005-2006, 1,044 registros alumno-materia.
- **Datos personales:** sin nombres, pero escuela, sexo, edad y trabajo de los padres juntos pueden identificar a un alumno, quité alcohol, salud y noviazgo.
- **Quién falta:** otras escuelas, regiones y países, casi todos tienen de 15 a 18 años, y 382 alumnos aparecen dos veces, una por materia.
- **Sesgo conocido:** horas de estudio, salidas y relación familiar son autoevaluaciones, una calificación final de 0 puede ser un alumno que no presentó.
- **No usarlo para:** decidir sobre un alumno en particular ni sacar conclusiones sobre alumnos de México sin datos propios.
