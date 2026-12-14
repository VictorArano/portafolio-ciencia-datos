# 11 · Dashboard

## La página "Tablero"

![Página Tablero](img/11-tablero.png)

- **KPIs (arriba):** % de reprobación, calificación final promedio y número de alumnos.
- **Segmentadores (arriba a la derecha):** Materia y Escuela.
- **Visuales:** % de reprobación por materias reprobadas antes y por horas de estudio.

## Medidas

```
% Reprobación = DIVIDE(COUNTROWS(FILTER(tblAlumnos, tblAlumnos[Resultado] = "Reprobado")), COUNTROWS(tblAlumnos))
Final promedio = AVERAGE(tblAlumnos[G3])
Alumnos = FORMAT(COUNTROWS(tblAlumnos), "#,##0")
```

En `Alumnos` usé `FORMAT` para que la tarjeta muestre 1,044 completo y no lo abrevie como "1 mil".

Antes de mirarlas en las tarjetas anoté qué esperaba, con lo que ya había calculado en Excel: 22.0 %, 11.34 y 1,044. Las tres coinciden.

**Este tablero permite decidir** en qué materia y en qué grupo de alumnos concentrar las tutorías: al elegir una materia o una escuela se ve de inmediato cuánto se reprueba y qué tanto pesa haber reprobado antes.
