# 10 · Power BI

## Mis datos cargados

Cargué la tabla `tblAlumnos` desde `proyecto-alumnos.xlsx`. Antes de cargar revisé el tipo de cada columna en Power Query: las calificaciones y las faltas quedaron como número entero, y el texto como texto.

**Esperaba 1,044 filas** (395 de Matemáticas + 649 de Portugués) y la vista de Tabla muestra **1,044 filas**.

![Vista de Tabla con el número de filas](img/10-vista-tabla.png)

## Los tres visuales

Hice una página con tres visuales, uno por cada cuadro del storyboard de la actividad 09. En el .pbix la página se llama Historia. El % de reprobación lo calculé con una **medida**, para que Power BI no lo sume:

```
% Reprobación = DIVIDE(COUNTROWS(FILTER(tblAlumnos, tblAlumnos[Resultado] = "Reprobado")), COUNTROWS(tblAlumnos))
```

| Cuadro del storyboard | Visual | Título que dice el hallazgo |
|---|---|---|
| 1 · Inicio | Tarjeta + columnas por materia | Uno de cada cinco alumnos reprueba, y en Matemáticas, uno de cada tres |
| 2 · Desarrollo | Columnas: aprobó / reprobó el 1.er periodo | 64 % de quienes reprueban el primer periodo reprueban al final, si lo aprueban, solo 5 % |
| 3 · Desarrollo | Columnas por materias reprobadas antes | Quien ya reprobó una materia antes reprueba más del triple |

![Página Historia](img/10-historia.png)

El archivo está en [`archivos/proyecto-alumnos.pbix`](archivos/proyecto-alumnos.pbix).
