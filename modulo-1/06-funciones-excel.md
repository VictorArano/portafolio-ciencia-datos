# 06 · Funciones de Excel

## Hoja resumen

Todas las métricas se calculan con fórmulas sobre la tabla `tblAlumnos`, así que se actualizan solas si cambian los datos.

![Hoja resumen](img/06-resumen.png)

## Qué pregunta responde cada métrica

| Métrica | Valor | Fórmula | Pregunta que responde |
|---|---|---|---|
| Registros en la tabla | 1,044 | `CONTARA` | ¿Con cuántos alumnos-materia trabajo? |
| Calificación final promedio | 11.34 / 20 | `PROMEDIO` | ¿Cómo es el desempeño general? |
| Desviación estándar de la calificación final | 3.86 | `DESVEST.M` | ¿Qué tan parecidos o distintos son los alumnos entre sí? |
| % de reprobación | 22.0 % | `CONTAR.SI` | ¿Qué tan grande es el problema? |
| % de reprobación por materia | Matemáticas 32.9 % · Portugués 15.4 % | `CONTAR.SI.CONJUNTO` | ¿En qué materia se concentra la reprobación? |
| Calificación final promedio según materias reprobadas antes | Con 1 o más: 7.99 · Sin ninguna: 12.05 | `PROMEDIO.SI.CONJUNTO` | ¿Reprobar antes pesa en el resultado? |

La desviación estándar de 3.86 puntos es grande en una escala de 0 a 20: el promedio de 11.34 esconde alumnos muy por debajo, y por eso conviene ver los resultados por grupo y no solo el promedio general.
