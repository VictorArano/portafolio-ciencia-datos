# ¿Qué distingue a los alumnos de preparatoria que reprueban?

*Proyecto del Módulo 1 · Fundamentos y estrategia*

## Pregunta

¿Qué características académicas y familiares están más presentes en los alumnos de preparatoria que reprueban que en los que aprueban?

**Tipo de pregunta:** exploratoria. Busco patrones entre grupos de alumnos sin afirmar que una cosa cause la otra. **Decisión que apoya:** a qué alumnos dar seguimiento y tutoría desde el primer periodo. Ver [02](02-del-problema-a-la-tarea.md) y [03](03-ficha-proyecto.md).

## Datos

- **Fuente:** *Student Performance* (Cortez, 2008), UCI Machine Learning Repository, licencia CC BY 4.0. Archivos originales en [`datos/`](datos/).
- **Periodo:** ciclo escolar 2005-2006, dos escuelas públicas de Portugal.
- **Filas:** 1,044 registros alumno-materia (395 de Matemáticas y 649 de Portugués), unidos en una sola tabla de Excel.
- **Variables:** calificaciones del primer periodo, del segundo y final (escala 0–20; se aprueba con 10), materias reprobadas antes, horas de estudio, faltas, apoyo escolar y escolaridad y trabajo de los padres. Quité alcohol, salud y noviazgo.

Ver [05 · Datos ordenados](05-datos-ordenados.md).

## Análisis

En [`archivos/proyecto-alumnos.xlsx`](archivos/proyecto-alumnos.xlsx) agregué la columna Resultado (aprobado o reprobado), calculé las métricas con fórmulas y comparé el % de reprobación entre grupos con tablas dinámicas.

![Hoja resumen](img/06-resumen.png)

![Tabla dinámica: materias reprobadas antes](img/07-tabla-dinamica-1.png)

Ver [06 · Funciones de Excel](06-funciones-excel.md) y [07 · Tablas dinámicas](07-tablas-dinamicas.md).

## Hallazgos

**La gran idea:** casi dos de cada tres alumnos que reprueban el primer periodo terminan reprobando la materia; si les damos tutoría desde ese momento, junto con quienes ya traen materias reprobadas, podemos bajar la reprobación, que hoy es de 22 %.

- Se reprueba 22 % en general: 33 % en Matemáticas y 15 % en Portugués.
- 64 % de quienes reprueban el primer periodo reprueban al final; si lo aprueban, solo 5 %.
- Quien ya reprobó una materia antes reprueba 48 %, más del triple que quien nunca ha reprobado (15 %).

![Reprobación final según el primer periodo](img/08-primer-periodo.png)

![Reprobación según materias reprobadas antes](img/08-despues-reprobadas-antes.png)

Ver [08 · Visualización](08-visualizacion.md) y [09 · Storytelling](09-storytelling.md).

## Dashboard

![Página Tablero](img/11-tablero.png)

Muestra el % de reprobación, la calificación final promedio y el número de alumnos, filtrable por materia y por escuela. **Permite decidir** en qué materia y en qué grupo de alumnos concentrar las tutorías. El archivo está en [`archivos/proyecto-alumnos.pbix`](archivos/proyecto-alumnos.pbix). Ver [10 · Power BI](10-power-bi.md) y [11 · Dashboard](11-dashboard.md).

## Consideraciones éticas

- Los datos son públicos y anónimos, pero escuela, sexo, edad y trabajo de los padres juntos podrían identificar a un alumno.
- Quité las columnas de alcohol, salud y noviazgo porque no las necesito y la salud es un dato sensible.
- La escolaridad y el trabajo de los padres funcionan como proxy del nivel socioeconómico: el tablero sirve para decidir por grupos, no para etiquetar a un alumno por su contexto familiar.
- No sirve para sacar conclusiones sobre alumnos de México sin datos propios.

Checklist completo y ficha de datos en [12 · Ética](12-etica.md).

## Valor y siguientes pasos

**Valor:** permite a la dirección académica decidir a qué alumnos darles tutoría desde el primer periodo, en lugar de esperar a la calificación final.

- **Con Python:** repetir el análisis de Excel con `pandas` para actualizarlo cada periodo sin hacerlo a mano.
- **Con un modelo:** predecir desde el primer periodo qué alumnos tienen más probabilidad de reprobar, comparando al menos dos modelos.
- **Con un despliegue:** que los tutores consulten cada periodo la lista de alumnos a revisar sin abrir el notebook.

Ver [14 · Siguientes pasos](14-siguientes-pasos.md).
