# 04 · Mi primer commit

## Mi repositorio

Creé el repositorio `portafolio-ciencia-datos` con un README «Sobre mí» y mis actividades 01 a 03 en la carpeta `modulo-1/`.

## Los comandos para guardar y subir

- **`git status`:** muestra qué archivos cambiaron; no modifica nada.
- **`git add`:** prepara los cambios que van a entrar en el siguiente commit (`git add .` prepara todo lo que cambió en la carpeta).
- **`git commit`:** guarda una «foto» de los cambios preparados, con un mensaje que explica qué se hizo.
- **`git push`:** sube a GitHub los commits que tengo en mi computadora.

## Los comandos para viajar en el tiempo

- **`git log`:** muestra la historia de commits, del más reciente al más antiguo (`--oneline` la muestra en una línea por commit).
- **`git checkout`:** me lleva a ver cómo estaba el proyecto en un commit anterior, sin borrar nada; regreso al presente con `git switch main`.
- **`git revert`:** deshace un commit creando uno nuevo que hace lo contrario; el error y su corrección quedan en la historia.

## Qué versionaría de mi trabajo con Git

Versionaría el notebook con el que analizo las calificaciones de la preparatoria. Cada periodo ajusto reglas del análisis, como los umbrales para marcar a un alumno en riesgo o qué materias se comparan entre sí, y hoy esos cambios solo quedan en mi memoria. Con Git cada ajuste quedaría registrado con un mensaje que explica por qué lo hice, podría comparar los resultados con una versión anterior y deshacer un cambio que no funcionó. Solo versionaría el código: las calificaciones son datos personales de los alumnos y no deben subirse a GitHub.
