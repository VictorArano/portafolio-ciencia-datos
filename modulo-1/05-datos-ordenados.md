# 05 · Datos ordenados

## Antes: los datos como los descargué

El archivo `student-mat.csv` abierto directamente en Excel: todas las columnas quedan amontonadas en la columna A.

![Datos antes de ordenar](img/05-antes.png)

## Tres problemas y cómo los corregí

1. **Todo en una sola columna:** el CSV separa con punto y coma (`;`) y Excel esperaba comas. Lo importé con *Datos → Desde texto/CSV* eligiendo el punto y coma como delimitador.
2. **Dos archivos y ninguna columna dice la materia:** Matemáticas (395 filas) y Portugués (649) venían separados. Los junté en una sola tabla de 1,044 filas y agregué la columna `Materia`.
3. **Valores en códigos y en inglés:** `GP`/`MS`, `U`/`R`, `yes`/`no`, escolaridad de 0 a 4. Los cambié a texto en español (por ejemplo, `U` → «Urbana») con *Buscar y reemplazar*, marcando *Coincidir con el contenido de toda la celda*.

Además quité las columnas de alcohol, salud y noviazgo, que no uso; agregué la columna `Resultado` (Aprobado si la calificación final es 10 o más, Reprobado si es menor), y en lugar de pintar de color las 53 filas con calificación final de 0, que pueden ser alumnos que no presentaron, agregué una columna `Revisar` con Sí o No.

## Después: mis datos como tabla de Excel con nombre

La tabla se llama `tblAlumnos`: una fila por alumno y materia, una columna por variable.

![Datos después de ordenar](img/05-despues.png)

## Una pregunta sencilla con filtros

**¿Cuántos alumnos reprobaron Matemáticas?** Filtrando `Materia` = Matemáticas y `Resultado` = Reprobado quedan **130 de 395 alumnos (33 %)**. En Portugués son 100 de 649 (15 %).
