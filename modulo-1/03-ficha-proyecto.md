# ¿Qué distingue a los alumnos de preparatoria que reprueban?

**Pregunta:** ¿Qué características académicas y familiares están más presentes en los alumnos de preparatoria que reprueban que en los que aprueban?

**Tipo de pregunta:** exploratoria. Busco patrones entre grupos de alumnos (por ejemplo, con y sin materias reprobadas antes, con y sin apoyo escolar) sin afirmar que una cosa cause la otra.

**Fuente:** Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. Licencia CC BY 4.0. <https://archive.ics.uci.edu/dataset/320/student+performance>

**Variables principales:**

| Variable | Qué es |
|---|---|
| `G1`, `G2`, `G3` | Calificación del 1.er periodo, del 2.º periodo y final (escala 0–20, se aprueba con 10) |
| `materia` | Matemáticas o Portugués (la agrego al unir los dos archivos) |
| `failures` | Materias reprobadas en cursos anteriores |
| `absences` | Número de faltas |
| `studytime` | Horas de estudio a la semana (en rangos) |
| `schoolsup`, `famsup` | Si recibe apoyo extra de la escuela o de la familia |
| `Medu`, `Fedu` | Escolaridad de la mamá y del papá |
| `school`, `sex`, `age`, `address` | Escuela, sexo, edad y zona (urbana o rural) |

**Variables que no usaré:** consumo de alcohol (`Dalc`, `Walc`), salud (`health`) y noviazgo (`romantic`). No hacen falta para la pregunta y son datos personales delicados, la salud es un dato sensible.

**¿A quién le sirve?:** a la dirección académica de una preparatoria. La decisión que apoya es a qué alumnos dar seguimiento y tutoría desde el primer periodo, según las características que más presentes están en los alumnos que reprueban.
